---
name: game-ops
description: >
  启动和操作网易 Minecraft 基岩版测试游戏：用大果喵工具箱后台启动存档，默认沿用该存档上次的启动方式，支持多开客户端联机测试，
  默认通过 MCP 定向操作游戏，不抢占桌面鼠标、键盘或焦点。支持执行代码、看日志、热重载、
  查 UI 树、截图、模拟点击、控制玩家移动/放方块/打怪和性能分析。
  当用户提到启动游戏、进存档、多开、联机测试、连接游戏、执行游戏内代码、热重载、
  看游戏日志、调试 UI、截图、操作玩家、实机测试/回归、查存档数据或模组、导入建筑/地形时使用。
---

# 操作游戏

启动、管理、调试一律走大果喵工具箱（`daguoneko_toolbox`），按 `sessionId` + `generation` 定位客户端。不使用 `mcdk_game` 和 `mc-studio`。

## 默认后台启动和操作

- **单开和多开都不得抢占用户的鼠标、键盘或窗口焦点。** AI 调用第 2 节的三个启动工具时，每次都显式传 `background: true`，只覆盖本次启动，不修改用户的全局设置或启动配置。
- 用 `client_input` 后台投递输入，用 `execute_client_code` 调用游戏内接口。两者都按 `sessionId` + `generation` 指定目标。`modpc` 仅在能独立核实目标时使用。
- 默认禁止 `sendinput` 和其他桌面自动化输入，不移动系统光标、不发送系统按键或点击、不切换前台窗口、不还原最小化窗口。
- 如果无法在后台完成，或无法确认操作是否会影响桌面，暂停该步，说明原因和影响，继续其他后台检查。只有用户明确允许本次操作占用桌面键鼠或焦点时才可例外。要求“控制游戏”“模拟点击”或“实机测试”本身不包含这项许可。

## 1. 开局三步（每次都先做）

1. 先看当前聊天实际提供的 MCP 工具和参数 schema。用 `toolbox_status` 确认 `online`、版本和 `instanceId`。离线时先看返回原因，`open_toolbox` 会显示或还原工具箱窗口，只有获准切换前台时才调用。
2. `list_clients` 看 `running: true` 的条目。涉及存档时用 `list_worlds` 的 `id` 对照房主的 `worldId`，结合 `role`、`worldName`、`playerName` 核实目标。重名或多开无法区分时问用户，**禁止默认选第一个或主游戏**。
3. 优先复用明确匹配的客户端，记录 `sessionId`、`generation`、`state`、`background` 和 `mcdkVersion`。没有匹配项且任务允许启动时，按第 2 节启动。复用和新开都要核实就绪状态。

旧 MCP 连接可能仍显示旧工具列表。缺少 `background`、`client_input` 或 `mcdk_scripts` 时，说明缺失项，按需重新连接并核对 schema。只使用已确认可用的能力，例如在已核实的会话上读日志、执行游戏内代码。不要传不支持的参数、去掉后台选项试开游戏，或改用未核实的客户端和桌面输入。

`instanceId` 变化后重新核对工具箱与运行列表。重载、重进世界或 `generation` 变化后重新 `list_clients` 核实目标和代次再操作。

## 2. 启动

| 需求 | 做法 |
|---|---|
| 进某个存档测试 | `launch_world(instanceId, requestId, worldId, mode: "last", background: true)`，用户只说名字时按 `list_worlds` 的 `name` 匹配 |
| 本地多人测试 | 复用或启动房主，等房主就绪后用 `launch_joined_client(instanceId, requestId, playerName, hostSessionId, background: true)`。每个来宾使用不同的玩家名和新的 `requestId` |
| 只停在主菜单 | `launch_client(instanceId, requestId, playerName, mode, background: true)`，`mode` 选 `blank`、`debug` 或 `profile`。仅 `profile` 模式另传 `list_projects` 或 `list_launch_profiles` 查到的 `profileId` |
| 要一份干净副本再测（会改坏存档的测试） | `clone_world(instanceId, requestId, worldId, name, confirmed: true)`，只能复制已停止的存档，模组源码不复制 |
| 导入外部存档 | 先 `inspect_world_source(source)` 只读检查，再 `import_world(..., mode: copy, confirmed: true)`；`linked` 会直接用原目录，用户明确要才用 |
| 改了贴图、JSON 资源后启动前自查 | `validate_world_assets(worldId)`：扫描坏 PNG、空资源路径和引用，不启动、不改文件 |

### 存档启动方式

先核对 `toolbox_status.capabilities.worldLaunchModes` 为 `["profile", "quick", "last"]`，并确认 `launch_world` 和 `preview_world_launch` 的 schema 支持 `mode`。旧服务或旧连接缺少支持时，提示切换到新版工具箱并重新连接 MCP。不要省略参数试开或把按配置启动当作沿用上次方式。

两项工具的 `mode` 都可选，默认值为 `"last"`。**用户未指定方式时，AI 显式传 `mode: "last"`**，包括启动多人测试房主和关闭游戏后重新启动。需要只读预览时用 `preview_world_launch(worldId, mode: "last")`，用户指定方式时预览与启动传相同的模式。

- `mode: "last"` 按 `list_worlds` 中该存档的 `lastLaunchMode`（`profile` 或 `quick`）选择来源。仅当它为 `null` 时，工具箱按 `hasQuickTest` 判断，有已保存的快速测试勾选就用 `quick`，否则用 `profile`。
- `mode: "profile"` 使用该存档当前绑定的启动配置，与桌面工具箱的普通“启动”按钮一致。
- `mode: "quick"` 按原顺序复用该存档上次保存的快速测试勾选。桌面“快速测试”保存勾选，不改配置绑定。`hasQuickTest: true` 时 `quickTestModIds` 是数组，`[]` 表示已保存空清单。`hasQuickTest: false` 时为 `null`，指定 `quick` 会报错。

所选来源缺失或失效时，说明具体原因，禁止自行切换模式、删减勾选或改写绑定和配置。已运行的存档先核对实际方式，方式不符时说明差异，不重复启动。

### 取得启动结果，再核实就绪

- `launch_world` 或 `launch_client` 返回 `pending: true` 时，**用原工具、原 instanceId、原 requestId 和完全相同的其余参数继续查询**，包括原 `mode` 和 `background`，直到返回 `client` 或明确错误。可看 `toolbox_status` 的 `pendingStarts` 和 `hostVerification` 了解进度。
- 启动存档后，对照 `launch_world` 返回的 `client` 和 `list_clients` 核对实际 `launchMode`（`profile` 或 `quick`）与 `quickTest`。复用已有房主时直接查 `list_clients`。若 `launchHistoryError` 非空，说明启动器已创建，但本次方式未能保存。继续核实当前会话并告知用户，不重复启动。
- 拿到 `client` 后用 `list_clients` 核对目标和实际后台状态。后台启动需要内置 MCDK，若不支持就说明原因，不能自行改为前台启动。只停在主菜单时不等世界就绪。`blank` 不带调试模组。
- 需要进世界时用 `wait_client_ready(sessionId, generation, timeoutMs: 60000)`。连接中的 `generation` 若为 `null`，等待时省略此参数，操作前再查有效代次。**`game_ready` 只表示调试状态**，要看 `ready: true` 并核实世界、玩家和当前 UI。超时先用 `client_readiness` 看 `blockers`，仍在加载时可继续等待，最多 2~3 轮。
- 来宾还要轮询 `list_clients`，只有 `autoJoin.phase: joined` 才算入房成功。`needs_attention` 需用户手动处理，**不要换 requestId 重开**。
- `waiting_assertion`（引擎断言弹窗）时用 `list_client_assertions` 读弹窗内容报给用户。用户同意后才用最新的 `assertionId` 调 `resolve_client_assertion(action: ignore, confirmed: true)`，一次一个。忽略后继续看日志和就绪状态。

等待时间（实测）：房主和来宾各约 30 秒；同时开的游戏越多越慢。

来宾 `phase: failed` 且 `state: ended`（客户端已自动关闭）时：
1. 先 `client_logs` 看失败原因。常见的是「原生游戏菜单未就绪」，多开、机器负载高时菜单 20 秒内没加载出来。
2. 偶发原因用**新的 requestId**（上一次已结束，不算同一次启动）、相同 playerName 和 hostSessionId 重开一次。
3. 再失败就停下，把日志原因告诉用户，不要反复重开。

规则：
- 启动超时先查状态。同一次启动重试必须保留原 `instanceId`、`requestId` 和全部参数。
- 同一个存档禁止重复启动。
- 本地同机测试不用联机房间、邀请码、隧道；只有用户明确要远程联机才碰那些。
- 改代码前核对 `sourceRoots` 和 `sharedSources`。后者非空表示其他运行中的会话共用源码目录，提醒用户改动会同时影响它们。

## 3. 定向调试和输入

输入、执行代码、重载和 MCDK 工具调用都带目标的 `sessionId` + `generation`。日志只带 `sessionId` 定位。

| 要做的事 | 工具 |
|---|---|
| 后台输入 | `client_input(op, args)`，按下方示例操作 |
| 执行 Python 2.7 代码 | `execute_client_code(side, code)`，最后一个表达式或 `_result` 作为返回值。`side: client` 只作用于目标客户端，`side: server` 作用于它连接的服务器 |
| 看日志 | `client_logs(sessionId, limit)`，用 `afterId` 增量读 |
| 重载 | `reload_client(action)`，`world` 和 `addons` 需 `confirmed: true`。按下方「重载策略」选 |
| UI 树、截图、性能、只看报错 | 先 `list_client_mcdk_tools` 核对该会话的工具、来源（`source` 为 `builtin` 或 `plugin`）和参数，再按实际 schema 用 `call_client_mcdk_tool(name, arguments)` |

### 后台输入

工具箱 0.3.0 的“后台启动游戏”和“启用 MCDK 会话工具”默认开启，用户可分别关闭。以运行中的会话为准。`client_input` 和 `mcdk_scripts` 需要内置 MCDK 1.6.5 且会话已开启 MCP，先查 `list_clients` 的 `mcdkVersion` 和 `capabilities.mcdkConfigured`。

- `client_input` 固定后台投递（`delivery: "post"`），先用 `op: "/help"` 或 `op: "/state"`。以下参数放在 `args` 内。
- 按键用 `/key` 配合 `{"keys":"w","hold_ms":100}`，点击用 `/click` 配合 `{"at":[0.5,0.5]}`，坐标范围 0~1。
- 转向用 `/turn` 配合 `{"yaw":45,"pitch":0,"absolute":false}`，角度用整数，正值向右、向下。后台不支持 `/look`。
- 连续动作用 `/run` 配合 `{"steps":[{"do":"key","keys":"esc"},{"do":"wait","ms":200}]}`。跨请求按住后用 `/release-all` 释放。投递后用游戏内回读、UI 树、日志或截图确认效果，超时禁止自动重放。

### 重载策略

- 按用户偏好，改完代码**默认用 `reload_client(action: addons, confirmed: true)` 重载游戏**，重新加载脚本、资源并执行初始化。
- **只有小改动才热更新**。只改了函数内部几行逻辑，且没碰注册、事件监听、`__init__`、模块级变量、存档读写时才考虑。先查自动热更新日志和运行值，已生效的改动不要再手动热更，避免重复执行。
- 地图自带行为包用工具箱的 `scripts`。需要逐模块回执时，用 `reload_client(action: mcdk_scripts)` 精确重载 MCDK 已跟踪、已导入且有改动的 Python 模块，核对返回的模块名和失败堆栈。不要连续调用两种热更新。拿不准就按默认重载。
- **只改 UI JSON** 时可以用 `jsonui_debugger` 的 `/reload-ui`。涉及 Python 绑定一起改时按默认重载。
- `reload_client` 在当前会话内重载，不重新选择启动方式。新增或删除模组、改 manifest 或调整模组列表导致启动来源变化时，工具箱会拒绝重载。说明原因并核实配置或快速测试勾选已保存。需要且获准重启时，按第 6 节确认原客户端已关闭，再按第 2 节用新的 `requestId` 启动同一存档，默认传 `mode: "last"`。
- 多开时按 `sharedSources` 核实共用源码和需要刷新的客户端，逐个重载。
- 重载后重新 `list_clients` 核对 `generation`。`world` 和 `addons` 请求被接收后仍要确认已重新进入世界，再用日志和游戏内回读验证改动。

### 常用 MCDK 工具

- `jsonui_debugger`：`{"cmd": "/screens"}` 列屏幕（只有 HUD 时返回空列表，属正常），`/tree <screen> <path> --depth=3` 看树，`/node ... --fields=text` 看属性，`/reload-ui` 只重载 UI JSON（约 2 秒，改 JSON 优先用它，不重启）。
- `get_latest_error_logs`：只看报错。
- 截图**只在必须看画面时用**，优先日志和 UI 树。首选工具箱的 `capture_client_window(sessionId, generation)`：窗口被挡住也能截、不抢焦点、原始分辨率 PNG；MCDK 的 `capture_game_window` 是 480p 备用。要固定位置/角度/时间/天气拍图用 `capture_scene`（会暂停昼夜和天气，需 `confirmed: true`）。
- 内置 1.6.5 通过 `call_client_mcdk_tool` 调用 `mc_input` 也默认后台投递，优先用 `client_input`。只有**非后台会话且用户明确授权本次桌面输入**，才可在 `mc_input` 的 `arguments.args` 显式指定 `delivery: "sendinput"`。核实前台目标，按键在同一次请求内释放。旧版 `mc_input` 可能抢焦点，不能当后台输入的替代。
- `mc_profiler`：Python/原生性能分析，先 `/help`。按函数的 CPU 热点也可用 `mcdk-mcp-tracy`（`tracy_status` → `tracy_native_capture` → `tracy_get_function_costs`）。

示例：
```python
# 客户端：本地玩家脚下坐标
import mod.client.extraClientApi as c
_result = c.GetEngineCompFactory().CreatePos(c.GetLocalPlayerId()).GetFootPos()
```

## 4. 核实目标后使用 modpc

需要用 `modpc` 走路、飞行、放/挖方块、攻击、点 UI 按钮、批量执行指令或搭测试场景时，先只读核实目标。

- 每个会话第一次用前必须先调 `get_doc`，否则 `execute_script` 会被拒绝。
- **`modpc` 固定连本机 14520 端口，只能控制一个游戏。** 多开时曾连到最先启动的房主。先用工具箱 `execute_client_code` 读目标坐标，和 `modpc` 的 `get_position()` 对照。坐标重合、目标不符或无法唯一确认时，只用工具箱定向操作，禁止自动回退到桌面输入。
- 操作 UI 时先查 UI 树确定屏幕和控件路径，用 `yield click_ui(screen_name, path)` 模拟点击，用 `set_ui_edit_text(screen_name, path, text)` 填写输入框。直接调用业务回调不能证明点击路径有效。
- `execute_script` 跑 Python 2.7：不含 `yield` 是同步查询，用 `print` 输出；含 `yield` 是协程，最后一行调用生成器函数。
- 指令用 `yield run_commands([...])` 一次批量发，基岩版语法，不能带 Java 版 NBT。

## 5. 存档数据、维度和地形

| 要做的事 | 工具 | 注意 |
|---|---|---|
| 看存档里装了哪些模组、启用状态、UUID/版本/依赖问题 | `inspect_world_packs(worldId)` | 只读静态诊断，只看存档内置的包；启动配置挂载的开发模组不在这里（看 `read_project`），没有内置包时返回 `missing-list` 属正常。不代表游戏实际加载成功；改动让用户在工具箱存档模组窗口确认 |
| 离线查存档里保存的对象和业务数据 | `scan_world_data(worldId, requestId, scope: all/gameplay/world/entities)` → `world_data_scan_state(requestId)` 查进度或取消 → `read_world_data(requestId, view: objects/relations/fields)` 分页看 | 只读、不用开游戏，最长 120 秒；`not-found` 不代表不存在 |
| 对比两次存档数据（改动前后、重进存档前后） | `compare_world_data(left, right)`，传两次扫描的 requestId | `partial` 表示扫描不完整，不能据此断言对象被删 |
| 查维度实际高度范围 | `probe_dimension_runtime(..., confirmed: true)` | 指定维度时会传送过去再恢复位置 |
| 测某个 Y 能否放方块 | `probe_build_height(..., candidateY, confirmed: true)` | 只能在 isolated 会话用；会写入测试方块再恢复 |
| 导入 Java/基岩建筑或地形 | `terrain_prepare` → 需要从运行中的来源取区域时 `terrain_capture_source` → `terrain_preview` → `terrain_apply` → 不满意 `terrain_rollback`；随时 `terrain_status` 看进度 | **会写入目标存档**：先 `clone_world` 备份或在测试存档里做，预览给用户确认后才 apply；结果不确定时不自动重放 |

扫描和读取都要自定 `requestId`，之后查状态、读结果、对比都用它。

## 6. 收尾和安全

- 关客户端：直接 `close_client(sessionId, confirmed: true)`，不用先手动保存游戏（用户偏好）；它只关指定客户端。多开时先关来宾再关房主，关完 `list_clients` 确认 `running: false`。
- 已结束的客户端可用 `remove_client` 从列表移除（保留日志和存档）。
- **执行代码、重载、输入超时 = 结果未知，禁止自动重试**，先看日志确认状态。
- 多开时，`modpc` 动作和经用户授权的桌面输入均按客户端串行执行，每次只操作一个目标。
- 不要删存档。启动配置（`update_project`）、游戏设置（`update_game_options`）、工具箱设置（`update_settings`）只在用户明确要求时改，改前先 `read_project` / `read_game_options` / `read_settings` 拿 `revision`；它们不影响已运行的游戏，改完要重启对应客户端才生效。

## 7. 验收

用日志、`execute_client_code` 读到的数据或 UI 树确认结果，必要时再截图。涉及存档保存的改动，关游戏后用 `scan_world_data` + `compare_world_data` 对比前后数据。只报告实际验证过的行为；没测到的（联机同步、重进存档、发布包）明确列为待实测。
