# ROCm 项目 CI/CD 架构分析报告

**分析日期**: 2026-01-18
**项目**: ROCm (Radeon Open Compute Platform)
**版本**: 7.1.1
**主分支**: develop/main

---

## 目录

1. [概述](#1-概述)
2. [Workflow 文件清单](#2-workflow-文件清单)
3. [Workflow 详细分析](#3-workflow-详细分析)
4. [CI/CD 工具识别](#4-cicd-工具识别)
5. [代码合入前检查项](#5-代码合入前检查项)
6. [PR 合入流程](#6-pr-合入流程)
7. [测试框架和测试策略](#7-测试框架和测试策略)
8. [架构总结](#8-架构总结)

---

## 1. 概述

ROCm 项目采用**混合 CI/CD 架构**，主要依赖 **Azure DevOps Pipelines** 作为核心构建和测试平台，辅以 **GitHub Actions** 进行轻量级检查。这是一个复杂的多仓库项目，包含 60+ 个组件，支持多种操作系统和 GPU 架构。

### 1.1 技术栈概览

- **主 CI/CD 平台**: Azure DevOps Pipelines
- **辅助平台**: GitHub Actions
- **构建系统**: CMake (主要), Autotools (部分组件)
- **测试框架**: CTest, JUnit, NUnit
- **文档系统**: Sphinx + rocm-docs-core
- **包管理**: APT (Ubuntu), DNF (AlmaLinux/RHEL)
- **容器化**: Docker (VMSS with Docker support)

---

## 2. Workflow 文件清单

### 2.1 GitHub Actions Workflows

位于 `.github/workflows/` 目录:

| 文件名 | 作用 | 触发条件 |
|--------|------|----------|
| `linting.yml` | 文档代码质量和格式检查 | Push/PR to develop, main, docs/*, roc** |
| `issue_retrieval.yml` | 自动化 Issue 管理和项目看板同步 | Issues opened/edited |

**总计**: 2 个 GitHub Actions workflows

### 2.2 Azure DevOps 配置文件

位于 `.azuredevops/` 目录:

#### 核心配置
- `variables-global.yml` - 全局变量定义
- `README.md` - Azure DevOps 架构文档

#### 组件构建配置 (components/)
- **总计**: 64 个组件配置文件
- 主要组件包括:
  - HIP, ROCR-Runtime, ROCm-CMake
  - rocBLAS, rocFFT, rocRAND, rocSOLVER, rocSPARSE
  - MIOpen, MIGraphX, composable_kernel
  - hipBLAS, hipFFT, hipRAND, hipSPARSE
  - LLVM-project, clr (Common Language Runtime)
  - 调试工具: ROCgdb, ROCdbgapi, roctracer, rocprofiler
  - 更多数学库、通信库和工具

#### 发布构建配置 (tag-builds/)
- **总计**: 73 个标签构建配置
- 用于基于 Git 标签的正式发布构建

#### CI 构建配置 (ci-builds/)
- `mathlibs.yml` - 数学库统一构建触发器
- `aomp-staging.yml` - AMD OpenMP 编译器预发布构建
- `mathlibs-trigger.yml` - 数学库 CI 触发器

#### 依赖项配置 (dependencies/)
- 第三方依赖: gtest, catch2, boost, grpc, spdlog, yaml-cpp, fmtlib 等

#### 模板文件 (templates/)
- **总计**: 26 个可重用模板
- 包括构建、测试、依赖管理、artifact 处理等步骤

#### 定时任务 (nightly/)
- `rocm-nightly.yml` - ROCm 夜间完整构建
- `pytorch.yml` - PyTorch 夜间构建

---

## 3. Workflow 详细分析

### 3.1 linting.yml (GitHub Actions)

**文件位置**: `.github/workflows/linting.yml`

```yaml
name: Linting

on:
  push:
    branches:
      - develop
      - main
      - 'docs/*'
      - 'roc**'
  pull_request:
    branches:
      - develop
      - main
      - 'docs/*'
      - 'roc**'

jobs:
  call-workflow-passing-data:
    name: Documentation
    uses: ROCm/rocm-docs-core/.github/workflows/linting.yml@develop
```

**功能分析**:
- **作用**: 文档质量检查 (代码风格、格式、链接有效性等)
- **触发条件**:
  - Push 到 develop, main, docs/*, roc** 分支
  - PR 针对 develop, main, docs/*, roc** 分支
- **实现方式**: 调用可重用 workflow (`ROCm/rocm-docs-core`)
- **检查内容** (基于 rocm-docs-core):
  - Markdown/RST 格式检查
  - 拼写检查
  - 链接有效性验证
  - Sphinx 文档构建验证
  - 代码示例语法检查

**状态**: 强制性检查 (必须通过才能合并 PR)

---

### 3.2 issue_retrieval.yml (GitHub Actions)

**文件位置**: `.github/workflows/issue_retrieval.yml`

```yaml
name: Issue retrieval

on:
  issues:
    types: [opened, edited]

jobs:
  auto-retrieve:
    runs-on: ubuntu-latest
    steps:
      - name: Generate a token
        uses: actions/create-github-app-token@v1
      - name: 'Retrieve Issue'
        uses: harkgill-amd/rocm_issue_management@main
```

**功能分析**:
- **作用**: 自动将 GitHub Issues 同步到 Azure DevOps 项目看板
- **触发条件**: Issue 创建或编辑
- **实现方式**:
  - 使用 GitHub App 生成认证 token
  - 调用自定义 action 同步到 Project #6
- **集成**: GitHub Issues ↔ Azure DevOps Project Board

**状态**: 自动化管理工具 (不影响 PR 合并)

---

### 3.3 Azure DevOps 组件构建流程

#### 典型构建流程 (以 rocBLAS 为例)

**文件位置**: `.azuredevops/components/rocBLAS.yml`

**构建矩阵**:
```yaml
buildJobs:
  - { os: ubuntu2204, packageManager: apt, target: gfx942 }
  - { os: ubuntu2204, packageManager: apt, target: gfx90a }
  - { os: ubuntu2204, packageManager: apt, target: gfx1201 }
  - { os: ubuntu2204, packageManager: apt, target: gfx1100 }
  - { os: almalinux8, packageManager: dnf, target: gfx942 }
  - { os: almalinux8, packageManager: dnf, target: gfx90a }
  - { os: almalinux8, packageManager: dnf, target: gfx1201 }
  - { os: almalinux8, packageManager: dnf, target: gfx1100 }

testJobs:
  - { os: ubuntu2204, packageManager: apt, target: gfx942 }
  - { os: ubuntu2204, packageManager: apt, target: gfx90a }
```

**支持的平台**:
- **操作系统**: Ubuntu 22.04, AlmaLinux 8
- **GPU 架构**:
  - gfx942 (MI300 系列)
  - gfx90a (MI200 系列)
  - gfx1201 (RDNA 3)
  - gfx1100 (RDNA 3)

**构建池分配**:
- `LOW_BUILD_POOL` - 轻量级构建
- `MEDIUM_BUILD_POOL` - 中等复杂度构建
- `HIGH_BUILD_POOL` - 高复杂度构建 (如 LLVM)
- `ULTRA_BUILD_POOL` - 超大规模构建
- `GFX942_TEST_POOL` - MI300 测试池
- `GFX90A_TEST_POOL` - MI200 测试池

---

## 4. CI/CD 工具识别

### 4.1 Azure DevOps Pipelines (主平台)

**证据**:
- `.azuredevops/` 目录包含完整的 pipeline 配置
- CODEOWNERS 文件中引用 `@ROCm/external-ci` 负责 Azure DevOps 配置
- 137+ 配置文件 (64 components + 73 tag-builds)

**架构特点**:
1. **集中式配置管理**:
   - 所有组件的 pipeline 配置集中在这个 monorepo
   - 各组件仓库通过 `rocm-ci.yml` 引用中央配置

2. **模板化设计**:
   - 26 个可重用模板减少重复代码
   - 标准化构建、测试、打包流程

3. **多架构支持**:
   - Ubuntu 22.04 (apt)
   - AlmaLinux 8 (dnf)
   - 多种 GPU 目标 (gfx942, gfx90a, gfx1201, gfx1100)

4. **依赖管理**:
   - ROCm 内部依赖自动解析
   - 第三方依赖标准化配置
   - 支持 unified build (统一构建多个相关组件)

5. **Artifact 管理**:
   - 构建产物上传到 Azure Artifacts
   - 跨 job 依赖通过 artifact 共享
   - 支持本地 artifact 下载

**VMSS (Virtual Machine Scale Set) 配置**:
- 使用 cloud-init 自动安装 Docker
- 构建环境容器化
- 支持弹性伸缩

### 4.2 GitHub Actions (辅助平台)

**用途**:
- 轻量级检查 (文档 linting)
- 项目管理自动化 (issue 同步)
- 不涉及复杂的构建和测试

**为何不用于主构建**:
1. ROCm 需要专用 GPU 硬件进行测试
2. Azure DevOps 提供自建 agent pool (带 GPU)
3. 构建规模庞大 (60+ 组件，多平台)
4. 需要复杂的依赖编排

### 4.3 构建工具

#### CMake (主要)
- **配置**: `.azuredevops/templates/steps/build-cmake.yml`
- **特性**:
  - 支持自定义安装路径
  - ccache 加速编译
  - 多线程构建
  - 交叉编译支持 (AMD amdclang / GCC)

**示例构建参数**:
```yaml
- DCMAKE_INSTALL_PREFIX=/opt/rocm
- DCMAKE_CXX_FLAGS="-O3 -DNDEBUG"
- DCMAKE_BUILD_TYPE=Release
```

#### Autotools (部分组件)
- **配置**: `.azuredevops/templates/steps/build-autotools.yml`
- 用于传统 GNU 工具链项目

### 4.4 其他工具

**未发现**:
- ❌ Jenkins
- ❌ GitLab CI
- ❌ CircleCI
- ❌ Travis CI

---

## 5. 代码合入前检查项

### 5.1 强制性检查 (必须通过)

#### 5.1.1 文档 Linting (GitHub Actions)
- **检查内容**:
  - Markdown/RST 语法正确性
  - 拼写检查
  - 链接有效性
  - 文档构建成功 (Sphinx)
  - 代码示例格式
- **触发条件**: 所有 PR
- **工具**: rocm-docs-core linting workflow
- **可豁免**: ❌ 不可豁免

#### 5.1.2 Azure DevOps 构建和测试
- **检查内容**:
  - 代码编译成功 (多平台多架构)
  - 单元测试通过
  - 集成测试通过
  - 性能回归测试 (部分组件)
  - 包构建成功 (deb/rpm)
- **触发条件**: PR 提交到对应组件仓库
- **配置位置**: 各组件的 `rocm-ci.yml`
- **可豁免**: ⚠️ 部分组件允许测试失败

### 5.2 测试失败可豁免的组件

根据 `.azuredevops/templates/steps/test.yml`:

```yaml
allowComponentTestFailure:
  - amdsmi           # AMD System Management Interface
  - HIPIFY           # CUDA to HIP 转换工具
  - rocm_smi_lib     # ROCm SMI 库
  - roctracer        # ROCm 跟踪工具
  - aomp             # AMD OpenMP 编译器
  - ROCgdb           # ROCm 调试器
```

**原因分析**:
- 这些工具依赖特定硬件或系统配置
- 测试可能在某些环境下不稳定
- 允许 `continueOnError: true`

**控制机制**:
- 测试仍会执行并报告结果
- 失败不会阻止 pipeline 继续
- 需要人工审查测试结果

### 5.3 代码审查要求

根据 CODEOWNERS 文件:

```
* @amd-aakash @jlgreathouse @samjwu @yhuiYH @ROCm/rocm-documentation
docs/ @amd-aakash @jlgreathouse @samjwu @yhuiYH @ROCm/rocm-documentation
*.md @amd-aakash @jlgreathouse @samjwu @yhuiYH @ROCm/rocm-documentation
*.rst @amd-aakash @jlgreathouse @samjwu @yhuiYH @ROCm/rocm-documentation
/.azuredevops/ @ROCm/external-ci
tools/rocm-build/ @ROCm/rocm-devops
```

**要求**:
- **文档变更**: 需要文档团队审批
- **CI/CD 配置**: 需要 external-ci 团队审批
- **构建工具**: 需要 devops 团队审批
- **代码变更**: 需要指定 maintainers 审批

**可豁免**: ❌ 代码审查不可豁免 (GitHub 分支保护规则)

### 5.4 未发现的检查项

以下常见检查项在配置中**未明确发现**,可能在组件级别实现:

- ❓ **静态代码分析**:
  - 未发现 clang-tidy, cppcheck 配置
  - 可能在各组件仓库中配置

- ❓ **代码覆盖率**:
  - 未发现 gcov/lcov 集成
  - 未发现覆盖率门槛要求

- ❓ **安全扫描**:
  - 未发现 Snyk, Dependabot 配置
  - 未发现 SAST/DAST 工具

- ❓ **许可证合规**:
  - 未发现 FOSS 许可证扫描工具
  - 项目使用 MIT 许可证

- ❓ **容器镜像扫描**:
  - 使用 Docker 容器但未发现 Trivy/Clair 扫描

- ❓ **成分分析 (SCA)**:
  - 未发现第三方依赖漏洞扫描
  - 依赖项手动管理在 `dependencies/` 目录

**推荐**: 建议在组件级别添加这些检查

---

## 6. PR 合入流程

### 6.1 完整流程图

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. 开发者提交 PR                                                │
│    - Fork 仓库并创建 feature 分支                               │
│    - 推送代码到 GitHub                                           │
│    - 创建 Pull Request                                           │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│ 2. 自动触发检查                                                 │
│    ┌──────────────────────────────────────────────────────┐    │
│    │ GitHub Actions: Linting                               │    │
│    │ - 文档格式检查                                        │    │
│    │ - 拼写检查                                            │    │
│    │ - 链接验证                                            │    │
│    │ - Sphinx 构建                                         │    │
│    └──────────────────────────────────────────────────────┘    │
│    ┌──────────────────────────────────────────────────────┐    │
│    │ Azure DevOps: Build & Test                            │    │
│    │ Phase 1: 依赖下载                                     │    │
│    │   - 下载 ROCm 依赖组件                                │    │
│    │   - 安装系统包 (apt/dnf)                              │    │
│    │   - 配置 ccache                                       │    │
│    │                                                        │    │
│    │ Phase 2: 构建 (多平台并行)                            │    │
│    │   ├─ Ubuntu 22.04 + gfx942                            │    │
│    │   ├─ Ubuntu 22.04 + gfx90a                            │    │
│    │   ├─ Ubuntu 22.04 + gfx1201                           │    │
│    │   ├─ Ubuntu 22.04 + gfx1100                           │    │
│    │   ├─ AlmaLinux 8 + gfx942                             │    │
│    │   ├─ AlmaLinux 8 + gfx90a                             │    │
│    │   ├─ AlmaLinux 8 + gfx1201                            │    │
│    │   └─ AlmaLinux 8 + gfx1100                            │    │
│    │                                                        │    │
│    │ Phase 3: 测试 (GPU 硬件)                              │    │
│    │   ├─ gfx942 pool: 运行单元测试                        │    │
│    │   └─ gfx90a pool: 运行单元测试                        │    │
│    │                                                        │    │
│    │ Phase 4: 打包                                         │    │
│    │   - 创建 deb/rpm 包                                   │    │
│    │   - 上传 artifacts                                    │    │
│    └──────────────────────────────────────────────────────┘    │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│ 3. 代码审查                                                     │
│    - CODEOWNERS 自动分配审查者                                  │
│    - Maintainers 审查代码质量                                   │
│    - 检查测试覆盖率                                             │
│    - 验证性能影响                                               │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│ 4. 处理审查意见                                                 │
│    - 修复代码问题                                               │
│    - 添加/更新测试                                              │
│    - 更新文档                                                   │
│    - Push 新提交 → 重新触发检查 (回到步骤 2)                   │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│ 5. 批准和合并                                                   │
│    - ✅ 所有检查通过                                            │
│    - ✅ 至少 1 个 maintainer 批准                               │
│    - ✅ 无冲突                                                  │
│    - 合并到目标分支 (develop/main)                             │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│ 6. 合并后处理                                                   │
│    - 触发下游组件 CI (如果配置了 triggerDownstreamJobs)        │
│    - 更新文档网站 (docs 分支)                                   │
│    - 可能触发 nightly build                                     │
└─────────────────────────────────────────────────────────────────┘
```

### 6.2 分支策略

**主要分支**:
- `main` - 稳定发布分支
- `develop` - 开发主分支
- `docs/*` - 文档专用分支
- `roc**` - ROCm 组件分支模式

**保护规则** (推断):
- 需要 PR 才能合并
- 需要代码审查批准
- 需要状态检查通过
- 禁止直接 push

### 6.3 CI 触发机制

#### PR 触发
```yaml
# 示例: rocBLAS 组件
pr:
  branches:
    include:
      - develop
      - main
      - release/*
  paths:
    include:
      - library/
      - clients/
      - CMakeLists.txt
      - .azuredevops/
```

#### 推送触发
```yaml
trigger:
  branches:
    include:
      - develop
      - main
      - release/*
  tags:
    include:
      - rocm-*
```

### 6.4 特殊流程

#### Unified Build (统一构建)
- LLVM/CLR 变更触发所有依赖组件构建
- 数学库统一触发 (mathlibs.yml)
- 避免重复构建依赖项

#### 下游触发
```yaml
downstreamComponentMatrix:
  - rocSPARSE
  - rocSOLVER
  - hipBLAS
```

rocBLAS 构建成功后自动触发下游组件 CI

---

## 7. 测试框架和测试策略

### 7.1 测试框架

#### 7.1.1 CTest (主要)
- **用途**: C++ 单元测试和集成测试
- **配置**: `.azuredevops/templates/steps/test.yml`
- **参数**:
  ```bash
  ctest --extra-verbose \
        --output-on-failure \
        --force-new-ctest-process \
        --output-junit test_output.xml
  ```
- **特点**:
  - 并行测试执行
  - JUnit 格式报告
  - 失败时输出详细日志

#### 7.1.2 GTest/Catch2
- **用途**: 单元测试框架
- **依赖配置**:
  - `.azuredevops/dependencies/gtest.yml`
  - `.azuredevops/dependencies/catch2.yml`
- **集成**: 通过 CTest 运行

#### 7.1.3 Python 测试
- **框架**: pytest (推断,基于 Python 依赖)
- **用途**: Python 绑定和工具测试

### 7.2 测试分类

#### 单元测试 (Unit Tests)
- **位置**: 各组件的 `test/` 目录
- **运行**: 每次 PR 构建
- **覆盖**: 函数级别

#### 集成测试 (Integration Tests)
- **位置**: `clients/` 目录
- **运行**: PR 构建 + Nightly
- **覆盖**: 跨模块交互

#### GPU 功能测试
- **硬件**: gfx942, gfx90a 测试池
- **内容**:
  - Kernel 正确性
  - 多 GPU 场景
  - 性能基准

#### 回归测试 (Regression Tests)
- **运行**: Nightly builds
- **内容**:
  - 性能回归检测
  - 兼容性验证
  - 长时间运行测试

### 7.3 测试执行策略

#### 7.3.1 构建时测试
```yaml
testJobs:
  - { os: ubuntu2204, packageManager: apt, target: gfx942 }
  - { os: ubuntu2204, packageManager: apt, target: gfx90a }
```

**特点**:
- 仅在有 GPU 的平台上测试
- 节省资源 (不是所有构建都运行测试)
- 覆盖主流 GPU 架构

#### 7.3.2 测试结果发布
```yaml
- task: PublishTestResults@2
  condition: succeededOrFailed()
  inputs:
    testResultsFormat: JUnit
    testResultsFiles: '**/test_output.xml'
```

**特点**:
- 即使失败也发布结果
- 集成到 Azure DevOps Test Plans
- 支持趋势分析

#### 7.3.3 允许失败的测试
- 特定组件测试可以失败但不阻塞 pipeline
- 需要人工审查失败原因
- 记录在 Azure DevOps 报告中

### 7.4 测试环境

#### Docker 容器化
```yaml
container:
  image: rocmexternalcicd.azurecr.io/manylinux228:latest
```

**优势**:
- 环境一致性
- 快速启动
- 预装 ROCm 驱动和工具

#### GPU 访问
- VMSS 配置允许容器访问 GPU
- 支持 ROCm 内核驱动
- 隔离测试环境

### 7.5 测试数据管理

#### 测试数据集
- **位置**: 可能通过 artifacts 下载
- **大小**: 未明确限制
- **缓存**: 可能使用 Azure Storage

#### 性能基准
- **工具**: rocBLAS benchmarks, MIOpen benchmarks
- **对比**: 与历史数据对比
- **阈值**: 未在配置中明确定义

### 7.6 测试覆盖率

**未明确配置**:
- ❌ 代码覆盖率工具 (gcov/lcov)
- ❌ 覆盖率报告生成
- ❌ 覆盖率门槛要求

**推荐**: 添加覆盖率检查到 CI pipeline

### 7.7 特殊测试场景

#### 多 GPU 测试
- 使用 `rocm-smi` 检测 GPU
- 并行测试执行
- 跨 GPU 通信测试 (RCCL)

#### 兼容性测试
- 多 OS 版本 (Ubuntu 22.04, AlmaLinux 8)
- 多 GPU 架构 (CDNA, RDNA)
- 向后兼容性验证

#### 压力测试
- 长时间运行 (Nightly builds)
- 大规模数据集
- 内存泄漏检测

---

## 8. 架构总结

### 8.1 架构优势

#### ✅ 高度模块化
- 64 个独立组件配置
- 26 个可重用模板
- 清晰的职责分离

#### ✅ 多平台支持
- 2 个主流 Linux 发行版
- 4 个 GPU 架构
- AMD 和 NVIDIA 平台

#### ✅ 可扩展性
- 集中式配置管理
- 模板化减少重复
- 易于添加新组件

#### ✅ 自动化程度高
- 依赖自动解析
- 下游触发机制
- Artifact 自动管理

#### ✅ 专业硬件支持
- 自建 GPU 测试池
- 真实硬件验证
- 性能测试能力

### 8.2 潜在改进点

#### ⚠️ 缺少安全扫描
- **建议**: 集成 SAST/DAST 工具
- **工具**: SonarQube, Snyk, Trivy
- **位置**: 在 GitHub Actions 或 Azure DevOps 中添加

#### ⚠️ 代码覆盖率未跟踪
- **建议**: 启用 gcov/lcov
- **报告**: 集成到 Azure DevOps
- **门槛**: 设置最低覆盖率要求

#### ⚠️ 许可证合规未明确
- **建议**: 添加 FOSS 许可证扫描
- **工具**: FOSSology, ScanCode
- **检查**: 确保依赖许可证兼容

#### ⚠️ 依赖漏洞扫描缺失
- **建议**: 定期扫描第三方依赖
- **工具**: Dependabot, WhiteSource
- **频率**: 每周/每月

#### ⚠️ 部分测试可豁免
- **风险**: 可能隐藏真实问题
- **建议**:
  - 区分"已知失败"和"新失败"
  - 要求人工审查豁免组件
  - 定期修复豁免组件的问题

### 8.3 关键指标

| 指标 | 数值 |
|------|------|
| GitHub Actions Workflows | 2 |
| Azure DevOps 组件配置 | 64 |
| Azure DevOps 标签构建 | 73 |
| 可重用模板 | 26 |
| 支持的操作系统 | 2 (Ubuntu, AlmaLinux) |
| 支持的 GPU 架构 | 4 (gfx942, gfx90a, gfx1201, gfx1100) |
| 构建脚本 (tools/) | 75 |
| 代码所有者团队 | 3+ (docs, external-ci, devops) |

### 8.4 工作流总览

```
┌────────────────────────────────────────────────────────────────┐
│                        ROCm CI/CD 架构                          │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐      ┌──────────────┐      ┌──────────────┐ │
│  │   GitHub     │      │    Azure     │      │   Build      │ │
│  │   Actions    │      │   DevOps     │      │   Tools      │ │
│  ├──────────────┤      ├──────────────┤      ├──────────────┤ │
│  │ • Linting    │      │ • Builds     │      │ • CMake      │ │
│  │ • Issue Sync │      │ • Tests      │      │ • Autotools  │ │
│  │              │      │ • Packaging  │      │ • Docker     │ │
│  │              │      │ • Artifacts  │      │ • ccache     │ │
│  └──────────────┘      └──────────────┘      └──────────────┘ │
│                                                                 │
│  ┌──────────────┐      ┌──────────────┐      ┌──────────────┐ │
│  │   Test       │      │  Artifact    │      │   Release    │ │
│  │   Pools      │      │  Management  │      │   Process    │ │
│  ├──────────────┤      ├──────────────┤      ├──────────────┤ │
│  │ • GFX942     │      │ • Azure      │      │ • Tag builds │ │
│  │ • GFX90a     │      │   Artifacts  │      │ • Versioning │ │
│  │ • Build VMs  │      │ • Local DL   │      │ • Packaging  │ │
│  │              │      │              │      │ • Publishing │ │
│  └──────────────┘      └──────────────┘      └──────────────┘ │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### 8.5 建议的 PR 检查清单

在提交 PR 前,开发者应确保:

- [ ] 代码符合项目编码规范
- [ ] 通过本地构建 (至少一个平台)
- [ ] 添加/更新相关测试
- [ ] 更新文档 (如有 API 变更)
- [ ] 通过 linting 检查
- [ ] 解决所有 merge conflicts
- [ ] 填写完整的 PR 描述
- [ ] 关联相关 Issue (如适用)
- [ ] 标记需要的审查者

---

## 附录

### A. 相关链接

- **Azure DevOps 项目**: https://dev.azure.com/ROCm-CI/ROCm-CI/_build
- **Azure Pipelines 文档**: https://learn.microsoft.com/en-us/azure/devops/pipelines/
- **ROCm 文档**: https://rocm.docs.amd.com
- **GitHub 仓库**: https://github.com/ROCm/ROCm

### B. 配置文件路径速查

| 类型 | 路径 |
|------|------|
| GitHub Actions | `.github/workflows/` |
| Azure DevOps 全局变量 | `.azuredevops/variables-global.yml` |
| 组件构建配置 | `.azuredevops/components/*.yml` |
| 发布构建配置 | `.azuredevops/tag-builds/*.yml` |
| 构建模板 | `.azuredevops/templates/steps/` |
| 依赖配置 | `.azuredevops/dependencies/` |
| 构建脚本 | `tools/rocm-build/*.sh` |
| 文档配置 | `docs/conf.py`, `docs/sphinx/requirements.txt` |
| CODEOWNERS | `.github/CODEOWNERS` |

### C. 关键 Azure DevOps 变量

```yaml
LATEST_RELEASE_VERSION: 6.4.3
NEXT_RELEASE_VERSION: 7.0.0
LATEST_RELEASE_TAG: rocm-6.4.3

# 构建池
BASE_BUILD_POOL: ubuntu-22.04
LOW_BUILD_POOL: rocm-ci_low_build_pool
MEDIUM_BUILD_POOL: rocm-ci_medium_build_pool
HIGH_BUILD_POOL: rocm-ci_high_build_pool
ULTRA_BUILD_POOL: rocm-ci_ultra_build_pool

# 测试池
GFX942_TEST_POOL: gfx942_test_pool
GFX90A_TEST_POOL: gfx90a_test_pool
```

### D. 术语表

| 术语 | 说明 |
|------|------|
| ROCm | Radeon Open Compute - AMD 的开源 GPU 计算平台 |
| HIP | Heterogeneous-compute Interface for Portability - AMD 的 GPU 编程接口 |
| GFX | Graphics Core Next 架构代号 (如 gfx942 = MI300) |
| VMSS | Virtual Machine Scale Set - Azure 虚拟机规模集 |
| ccache | Compiler Cache - 编译缓存加速工具 |
| CTest | CMake 测试驱动程序 |
| CODEOWNERS | GitHub 代码所有权文件,自动分配审查者 |
| Unified Build | 统一构建多个相关组件的机制 |
| Sparse Checkout | Git 稀疏检出,仅下载 monorepo 的部分内容 |

---

**报告结束**

*本报告基于 2026-01-18 的代码仓库分析生成。如有更新,请重新运行分析。*
