# Jay Skills

个人维护的 AI Agent 技能集合，收录开发、文档整理、信息查询和日常工具的可复用工作流程，可通过 Skills CLI 安装到 Codex、Claude Code 等支持技能的工具中。

每个技能以 `SKILL.md` 为入口，说明何时使用、如何执行，以及需要哪些工具或环境。部分技能还附带脚本、参考资料或评测样例；安装技能不会自动安装这些外部依赖。

## 快速开始

需要 Node.js 和 npm，版本要求见 [Skills CLI 官方文档](https://github.com/vercel-labs/skills#install-a-skill)。

```bash
# 交互选择要安装的技能和目标 Agent（全局安装）
npx skills add andrejzheng/jay-skills -g

# 只安装一个技能，例如 software-engineering
npx skills add andrejzheng/jay-skills --skill software-engineering -g
```

如果只想在某个项目中使用，在该项目目录运行命令并去掉 `-g`。建议先从实际需要的技能开始，安装前查看对应说明中的工具和环境要求。

```mermaid
flowchart LR
    A[按任务选择技能] --> B[阅读 SKILL.md]
    B --> C[安装到目标 Agent]
    C --> D[描述任务或指定技能名]
    D --> E[Agent 按技能流程执行]
```

安装后，在目标 Agent 中描述需求即可；也可以明确写出技能名，例如：

> 使用 software-engineering，修复订单接口的越权读取问题，保留原响应契约并验证。

技能的实际执行依赖当前 Agent 可用的工具、账户权限和运行环境。平台或服务专用技能的要求见下方说明。

## 技能目录

点击技能名可直接查看完整用法。

### 开发与代码交付

| 技能 | 适合用来做什么 |
| --- | --- |
| [skill-eval](./skills/skill-eval/SKILL.md) | 在 Codex 中独立执行技能行为评测、比较基线并按证据评分；检查回归，明确失败与未验证范围，不额外授权外部操作。 |
| [skill-install-compat](./skills/skill-install-compat/SKILL.md) | 安装或更新技能后，检查手动调用声明并补齐 Codex 伴随配置，保留原版内容及已有配置。 |
| [sync-to-jay-skills](./skills/sync-to-jay-skills/SKILL.md) | 创建或更新技能后核对收录情况。用户已长期授权时，直接同步并发布已收录技能的更新，按需更新 README 并验证远端。首次收录先询问。 |
| [find-docs](./skills/find-docs/SKILL.md) | 通过 Context7 查官方文档，核对库、API 和 CLI 的语法及版本差异。 |
| [dts-docs](./skills/dts-docs/SKILL.md) | 识别飞渡 DTS 产品与版本，查询 Cloud、Explorer、Engine 或 SDK 官方文档，并核对项目实际接入方式。 |
| [software-engineering](./skills/software-engineering/SKILL.md) | 开发、调试与审查前端、后端和 Agent 应用。按用户任务安排界面层级和分组，必要时在相同条件下对比不同方案。验收关键改动时，分别检查实现是否符合约定、用户目标是否达成。端到端验收可使用对应环境的已知凭据或自动填充，按授权处理图形验证码并验证登录后的业务结果。也用于提示词、few-shot、工具描述与模型行为评测设计，以及生成式 UI、工具驱动组件、artifact 与流式界面顺序设计。优先复用现有能力，按需使用分支与 worktree。每个主题验证通过后，按授权主动提交、推送并核实远端，跟进 PR 与合并清理。检查未提交改动和未推送提交，范围不清时先给出交付建议再询问。登录和 Git 交付的长期授权仅限作者本人，其他使用者需自行授权。部署与 Git 交付分别核对授权，在本机或独立 CI 构建，只向业务机交付已验证的产物。交付后清理本次临时文件。 |
| [chrome-browser-validation](./skills/chrome-browser-validation/SKILL.md) | 仅限 Codex：通过官方 @Chrome 插件复用现有会话，诊断连接并完成网页调试、交互测试和截图验收；非 Codex 应用应使用自身浏览器能力。核对站点、环境和账号后可使用已授权的凭据登录。图形验证码的长期授权仅适用于作者本人，其他用户需自行授权。短信、动态码和设备批准由用户处理。 |

### 文档与工作整理

| 技能 | 适合用来做什么 |
| --- | --- |
| [git-work-report](./skills/git-work-report/SKILL.md) | 仅手动调用；默认按当前分支和今天筛选本人提交，以代码块内的中文编号输出可复制日报，保留待验证事项。 |

手动生成可复制日报：`$git-work-report 总结今天我提交的工作`。也可指定日期，例如 `$git-work-report 总结 2026-11-15 我提交的工作`。

### 学习与教学

| 技能 | 适合用来做什么 |
| --- | --- |
| [asksia-course-sync](./skills/asksia-course-sync/SKILL.md) | 手动核对 AskSia 课堂转译，统计缺失记录并按课程补存双语 Markdown。 |

### 网页与信息查询

| 技能 | 适合用来做什么 |
| --- | --- |
| [web-content-fetcher](./skills/web-content-fetcher/SKILL.md) | 提取公开网页或文章正文；读取失败时按原因选择替代方式，并说明缺失内容。 |
| [yeungnam-notices](./skills/yeungnam-notices/SKILL.md) | 查询韩国岭南大学计算机学部公告，按课程编号核对考试安排和附件修订。 |
| [yeungnam-courses](./skills/yeungnam-courses/SKILL.md) | 查询韩国岭南大学 URP 专业课程、教师、课表和学分，完整采集各学期班次并导出 CSV，区分0条与无法查询。 |
| [shenzhen-social-insurance](./skills/shenzhen-social-insurance/SKILL.md) | 在深圳社保官方门户核实医保、养老及失业待遇，查询缴费记录，指导灵活就业续保、个缴缴费基数申报与税务缴费核对。需要相关账户登录状态。 |
| [nhis-korea](./skills/nhis-korea/SKILL.md) | 操作韩国国民健康保险个人官网，核对账单、实缴月份、欠费与期限，办理已授权的自动扣款及Kakao电子账单变更。 |

### 图像与日常工具

| 技能 | 适合用来做什么 |
| --- | --- |
| [yizhen-image-download](./skills/yizhen-image-download/SKILL.md) | 从医真云电子胶片保存网页提供的 DICOM 和完整分辨率 PNG，核对全部检查、序列与切片并合并打包。 |
| [codex-imagegen](./skills/codex-imagegen/SKILL.md) | 当前 Agent 缺少原生图像工具时，通过具备图像能力的 Codex CLI 生成、编辑或找回本次调用的图片。 |
| [buddy-reroll](./skills/buddy-reroll/SKILL.md) | 定制 Claude Code 的 `/buddy` 伙伴物种、稀有度和闪光属性。依赖其内部实现，使用前查看兼容性与操作步骤。 |

## 更新已安装的技能

`software-engineering` 替代 `frontend-engineering`，保留此前整合的 `react-engineering`、`split-ui-components` 和 `maintainable-frontend-styles` 能力，并扩展后端与 Agent 工程。迁移时先核对旧安装中的本地定制，安装新技能后移除被替代的旧入口；`chrome-browser-validation` 继续独立维护，仅供 Codex 环境中的 UI 审查按需使用，非 Codex 应用使用自身浏览器能力。

`git-topic-commit-push`、`commit-before-deploy` 和 `finish-cleanly` 已并入 `software-engineering`。先安装或更新统一入口，核对本地定制和脚本中的旧调用，再移除旧安装。原有任务可直接使用 `$software-engineering`，分别参考[主题提交与推送](./skills/software-engineering/references/topic-delivery.md)、[发布检查](./skills/software-engineering/references/release.md)和[交付清理](./skills/software-engineering/references/cleanup.md)。只做本地检查、审查或收尾时不会触发发布。

`reuse-first` 已并入 `software-engineering`（参考文件 `references/reuse-first.md`），只覆盖编码任务；更新后可移除旧的 `reuse-first` 安装：`npx skills remove reuse-first -g`。

```bash
# 检查已安装技能是否有更新
npx skills check

# 更新指定技能
npx skills update software-engineering
```

更多安装、更新和移除选项见 [Skills CLI 官方文档](https://github.com/vercel-labs/skills)。

## 仓库结构与维护

```text
skills/
└── <skill-name>/
    ├── SKILL.md       # 技能入口与执行流程
    ├── references/    # 按需阅读的参考资料（可选）
    ├── scripts/       # 辅助脚本（可选）
    ├── agents/        # Agent 展示与配置元数据（可选）
    └── evals/         # 评测样例及相关文件（可选）
```

新增或修改技能时，以 `skills/<skill-name>/` 为源码入口，同步更新上方索引，并检查技能引用的文件和命令。提交前检查本地链接、技能目录覆盖和 `git diff --check`；推送后核对本地提交与远端分支是否一致。安装方法见上方“快速开始”。
