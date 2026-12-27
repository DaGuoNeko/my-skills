---
name: game-ops
description: >
  用大果喵工具箱启动和调试网易 Minecraft 基岩版测试游戏。验证、调试优先复用当前项目已开的专属存档。
  适用于进存档、多开联机、执行游戏内代码、查日志与 UI、截图、后台操作、热重载、性能分析、存档数据和地形验收。
---

# 操作游戏

启动、管理和调试走 `daguoneko_toolbox`，不用 `mcdk_game` 或 `mc-studio`。遵循当前 MCP 参数和项目约束。

## 先复用，按需查询

1. **当前项目的专属存档已开，普通验证、调试和回归直接复用该会话。** 不自行新建、复制、导入存档，不重复启动，不为测试方便关掉重开。验收结束保留原有会话，除非用户要求关闭或重启。
2. 优先用本轮已核实的信息。需要定位时从 `toolbox_status` 一次取 `online`、`instanceId` 和 `clients`。只看 `running: true`，按已知 `worldId`、项目源码 `sourceRoots`、存档名、角色和玩家匹配。`isolated` 只表示目录隔离。多个候选无法区分就问，不默认选第一项。
3. 目标正在启动或重载就等它就绪。暂时断连、模式不符或工具缺失时先查原因，不能因此另建存档。没有匹配会话且允许启动时，优先打开已有专属存档。
4. **只有任务确需独立环境才另开**，例如性能基准需要干净环境、多人测试需要独立世界、破坏性试写需要副本，或用户明确指定新档。先考虑已有测试环境。多人能用当前房主就只补来宾，普通性能采样能原地做就原地做。

已知 `worldId` 就跳过 `list_worlds`，只在需要查名、消歧、排错或项目明确要求时调用。正常启动不调 `preview_world_launch`，仅在排错或用户要预览时按相同 `mode` 查询。优先用现有回执，缺信息或会话变化才补查 `list_clients`。只读日志、离线查档不启动游戏。

## 启动和就绪

- 新开客户端显式传 `background:true`，只覆盖本次。每次新启动带当前 `instanceId` 和唯一 `requestId`。`open_toolbox` 会显示或还原窗口，需获准切换前台。
- **进存档**用 `launch_world(instanceId, requestId, worldId, mode:"last", background:true)`。让工具箱解析 `last`，无需先查历史。用户指定绑定配置用 `profile`，复用快速测试勾选用 `quick`。旧档无方式记录时，已有勾选清单（含 `[]`）就用快速测试，否则用绑定配置。来源缺失时说明原因，不换模式、不删减勾选、不改绑定。
- **本机多人**复用或启动房主，等就绪后用 `launch_joined_client(instanceId, requestId, playerName, hostSessionId, background:true)`，每个来宾用不同玩家名。不启用远程房间、邀请码或隧道。来宾还需 `autoJoin.phase: joined` 才算入房。`needs_attention` 保留客户端，勿重开。明确 `failed` 且已退出时先读日志，偶发故障可用新请求重开一次。
- **只进菜单**用 `launch_client`，传玩家名和 `mode`（`blank`、`debug`、`profile`），仅 `profile` 另传 `profileId`。不等世界就绪。
- 返回 `pending:true` 时用原工具和完全相同的参数继续查结果，保留原实例、请求 ID、模式和后台选项。超时先查状态，禁止换 ID 重复启动。核对回执中的目标、`background` 和存档实际 `launchMode`。`launchHistoryError` 表示已启动但记录未保存，提醒用户，不重开。
- 进世界操作前核实 `ready:true`、世界、玩家和当前 UI。同一会话状态未变时复用就绪结果，不逐步轮询。`game_ready` 只代表调试状态。需要等待时用 `wait_client_ready(sessionId, generation, timeoutMs:60000)`，代次为 `null` 时省略该参数。超时查 `client_readiness.blockers`，仍在加载可继续等同一会话，最多 3 轮。
- 遇到 `waiting_assertion`，用 `list_client_assertions` 读取并告知用户。经同意后按最新 `assertionId` 调 `resolve_client_assertion(action:"ignore", confirmed:true)`，一次一个，再查状态。
- 仅在需要对应能力时检查 schema。新模式见 `toolbox_status.capabilities.worldLaunchModes`。旧服务或旧连接缺少所需能力时提示更新并重连，不能省掉 `mode` 或 `background` 试开，也不影响复用已有会话做支持的操作。

## 定向调试

输入、执行代码和重载带 `sessionId` 与有效 `generation`。实例、代次、世界变化或重载后重查目标。修改前核对 `sourceRoots` 和 `sharedSources`，共用源码时提醒会影响其他会话。**代码、输入、重载或写入超时，先查状态和日志，禁止自动重放。**

- `execute_client_code(side, code)` 执行 Python 2.7，用 `_result` 返回结果。`client` 作用于目标客户端，`server` 作用于所连服务器。
- `client_logs(sessionId, limit)` 按需取少量日志，用 `afterId` 增量读取。优先游戏内回读、日志和 UI 树。需要画面时首选 `capture_client_window`，遮挡也能截。`capture_scene` 固定场景会暂停昼夜和天气，需 `confirmed:true`。
- 需要原生或插件工具时，按会话查 `list_client_mcdk_tools`，按实际参数用 `call_client_mcdk_tool`。`jsonui_debugger` 用 `/screens`、`/tree`、`/node` 查界面。`mc_profiler` 用于采样，函数热点用 `mcdk-mcp-tracy`，核对目标进程和端口。
- `client_input` 与 `mcdk_scripts` 需要内置 MCDK 1.6.5 和已开启的会话 MCP，按实际会话的 `mcdkVersion` 与 `capabilities.mcdkConfigured` 判断。

### 后台操作

单开和多开都不抢键鼠和焦点，不移动系统光标、不还原最小化窗口。用 `client_input(op,args)` 后台投递，先按需查 `/help` 或 `/state`。`/key` 用 `{"keys":"w","hold_ms":100}`，`/click` 用归一化坐标 `{"at":[0.5,0.5]}`，`/turn` 用整数角度 `{"yaw":45,"pitch":0,"absolute":false}`。连续动作用 `/run`，留键后用 `/release-all`。后台不用 `/look`。投递后核对游戏实际反应。

只有用户明确授权本次桌面操作且目标为非后台会话，才可串行使用 `mc_input` 的 `sendinput`。核实前台目标，同次请求内释放按键。无法后台完成时说明影响并暂停该步，不自动切到桌面输入。

`modpc` 固定连接本机 14520 端口。首次先调 `get_doc`，用 `get_position()` 对照目标会话读回的玩家坐标。多开坐标重合或无法唯一确认时只用工具箱定向操作。验证 UI 先查控件路径，再用 `yield click_ui(...)`、`set_ui_edit_text(...)` 等模拟操作，直接调回调不能证明按钮可用。`execute_script` 含 `yield` 时最后调用生成器，指令用 `yield run_commands([...])`。

### 重载

- 改完代码默认在原会话用 `reload_client(action:"addons", confirmed:true)` 重载脚本、资源和初始化流程。`world` 也需确认。请求被接收后仍须确认已重进世界。
- 仅函数内部小改动才考虑热更新。先查自动热更新是否已生效。地图自带包用 `scripts`，MCDK 跟踪的已导入模块可用 `mcdk_scripts` 看逐模块回执和失败堆栈。不要叠加执行。涉及注册、事件、初始化、模块全局状态或存档读写时用默认重载。
- 只改 UI JSON 可用 `jsonui_debugger` 的 `/reload-ui`。启动来源或模组清单变化时核实保存状态。确需且获准重启时，先确认原客户端已退出，再以新请求启动同一 `worldId`，默认沿用 `last`。

## 存档与收尾

- `inspect_world_packs` 查内置包，`read_project` 查绑定配置。`validate_world_assets` 按需检查绑定配置资源，不代表快速测试实际加载结果。
- 离线扫描用 `scan_world_data`、`world_data_scan_state`、`read_world_data`，沿用同一 `requestId`。`compare_world_data` 比对两次扫描。`partial` 或未找到不能证明删除。
- `clone_world` 只复制已停止的存档，不复制外部源码。外部目录先 `inspect_world_source`，默认 `import_world(mode:"copy")`，仅用户明确要求才用 `linked`。不要删除存档。
- `probe_dimension_runtime` 切维度会传送再恢复。`probe_build_height` 只用于 `clone_world(testCopy:true)` 创建的隔离测试副本，核对写后恢复。两种探测都需 `confirmed:true`。
- 地形用 `terrain_prepare`，按需 `terrain_capture_source`，预览经用户确认后 `terrain_apply`。先备份或用测试档，状态查 `terrain_status`，需要时 `terrain_rollback`。
- 只在用户明确要求时修改启动配置、游戏或工具箱设置，先读对应配置和 `revision`。变更不影响已运行的游戏。
- 收尾只清理本次新开且可关闭的客户端，先来宾后房主。获准关闭时直接用 `close_client(sessionId, confirmed:true)`，无需用户先手动保存。用 `list_clients` 确认 `running:false`，`remove_client` 仅移除已结束条目。
- 只报告实际验证的结果。验证持久化需要退出或重启时，先确认允许关闭当前游戏，再对比保存前后的数据。
