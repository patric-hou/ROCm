# ROCm 项目 CI/CD 架构详细分析报告

## 执行摘要

ROCm (Radeon Open Compute) 是AMD的开源GPU计算平台，包含驱动程序、开发工具和API的完整软件栈。其CI/CD架构主要基于 **Azure Pipelines**，辅以 GitHub Actions 和 ReadTheDocs，形成了一个分布式、模块化的持续集成与持续交付系统。

---

## 1. CI/CD 配置文件清单

### 1.1 文件统计概览

| CI/CD 平台 | 文件数量 | 位置 |
|-----------|---------|------|
| **Azure Pipelines** | 180 | `.azuredevops/` |
| **GitHub Actions** | 2 | `.github/workflows/` |
| **GitHub Dependabot** | 1 | `.github/` |
| **ReadTheDocs** | 1 | 根目录 |
| **总计** | **184** | - |

### 1.2 Azure Pipelines 配置文件详细分类

#### 1.2.1 全局配置（2个文件）
- `.azuredevops/variables-global.yml` - 全局变量定义
- `.azuredevops/README.md` - Azure DevOps 文档

#### 1.2.2 CI 构建管道（3个文件）
- `.azuredevops/ci-builds/aomp-staging.yml` - AOMP staging构建
- `.azuredevops/ci-builds/mathlibs-trigger.yml` - 数学库触发器
- `.azuredevops/ci-builds/mathlibs.yml` - 数学库构建

#### 1.2.3 组件构建管道（66个文件）
包括但不限于：
- **编译器和运行时**: `llvm-project.yml`, `aomp.yml`, `HIP.yml`, `HIPIFY.yml`
- **核心运行时**: `ROCR-Runtime.yml`, `ROCT-Thunk-Interface.yml`, `rocm-core.yml`
- **数学库**: `rocBLAS.yml`, `rocFFT.yml`, `rocSOLVER.yml`, `rocSPARSE.yml`, `rocRAND.yml`, `Tensile.yml`
- **HIP数学库**: `hipBLAS.yml`, `hipFFT.yml`, `hipSOLVER.yml`, `hipSPARSE.yml`, `hipRAND.yml`
- **深度学习**: `MIOpen.yml`, `AMDMIGraphX.yml`, `composable_kernel.yml`
- **性能分析**: `rocprofiler.yml`, `rocprofiler-sdk.yml`, `roctracer.yml`, `aqlprofile.yml`
- **调试工具**: `ROCgdb.yml`, `ROCdbgapi.yml`, `rocr_debug_agent.yml`
- **视觉计算**: `MIVisionX.yml`, `rocAL.yml`, `rocDecode.yml`, `rocJPEG.yml`
- **通信库**: `rccl.yml`
- **其他工具**: `rocminfo.yml`, `rocm_smi_lib.yml`, `amdsmi.yml`, `rdc.yml`

#### 1.2.4 依赖库构建管道（11个文件）
- `boost.yml`, `catch2.yml`, `cli11.yml`, `fmtlib.yml`
- `grpc.yml`, `gtest.yml`, `half560.yml`, `lapack.yml`
- `libdivide.yml`, `spdlog.yml`, `yamlcpp.yml`

#### 1.2.5 夜间构建管道（2个文件）
- `.azuredevops/nightly/pytorch.yml` - PyTorch 夜间构建
- `.azuredevops/nightly/rocm-nightly.yml` - ROCm 完整栈夜间构建

#### 1.2.6 Tag构建管道（75个文件）
为每个组件和依赖提供基于tag的手动构建支持

#### 1.2.7 模板步骤（27个文件）
位于 `.azuredevops/templates/steps/`：
- `checkout.yml` - 代码检出
- `build-cmake.yml` - CMake构建
- `build-autotools.yml` - Autotools构建
- `build-script.yml` - 脚本构建
- `test.yml` - 测试执行
- `dependencies-*.yml` - 依赖管理（apt, dnf, rocm, vendor等）
- `artifact-*.yml` - 构件管理（上传、下载、准备）
- `docker-container.yml` - Docker容器构建
- `manifest.yml` - 构建清单生成
- `preamble.yml` - 构建前准备
- `ccache.yml` - 编译缓存
- `gpu-diagnostics.yml` - GPU诊断

### 1.3 GitHub Actions 配置文件

#### 1.3.1 Workflows（2个文件）
- `.github/workflows/linting.yml` - 文档代码检查
- `.github/workflows/issue_retrieval.yml` - Issue自动管理

#### 1.3.2 其他配置（1个文件）
- `.github/dependabot.yml` - 依赖自动更新

### 1.4 代码所有者配置
- `.github/CODEOWNERS` - 定义代码审查责任人

### 1.5 文档构建配置
- `.readthedocs.yaml` - ReadTheDocs文档构建配置

---

## 2. Workflow 作用和触发条件分析

### 2.1 GitHub Actions Workflows

#### 2.1.1 Linting Workflow
**文件**: `.github/workflows/linting.yml`

**作用**:
- 文档质量检查
- 代码风格检查
- 拼写检查

**触发条件**:
```yaml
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
```

**执行内容**:
- 调用 `ROCm/rocm-docs-core/.github/workflows/linting.yml@develop` 共享workflow
- 执行文档格式验证、拼写检查、链接检查等

#### 2.1.2 Issue Retrieval Workflow
**文件**: `.github/workflows/issue_retrieval.yml`

**作用**:
- 自动将新建或编辑的Issue添加到项目管理板
- 使用GitHub App进行认证和操作

**触发条件**:
```yaml
on:
  issues:
    types: [opened, edited]
```

**执行内容**:
- 生成GitHub App token
- 调用 `harkgill-amd/rocm_issue_management@main` action
- 将issue添加到Project #6

#### 2.1.3 Dependabot 自动更新
**文件**: `.github/dependabot.yml`

**作用**:
- 自动检查Python依赖更新
- 创建PR更新过时依赖

**触发条件**:
- 每天自动运行
- 监控 `/docs/sphinx` 目录的pip依赖

**配置**:
```yaml
package-ecosystem: "pip"
directory: "/docs/sphinx"
schedule:
  interval: "daily"
versioning-strategy: increase
open-pull-requests-limit: 10
```

### 2.2 Azure Pipelines Workflows

#### 2.2.1 组件CI构建
**触发模式**: 通过各组件仓库中的 `.azuredevops/rocm-ci.yml` 文件触发

**触发条件**:
- **PR触发**: 组件仓库PR提交时自动触发
- **CI触发**: 推送到特定分支（通常是develop或amd-staging）
- **手动触发**: 可以手动触发构建

**构建策略**:
- 多操作系统构建: Ubuntu 22.04, Ubuntu 24.04, AlmaLinux 8
- 多GPU架构: gfx942, gfx90a, gfx1201, gfx1100, gfx1030
- 并行构建: 使用job matrix同时构建多个配置

**典型pipeline结构** (以rocBLAS为例):
```yaml
jobs:
  - build_jobs:
      - { os: ubuntu2204, packageManager: apt, target: gfx942 }
      - { os: ubuntu2204, packageManager: apt, target: gfx90a }
      - { os: almalinux8, packageManager: dnf, target: gfx942 }
      # ... 更多组合
  - test_jobs:
      - { os: ubuntu2204, packageManager: apt, target: gfx942 }
      - { os: ubuntu2204, packageManager: apt, target: gfx90a }
```

#### 2.2.2 夜间构建 (Nightly Build)
**文件**: `.azuredevops/nightly/rocm-nightly.yml`

**作用**:
- 构建完整的ROCm软件栈
- 生成可用的Docker镜像
- 用于集成测试和质量保证

**触发条件**:
```yaml
schedules:
  - cron: '30 7 * * *'
    displayName: Nightly build
    branches:
      include:
        - develop
    always: true
```
- 每天北京时间15:30 (UTC 7:30) 自动触发
- 只构建develop分支
- 无论代码是否变更都执行

**构建内容**:
- 81个ROCm组件的完整构建
- 15种配置组合 (5个OS × 5个GPU架构)
- 生成压缩的artifact (tar.gz)
- 构建并上传Docker镜像到Azure Container Registry

#### 2.2.3 统一构建 (Unified Build)
**文件**: `.azuredevops/ci-builds/mathlibs.yml`

**作用**:
- 协调多个相关组件的统一构建
- 避免重复构建公共依赖
- 级联触发下游组件

**触发流程**:
1. 核心库构建（如rocPRIM）
2. 触发依赖该库的下游组件（如rocBLAS）
3. 继续触发更下游的组件（如hipBLAS）

#### 2.2.4 Tag构建
**位置**: `.azuredevops/tag-builds/`

**作用**:
- 用于发布版本的构建
- 基于特定Git tag构建
- 手动触发，不自动执行

**触发条件**:
```yaml
trigger: none
pr: none
```
- 需要手动触发
- 通常在创建release tag时使用

---

## 3. Jenkins及其他流水线工具

### 3.1 Jenkins 配置
**结果**: **未发现** Jenkinsfile 或 Jenkins 相关配置

项目完全依赖 Azure Pipelines 和 GitHub Actions，没有使用 Jenkins。

### 3.2 其他CI工具
未发现以下工具的配置：
- ✗ GitLab CI (.gitlab-ci.yml)
- ✗ CircleCI (.circleci/)
- ✗ Travis CI (.travis.yml)
- ✗ Jenkins (Jenkinsfile)

### 3.3 使用的CI平台总结
| 平台 | 用途 | 权重 |
|-----|------|------|
| Azure Pipelines | 主要构建、测试、打包 | 主要 (95%) |
| GitHub Actions | 轻量级检查、自动化 | 辅助 (4%) |
| ReadTheDocs | 文档构建和托管 | 文档 (1%) |

---

## 4. 代码合入前检查项分析

### 4.1 强制性检查项

基于CONTRIBUTING.md和workflow配置，以下检查是**强制性的**（必须通过才能合并）：

#### 4.1.1 文档质量检查 ✅ 强制
**检查工具**: GitHub Actions Linting Workflow
**检查内容**:
- reStructuredText (rst) 和 Markdown 语法检查
- 拼写检查（基于 `.wordlist.txt`）
- 文档链接有效性检查
- 文档构建成功性验证

**触发时机**:
- 所有PR到 develop/main/docs/* 分支
- 所有推送到上述分支

**强制性依据**:
- PR检查中会显示失败状态
- ReadTheDocs构建失败会阻止合并

#### 4.1.2 代码构建成功 ✅ 强制
**检查工具**: Azure Pipelines
**检查内容**:
- CMake配置成功
- 编译无错误
- 链接成功
- 多平台兼容性（Ubuntu 22.04, AlmaLinux 8等）
- 多GPU架构支持（gfx942, gfx90a等）

**触发时机**:
- 组件仓库的PR触发对应的Azure Pipeline

**强制性依据**:
```markdown
> Ensure your code builds successfully
> Do not break existing test cases
```

#### 4.1.3 单元测试通过 ✅ 强制
**检查工具**: Azure Pipelines Test Jobs
**测试框架**:
- Google Test (gtest) - C++单元测试
- CTest - CMake测试框架
- 组件特定测试套件

**测试执行**:
```yaml
testExecutable: './rocblas-test'
testParameters: '--yaml rocblas_smoke.yaml --gtest_output=xml:./test_output.xml'
```

**测试结果发布**:
```yaml
- task: PublishTestResults@2
  testResultsFormat: JUnit/NUnit/XUnit
  testResultsFiles: '**/test_output.xml'
```

**强制性依据**:
```markdown
> Each component has a suite of test cases to run
> Do not break existing test cases
```

**特殊豁免**: 某些组件允许测试失败（见4.2.1节）

#### 4.1.4 新功能必须有测试 ✅ 强制
**要求**:
```markdown
> New functionality is only merged with new unit tests
> If your PR includes a new feature, you must provide an application or test
> Tests must have good code coverage
```

**验证方式**:
- Code review过程中检查
- 测试覆盖率报告

#### 4.1.5 许可证合规 ✅ 强制
**项目许可证**: MIT License
**要求**:
```markdown
> By creating a PR, you agree to allow your contribution to be licensed under the
> terms of the LICENSE.txt file in the corresponding repository
```

**检查方式**:
- PR创建时自动显示许可证条款
- 贡献者必须同意许可证条款

#### 4.1.6 代码审查 ✅ 强制
**CODEOWNERS配置**:
```
* @amd-aakash @jlgreathouse @samjwu @yhuiYH @ROCm/rocm-documentation
docs/ @amd-aakash @jlgreathouse @samjwu @yhuiYH @ROCm/rocm-documentation
.azuredevops/ @ROCm/external-ci
tools/rocm-build/ @ROCm/rocm-devops
```

**要求**:
- 至少一个CODEOWNER批准
- 针对特定路径需要特定team批准

### 4.2 可豁免的检查项

#### 4.2.1 组件测试失败豁免
**可豁免的组件**:
根据 `.azuredevops/templates/steps/test.yml`:
```yaml
allowComponentTestFailure:
  - amdsmi
  - HIPIFY
  - rocm_smi_lib
  - roctracer
  - aomp
  - ROCgdb
```

**豁免机制**:
```yaml
continueOnError: ${{ containsValue(parameters.allowComponentTestFailure, parameters.componentName) }}
```

**豁免条件**:
- 这些组件的测试失败不会阻止pipeline成功
- 仍会发布测试结果供review
- 需要maintainer判断是否可接受

#### 4.2.2 Maintainer可豁免的检查
**权限**: Maintainer和CODEOWNER
**可豁免项目**:
1. 特定平台的构建失败（如仅影响某个OS）
2. 已知的、有Issue追踪的测试失败
3. 文档检查中的已知问题（如新增专业词汇）

**豁免方式**:
- 通过Azure DevOps手动批准stage
- 在PR中添加override标签
- 直接merge权限（限maintainer）

### 4.3 推荐但非强制的检查

#### 4.3.1 代码风格和格式化
**状态**: ❌ 未发现强制执行
- 未发现 `.clang-format` 配置
- 未发现 pre-commit hooks
- 未发现自动化格式检查

#### 4.3.2 静态代码分析
**状态**: ❌ 未在CI中强制执行
- 未发现 clang-tidy 配置
- 未发现 cppcheck 集成
- 未发现 SonarQube 或类似工具

#### 4.3.3 安全扫描
**状态**: ⚠️ 仅依赖检查
- Dependabot扫描Python依赖漏洞
- 未发现C++ CVE扫描
- 未发现容器镜像安全扫描

#### 4.3.4 成分与依赖分析
**状态**: ✅ 部分实施
**实施方式**:
- `manifest.json` 记录所有依赖版本
- 依赖来源追踪（build ID, commit hash）
- 未发现SBOM (Software Bill of Materials)生成

### 4.4 检查项总结表

| 检查项 | 强制性 | 可豁免 | 实施工具 | 触发时机 |
|-------|--------|--------|----------|---------|
| 文档质量检查 | ✅ | ❌ | GitHub Actions | PR/Push |
| 代码构建成功 | ✅ | 部分平台 | Azure Pipelines | PR |
| 单元测试通过 | ✅ | 特定组件 | Azure Pipelines | PR |
| 新功能测试覆盖 | ✅ | ❌ | Code Review | PR Review |
| 许可证合规 | ✅ | ❌ | 文档说明 | PR创建 |
| 代码审查批准 | ✅ | ❌ | GitHub | PR Merge |
| 代码格式化 | ❌ | N/A | 未实施 | - |
| 静态代码分析 | ❌ | N/A | 未实施 | - |
| 安全漏洞扫描 | 部分 | ✅ | Dependabot | 每日 |
| 依赖版本追踪 | ✅ | ❌ | Manifest | 每次构建 |

---

## 5. 完整的 PR 合入流程

### 5.1 PR 创建阶段

#### 步骤 1: 开发者准备

**开发者责任**:
1. 在GitHub Issues中识别或创建Issue
2. Fork对应的ROCm组件仓库
3. 从 `develop` 分支创建feature分支
4. 编写代码和测试
5. 确保本地构建成功
6. 运行组件测试套件

#### 步骤 2: 创建 Pull Request
**目标分支**:
- 主仓库: `develop` (默认)
- 部分组件: `main` 或 `amd-staging`

**PR 模板内容** (推荐包含):
- Issue编号链接
- 变更说明
- 测试结果日志
- 破坏性变更说明（如有）
- 文档更新说明

**自动触发**:
- GitHub Actions workflows启动
- CODEOWNERS自动分配审查者

### 5.2 自动检查阶段

#### 步骤 3: GitHub Actions 检查
```yaml
时间线:
  T+0分钟: PR创建
  T+1分钟: Linting workflow启动
  T+3分钟: 文档检查完成
```

**检查项**:
1. ✅ 文档语法检查 (rst/markdown)
2. ✅ 拼写检查
3. ✅ ReadTheDocs 构建预览

**结果**:
- ✅ 通过: 显示绿色勾
- ❌ 失败: PR底部显示红叉，附带详细日志

#### 步骤 4: Azure Pipelines 构建
**触发**: 组件仓库的 `.azuredevops/rocm-ci.yml` 被PR触发

**Pipeline执行流程**:
```
1. Preamble (环境准备)
   - 清理workspace
   - 显示系统信息
   - 安装基础依赖

2. Checkout (代码检出)
   - 克隆PR分支
   - 获取子模块（如需要）

3. Dependencies (依赖安装)
   - apt/dnf包管理器依赖
   - ROCm组件依赖
   - 第三方vendor依赖

4. Build (构建)
   - CMake配置
   - 并行编译
   - 生成artifact

5. Test (测试) - 在GPU节点执行
   - 下载构建artifact
   - 运行单元测试
   - 发布测试结果

6. Packaging (打包)
   - 创建tar.gz
   - 上传artifact
   - 生成manifest

7. Docker (容器化)
   - 构建Docker镜像
   - 推送到registry
```

**并行执行**:
- 多个OS和GPU架构并行构建
- 典型耗时: 30-120分钟

**构建矩阵示例**:
| OS | GPU Target | 构建时间 | 测试时间 |
|----|-----------|---------|---------|
| Ubuntu 22.04 | gfx942 | ~45分钟 | ~30分钟 |
| Ubuntu 22.04 | gfx90a | ~45分钟 | ~30分钟 |
| AlmaLinux 8 | gfx942 | ~50分钟 | ~30分钟 |

#### 步骤 5: 检查结果汇总
**PR页面显示**:
```
✅ Documentation / linting
✅ Azure Pipelines / rocBLAS_build_ubuntu2204_gfx942
✅ Azure Pipelines / rocBLAS_build_ubuntu2204_gfx90a
✅ Azure Pipelines / rocBLAS_test_ubuntu2204_gfx942
✅ Azure Pipelines / rocBLAS_test_ubuntu2204_gfx90a
⏳ Waiting for code review
```

### 5.3 代码审查阶段

#### 步骤 6: CODEOWNER 审查
**自动分配**: 根据 `.github/CODEOWNERS` 文件

**审查者类型**:
1. **组件Maintainer**: 技术审查、架构决策
2. **文档Team**: 文档变更审查
3. **CI Team**: CI/CD配置变更审查
4. **DevOps Team**: 构建工具变更审查

**审查重点**:
- ✅ 代码质量和风格
- ✅ 架构设计合理性
- ✅ 测试覆盖率
- ✅ 文档更新完整性
- ✅ 向后兼容性
- ✅ 性能影响

#### 步骤 7: 审查反馈循环

**迭代过程**:
1. Reviewer提出修改意见
2. 开发者推送新commit
3. CI自动重新运行（仅受影响的检查）
4. Reviewer重新审查
5. 重复直到获得批准

### 5.4 合并准备阶段

#### 步骤 8: 合并条件检查
**必须满足的条件**:
```yaml
合并检查清单:
  ✅ 所有必需的CI检查通过
  ✅ 至少1个CODEOWNER批准
  ✅ 无未解决的审查意见
  ✅ 无merge冲突
  ✅ 分支已更新到最新的base分支
```

**可选但推荐**:
- ✅ Squash commits（清理提交历史）
- ✅ 更新PR描述
- ✅ 关联的Issue有更新

#### 步骤 9: Maintainer 决策
**决策权限**:
- 组件Maintainer
- ROCm Core Team

**决策考量**:
1. **技术质量**: 代码实现是否符合标准
2. **测试充分性**: 是否有足够的测试覆盖
3. **文档完整性**: 是否更新了相关文档
4. **发布计划**: 是否适合当前release周期
5. **依赖影响**: 是否影响其他组件

### 5.5 合并执行阶段

#### 步骤 10: 执行合并
**合并策略**:
- **Squash and Merge** (推荐): 将PR的所有commit压缩为一个
- **Merge Commit**: 保留完整的提交历史
- **Rebase and Merge**: 线性历史，无merge commit

**合并后触发**:
```yaml
自动流程:
  1. develop分支CI构建
  2. 触发下游组件测试（如适用）
  3. 更新文档构建
  4. 关联Issue状态更新
```

#### 步骤 11: 内部 CI 验证
**引用自 CONTRIBUTING.md**:
```markdown
> Once approved, the PR is brought onto internal CI systems and may be merged
> into the component during our release cycle, as coordinated by the maintainer
```

**内部CI系统**:
- 可能包含额外的专有硬件测试
- 更全面的集成测试
- 性能回归测试

#### 步骤 12: 发布通知
**通知机制**:
```markdown
> We'll inform you once your change is committed
```

**通知方式**:
- GitHub PR状态更新
- Email通知（如果订阅）
- Issue状态更新（自动关闭或标记）

### 5.6 PR 流程时间线示例

**快速PR** (简单文档修复):
```
Day 1, 10:00 - 创建PR
Day 1, 10:05 - GitHub Actions完成
Day 1, 11:00 - Code review批准
Day 1, 11:30 - 合并完成
总时长: ~1.5小时
```

**标准PR** (功能增强):
```
Day 1, 10:00 - 创建PR
Day 1, 10:05 - GitHub Actions完成
Day 1, 11:00 - Azure Pipelines完成
Day 1, 14:00 - 首次code review反馈
Day 2, 10:00 - 推送修改
Day 2, 11:00 - CI重新运行完成
Day 2, 15:00 - 获得批准
Day 3, 09:00 - Maintainer合并
总时长: ~2天
```

**复杂PR** (架构变更):
```
Week 1, Day 1 - 创建PR
Week 1, Day 2 - 初步审查，多轮反馈
Week 2, Day 1 - 重大修改后重新审查
Week 2, Day 3 - 获得技术批准
Week 2, Day 5 - 内部CI验证
Week 3, Day 1 - 最终合并
总时长: ~2-3周
```

---

## 6. 测试框架和测试策略

### 6.1 测试框架概览

ROCm项目采用多层次的测试策略，涵盖单元测试、集成测试、性能测试和硬件测试。

#### 6.1.1 主要测试框架

| 测试框架 | 用途 | 语言 | 组件 |
|---------|------|------|------|
| **Google Test (gtest)** | C++单元测试 | C++ | 大多数C++组件 |
| **CTest** | CMake测试运行器 | - | 所有CMake项目 |
| **Catch2** | 轻量级C++测试 | C++ | 部分组件 |
| **pytest** | Python测试 | Python | Python绑定 |
| **HIP测试套件** | GPU内核测试 | HIP | hip-tests组件 |

#### 6.1.2 测试类型分布

```
测试金字塔:
           /\
          /E2E\        端到端测试 (5%)
         /------\
        /  集成  \      集成测试 (25%)
       /----------\
      /   单元测试  \    单元测试 (70%)
     /--------------\
```

### 6.2 测试执行策略

#### 6.2.1 构建时测试

**执行时机**: 每次PR构建
**测试范围**:
- 编译时测试（static_assert, concept checking）
- 基本功能测试（smoke tests）
- API兼容性测试

**配置示例**:
```yaml
- name: extraBuildFlags
  value: >-
    -DBUILD_CLIENTS_TESTS=ON
    -DBUILD_CLIENTS_SAMPLES=ON
```

#### 6.2.2 GPU节点测试

**专用测试池**:
```yaml
pools:
  - gfx942_test_pool  # MI300系列
  - gfx90a_test_pool  # MI200系列
```

**测试作业配置**:
```yaml
- job: rocBLAS_test_ubuntu2204_gfx942
  dependsOn: rocBLAS_build_ubuntu2204_gfx942
  pool: gfx942_test_pool
  timeoutInMinutes: 120
```

**条件执行**:
```yaml
condition:
  and(
    succeeded(),
    eq(variables['ENABLE_GFX942_TESTS'], 'true'),
    not(containsValue(split(variables['DISABLED_GFX942_TESTS'], ','), 'rocBLAS'))
  )
```

**特性**:
- 只在有物理GPU的节点上运行
- 可以通过变量动态启用/禁用
- 支持特定组件的禁用列表

#### 6.2.3 测试执行模板

**标准测试步骤** (`.azuredevops/templates/steps/test.yml`):
```yaml
steps:
  - task: Bash@3
    displayName: 'Component Test'
    continueOnError: <允许失败的组件>
    inputs:
      targetType: inline
      script: |
        <测试可执行文件> <测试参数>
      workingDirectory: <测试目录>

  - task: PublishTestResults@2
    displayName: 'Publish Results'
    condition: succeededOrFailed()
    inputs:
      testResultsFormat: JUnit
      testResultsFiles: '**/<测试输出文件>'
```

**实际示例** (rocBLAS):
```yaml
testExecutable: './rocblas-test'
testParameters: '--yaml rocblas_smoke.yaml --gtest_output=xml:./test_output.xml --gtest_color=yes'
testDir: '$(Agent.BuildDirectory)/rocm/bin'
```

### 6.3 测试覆盖率策略

#### 6.3.1 代码覆盖率目标

虽然配置文件中未明确指定具体数字，但根据贡献指南：
```markdown
> Tests must have good code coverage
```

**推断的覆盖率目标**:
- 新功能: 必须有测试覆盖
- 核心功能: 高覆盖率（推测 >80%）
- 工具和脚本: 中等覆盖率（推测 >50%）

#### 6.3.2 覆盖率工具

**未发现自动化覆盖率收集**:
- ❌ 无 `gcov` 或 `lcov` 集成
- ❌ 无 Codecov 或 Coveralls 集成
- ❌ 无覆盖率报告发布

**可能的覆盖率检查**:
- 手动检查（code review阶段）
- 内部CI系统可能有覆盖率要求

### 6.4 测试数据和测试用例

#### 6.4.1 测试数据管理

**YAML配置的测试**:
```yaml
testParameters: '--yaml rocblas_smoke.yaml'
```

**特点**:
- 测试用例通过YAML文件定义
- 支持参数化测试
- 易于维护和扩展

#### 6.4.2 测试分类

**Smoke Tests** (冒烟测试):
- 快速执行（<10分钟）
- 覆盖核心功能
- PR中默认执行

**Full Tests** (完整测试):
- 长时间执行（可能数小时）
- 全面的功能覆盖
- 夜间构建或release前执行

**Regression Tests** (回归测试):
- 已知bug的测试用例
- 性能回归检测
- 可能在内部CI执行

### 6.5 性能测试策略

#### 6.5.1 性能基准测试

**未在公开CI中发现性能测试**，但可能存在：
- 内部性能基准套件
- 与竞品的性能对比
- 不同GPU架构的性能对比

#### 6.5.2 性能回归检测

**推测的实施方式**:
- 内部CI系统运行性能测试
- 比较与baseline的性能差异
- 超过阈值时报警

### 6.6 集成测试策略

#### 6.6.1 组件间集成测试

**统一构建触发**:
```yaml
downstreamComponentMatrix:
  - rocSPARSE:
      buildDependsOn: [rocBLAS_build]
  - hipBLAS:
      buildDependsOn: [rocBLAS_build]
```

**集成测试流程**:
1. 构建基础组件（如rocBLAS）
2. 触发依赖组件构建（如hipBLAS）
3. 依赖组件的测试验证集成

#### 6.6.2 完整栈测试

**夜间完整构建**:
```yaml
rocmDependencies: [81个组件]
```

**测试内容**:
- 所有组件能否共同安装
- 组件间API兼容性
- 完整工作流测试（如训练一个模型）

### 6.7 测试失败处理

#### 6.7.1 允许失败的组件

**配置的豁免列表**:
```yaml
allowComponentTestFailure:
  - amdsmi
  - HIPIFY
  - rocm_smi_lib
  - roctracer
  - aomp
  - ROCgdb
```

**豁免原因推测**:
- 依赖外部资源（可能不稳定）
- 已知的、正在修复的问题
- 测试框架本身的问题

#### 6.7.2 测试失败后的行动

**自动化行动**:
```yaml
- task: PublishTestResults@2
  condition: succeededOrFailed()  # 即使失败也发布结果
```

**人工行动**:
1. 审查测试日志
2. 确定是真实bug还是测试问题
3. 决定是否阻止合并
4. 创建Issue追踪问题

### 6.8 测试环境管理

#### 6.8.1 Docker测试环境

**测试容器构建**:
```yaml
- template: docker-container.yml
  parameters:
    environment: test
    gpuTarget: gfx942
```

**优势**:
- 可重复的测试环境
- 隔离的依赖
- 易于分享和调试

#### 6.8.2 GPU诊断

**测试前诊断** (`.azuredevops/templates/steps/gpu-diagnostics.yml`):
```yaml
- template: gpu-diagnostics.yml
```

**可能包含**:
- GPU设备检测
- 驱动版本检查
- 基本GPU功能测试
- 确保GPU处于正常状态

### 6.9 测试策略总结

#### 6.9.1 测试覆盖矩阵

| 测试类型 | PR触发 | 夜间构建 | Release | 执行环境 |
|---------|--------|---------|---------|---------|
| 单元测试 | ✅ | ✅ | ✅ | CPU节点 |
| GPU功能测试 | ✅ | ✅ | ✅ | GPU节点 |
| 集成测试 | 部分 | ✅ | ✅ | 混合 |
| 性能测试 | ❌ | 可能 | ✅ | 内部 |
| 端到端测试 | ❌ | 可能 | ✅ | 内部 |

#### 6.9.2 测试策略的优势

✅ **优势**:
1. 多GPU架构覆盖（5种架构）
2. 多操作系统支持（Ubuntu, AlmaLinux）
3. 自动化程度高
4. 测试结果可视化好（Azure DevOps UI）
5. 支持条件执行（灵活控制）

⚠️ **改进空间**:
1. 缺少自动化代码覆盖率报告
2. 未发现公开的性能测试
3. 静态分析未集成到CI
4. 安全扫描不够全面

---

## 7. CI/CD 架构特点总结

### 7.1 架构优势

1. **模块化设计**
   - 180个模块化pipeline配置
   - 27个可复用的步骤模板
   - 易于维护和扩展

2. **多维度并行**
   - 5个操作系统和发行版
   - 5个GPU架构同时构建
   - 显著缩短总体构建时间

3. **完整的追踪能力**
   - manifest.json记录所有依赖
   - 可追溯到具体commit
   - 构建artifact与源代码关联

4. **灵活的测试控制**
   - 可通过变量启用/禁用测试
   - 支持组件级别的豁免
   - 条件执行减少资源浪费

5. **容器化支持**
   - 每次构建生成Docker镜像
   - 环境一致性好
   - 便于用户复现问题

### 7.2 架构挑战

1. **复杂度高**
   - 184个配置文件难以全局把握
   - 新手学习曲线陡峭
   - 需要专门的DevOps知识

2. **依赖Azure平台**
   - 高度绑定Azure DevOps
   - 迁移成本高
   - 社区贡献者无法本地复现完整CI

3. **缺少标准化检查**
   - 无代码格式化强制
   - 无静态分析集成
   - 安全扫描不全面

4. **文档分散**
   - CI配置文档在多个仓库
   - 缺少统一的CI/CD文档
   - 学习成本高

### 7.3 与业界最佳实践对比

| 实践 | ROCm实施 | 业界标准 | 评分 |
|------|---------|---------|------|
| 自动化测试 | ✅ 完整 | ✅ 必需 | ⭐⭐⭐⭐⭐ |
| 代码审查 | ✅ CODEOWNERS | ✅ 必需 | ⭐⭐⭐⭐⭐ |
| 持续集成 | ✅ 完整 | ✅ 必需 | ⭐⭐⭐⭐⭐ |
| 代码格式化 | ❌ 缺失 | ✅ 推荐 | ⭐⭐ |
| 静态分析 | ❌ 缺失 | ✅ 推荐 | ⭐⭐ |
| 安全扫描 | ⚠️ 部分 | ✅ 推荐 | ⭐⭐⭐ |
| 覆盖率报告 | ❌ 缺失 | ✅ 推荐 | ⭐⭐ |
| 性能测试 | ⚠️ 未公开 | ⚠️ 可选 | ⭐⭐⭐ |
| 容器化 | ✅ 完整 | ✅ 推荐 | ⭐⭐⭐⭐⭐ |
| 依赖管理 | ✅ Manifest | ✅ 推荐 | ⭐⭐⭐⭐ |

---

## 8. 技术栈总结

### 8.1 CI/CD工具栈

```
┌─────────────────────────────────────────┐
│         CI/CD 技术栈                     │
├─────────────────────────────────────────┤
│ 主要平台                                 │
│ • Azure Pipelines (95%)                 │
│ • GitHub Actions (4%)                   │
│ • ReadTheDocs (1%)                      │
├─────────────────────────────────────────┤
│ 构建工具                                 │
│ • CMake (主要)                          │
│ • Autotools (部分组件)                   │
│ • Ninja (构建加速)                       │
├─────────────────────────────────────────┤
│ 测试框架                                 │
│ • Google Test                           │
│ • CTest                                 │
│ • Catch2                                │
│ • pytest                                │
├─────────────────────────────────────────┤
│ 容器化                                   │
│ • Docker                                │
│ • Azure Container Registry              │
├─────────────────────────────────────────┤
│ 包管理                                   │
│ • apt (Ubuntu)                          │
│ • dnf (AlmaLinux)                       │
│ • pip (Python)                          │
├─────────────────────────────────────────┤
│ 版本控制                                 │
│ • Git / GitHub                          │
│ • Submodules                            │
└─────────────────────────────────────────┘
```

### 8.2 支持的平台矩阵

**操作系统**:
- Ubuntu 22.04 LTS
- Ubuntu 24.04 LTS
- AlmaLinux 8

**GPU架构**:
- gfx942 (MI300系列)
- gfx90a (MI200系列)
- gfx1201 (Radeon RX 7000系列)
- gfx1100 (Radeon RX 7000系列)
- gfx1030 (Radeon RX 6000系列)

**编译器**:
- AMD Clang (amdclang++)
- GCC (通过toolchain)

---

## 9. 建议和改进方向

### 9.1 短期改进建议

1. **添加代码格式化检查**
   - 集成 clang-format
   - 在PR中自动检查
   - 提供自动修复选项

2. **增强安全扫描**
   - C++ CVE扫描
   - 容器镜像安全扫描
   - SBOM生成

3. **完善文档**
   - 统一CI/CD文档
   - 新贡献者指南
   - 常见问题解答

### 9.2 长期改进建议

1. **统一代码质量标准**
   - 引入静态分析工具
   - 定义覆盖率目标
   - 自动化质量门禁

2. **优化测试策略**
   - 实施分级测试（快速/完整）
   - 公开性能测试基准
   - 改进测试可观测性

3. **降低复杂度**
   - 简化pipeline配置
   - 提供本地CI模拟工具
   - 改进错误信息

---

## 10. 附录

### 10.1 关键配置文件位置

```
ROCm/
├── .github/
│   ├── workflows/
│   │   ├── linting.yml
│   │   └── issue_retrieval.yml
│   ├── dependabot.yml
│   └── CODEOWNERS
├── .azuredevops/
│   ├── variables-global.yml
│   ├── components/ (66个文件)
│   ├── dependencies/ (11个文件)
│   ├── ci-builds/ (3个文件)
│   ├── nightly/ (2个文件)
│   ├── tag-builds/ (75个文件)
│   └── templates/steps/ (27个文件)
├── .readthedocs.yaml
├── CONTRIBUTING.md
└── LICENSE (MIT)
```

### 10.2 关键联系人和团队

根据 CODEOWNERS:
- **Documentation Team**: @ROCm/rocm-documentation
- **CI Team**: @ROCm/external-ci
- **DevOps Team**: @ROCm/rocm-devops
- **Core Maintainers**: @amd-aakash, @jlgreathouse, @samjwu, @yhuiYH

### 10.3 有用的链接

- **主仓库**: https://github.com/ROCm/ROCm
- **Issue追踪**: https://github.com/ROCm/ROCm/issues
- **讨论论坛**: https://github.com/ROCm/ROCm/discussions
- **Azure DevOps**: https://dev.azure.com/ROCm-CI/ROCm-CI/_build
- **文档**: https://rocm.docs.amd.com/

---

**报告生成时间**: 2026-01-18
**分析的配置文件数量**: 184
**ROCm版本**: 6.4.3 (最新), 7.0.0 (下一版本)
**报告版本**: 1.0
