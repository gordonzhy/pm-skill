# 平台功能支持矩阵

[产品概览](../README.zh-CN.md) · [English](platform-support.md)

**Codex ✅ 可体验 · Claude Code 🚧 尚未就绪 · DSH 🚧 尚未就绪**

截至 2026-10-22，主矩阵以现有 Skill + 可选 PM Server 日常管理工作流为基线。Codex 已在实际使用中验证，覆盖经理主导的派发、接续、交接及证据验收，不因新版 native CLI 实验尚未完成而判为不可用。Claude Code 和 DSH 具备通用规则及部分适配，尚未完成平台可用性验证。

✅ 已验证可用 · 🚧 尚未就绪。格内短说明交代仍需补齐的实现或平台验证。

| 功能 | Codex | Claude Code | DSH |
| --- | --- | --- | --- |
| 安装／使用 | ✅ 标准 Skill 安装及实际使用已验证 [1] | 🚧 有宿主发现机制指引，待加载验证 [1] | 🚧 有宿主发现机制指引，待加载验证 [1] |
| 规划／任务记录 | ✅ 规则及任务工具已实际验证 [2] | 🚧 通用规则／工具具备，待平台使用验证 [2] | 🚧 通用规则／工具具备，待平台使用验证 [2] |
| 经理派发／接续 | ✅ 现有经理主导工作流已验证 [4] | 🚧 原生会话协作待接通验证 [4] | 🚧 原生会话协作待接通验证 [4] |
| 交付／交接 | ✅ 现有交付及经理交接已验证 [5] | 🚧 待真实平台交接验证 [5] | 🚧 待真实平台交接验证 [5] |
| 统一工作台 | ✅ 依赖可选 PM Server [6] | 🚧 可展示项目，宿主工作流待验 [6] | 🚧 可展示项目，宿主工作流待验 [6] |
| 运行观察 | ✅ 依赖已配置的 PM Server 集成 [6] | 🚧 有 Server 事件入口，未提供原生 Hook 自动安装 [6] | 🚧 有 Cordis 观察器，待真实宿主验证 [6] |
| 异常提醒／经理跟进 | ✅ 现有工作流依赖已配置的 PM Server [6] | 🚧 待原生投递、唤醒及跟进验证 [6] | 🚧 观察器不含发送后端，待原生投递及跟进验证 [6] |
| 证据／验收 | ✅ 经理主导的证据审阅及验收已验证 [7] | 🚧 有验收规则，待平台工作流验证 [7] | 🚧 有验收规则，待平台工作流验证 [7] |

PM Server 能力须服务运行、接入运行观察并显式配置通知后端。配置、事件接收、通道接受和经理处理仍是不同证据；已验证的 Codex 工作流包含经理判断，不承诺完全无人值守、自动重试或自动验收。

## 实验增量／待完善

当前源码标记 `0.1.0-rc.8` 包含 **Unreleased** native CLI 增量，下载的旧分发物可能不同；使用前核对所选提交、[变更记录](../CHANGELOG.zh-CN.md)和实际能力输出。这些增量与上方已验证工作流分开：

- **本机工具已实现：**通用本机 CSV 事务、一致快照、受限恢复及显式 worker 发布／拉取 [3][5]。这是一套实现，不是三平台宿主集成；写入支持 macOS 本地 APFS、Node.js 22+、Python 3.10+，采用 OS owner 自证而非已认证 AI 身份。不支持的平台、linked worktree 和 Git index 布局会拒绝。
- **只读工作台：**兼容的 PM Server 可读取已发布的 `project-files/1` 快照。登记前用 `pm-server project capabilities` 检查。
- **原生能力未提供：**`dispatch continue`、`dispatch message`、强宿主经理换代和跨项目 handoff/inbox [4][7]。
- **仍未验证：**完整已认证原生宿主交付、普通应用内可见／恢复和完全无人值守运行 [4][7]；通用本机测试及合成对端不能证明这些结果。

## 适用范围与引用

1. **安装：**见[安装指南](getting-started.zh-CN.md#安装)和 [Codex](../references/adapters/codex.md)、[Claude Code](../references/adapters/claude-code.md)、[DSH](../references/adapters/dsh.md) 适配。Codex 的现有管理工作流已经实际验证可用；目录存在仍不能替代未经验证宿主或新安装的加载检查，Claude Code 和 DSH 尚需补足该验证。
2. **规划：**[管理规则](../SKILL.md)与[任务系统](../references/task-system.md)提供目标、归属、依赖、任务日志及证据审阅规则。旧 18 列 CSV/HTML 项目沿用既有工具；新 `project-files/1` 项目使用本地 CLI，不能混用写入器，也不能从脚本可用推断模型管理成功。
3. **本地 CLI：**[CLI 契约](cli-contract.zh-CN.md)覆盖初始化、规划修改、保护、一致快照与受限恢复。在 Skill 目录运行 `node scripts/pm-cli.mjs capability inspect`：`local-command`／`local-query` 是本机实现，`host-command` 要求另建可信宿主绑定，`unavailable` 会拒绝执行。schema 或命令名称存在不等于可执行。
4. **执行：**经理主导派发仍须按当次宿主核实用户可见的独立会话、真实身份、列表/读取、续行和回调能力，见 [Codex 适配](../references/adapters/codex.md#工具映射与能力验证)。团队子代理或仅新上下文不能替代正式实现、独立验收及 PMO 会话；历史调用结果不证明当前可见性或空闲经理唤醒。实验性的[owner 宿主入口](cli-contract.zh-CN.md#显式-owner-入口)要求显式私有配置及认证，不证明普通应用内可见／恢复。原生 `dispatch continue`、`dispatch message` 和经理换代仍不可用；其他平台不能套用 Codex 工具假设。
5. **交接：**现有工作流通过执行报告、经理拉取和证据审阅完成交接；另行启用的[私有本机执行交接](cli-contract.zh-CN.md#私有本机执行交接)已实现登记、持久发布、经理拉取、消费及有证据的处置。[虚构项目示例](../examples/local-worker-walkthrough.mjs)验证本地文件流程，不启动 AI、通知服务或连续扫描器。执行者须显式发布；包装器不能拦截未受管宿主的终止。旧格式兼容不写中央账本；消费或检查点不会消除未完业务责任。
6. **观察及提醒：**属于可选 [PM Server 集成](getting-started.zh-CN.md#搭配-pm-server)，与原生 CLI 分开。DSH 观察器只记录 Cordis 生命周期事件，不创建工具、不派发代理、不发通知。配置、事件接收、通道接受、实际收到、唤醒和经理处理须分别取证；缺观察是未知，不是空闲或完成。本机 worker 协调器提供显式 reconcile 与有限责任管理，PM Server 不会自动消费该协议；实验性宿主监测须显式构造，不安装后台服务。
7. **验收：**现有 Codex 经理主导的审阅及验收已实际验证可用。[交付规则](../references/delivery-loop.md)与[独立测试](../references/independent-testing.md)指导经理，质量结论仍需证据及判断。[实验性宿主 profile](cli-contract.zh-CN.md#实验性进程内宿主-profile)已实现受控交付／独审／决定／关闭 API，验证使用合成对端，不能证明已认证模型旅程。跨项目 handoff/inbox、原生工作台集成仍不可用；三个平台的完整真实宿主无人值守交付均未验证。

Codex 可直接体验现有经理主导工作流；Claude Code 和 DSH 继续作为适配目标，待实际加载、协作与跟进路径验证后再标可用。仅安装 Skill 不会启用 PM Server 集成。
