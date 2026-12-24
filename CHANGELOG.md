# Changelog

## 0.1.9

- 兼容 DSH **0.4.0-alpha.1**：`engines.dsh` 由 `^0.2.2-rc.5 || ^0.2.3-alpha.2 || ^0.3.0-rc.1` 扩展为 `^0.2.2-rc.5 || ^0.2.3-alpha.2 || ^0.3.0-rc.1 || ^0.4.0-alpha.1`。此前 DSH 0.4.0-alpha.1 会以 `incompatible-version` 跳过整个 bundle，插件显示为不可用、侧栏也没有入口。
- 适配 0.4.0-alpha.1 的工作区模型：`Workspace` 不再带 `path`，目录改由工作区的默认环境持有。`workspaceOptions` 改为经 `workspaceRegistry.environments.mainDirectory(item.defaultEnvironmentId)` 读取主目录；0.3.x 及更早版本的 `Workspace.path` 仍保留为回退，单个工作区环境读取失败只让该条 `path` 为空，不影响其余工作区。
- 逐一核对了其余所用宿主表面在 0.4.0-alpha.1 上未变：`ctx.tools.register(tool)`、`agent.ctx.tools.register(tool)`、`ctx.on('agent/disposed', ...)`、`webServer.register({ kind: 'exact', path, handler, auth: 'required' })`、`ctx.locale.register(ns, dicts)` / `ctx.locale.bind(ns)`、`ctx.slots.inject` / `ctx.slots.register`，以及 `sidebar.panellist` / `main` / `sidebar.panellist.trailing` / `settings.general.item` 四个 Slot。`ctx.on()` 的布尔 `prepend` 简写移除不影响本插件（事件监听不传第三个参数）。
- 离线自检补齐工作区读取与回退用例（44/44 通过）。实机验证（0.4.0-alpha.1，独立 `DSH_HOME` + `web` profile，链接本目录）：插件正常加载，侧栏「便签墙」入口出现；面板、工作区筛选（`default-workspace`）正常；新建/保存便签并关联工作区后，刷新页面仍能读回；设置弹层里的 LLM 工具开关开启/关闭写入成功；全程控制台无错误。`/dsh-todo/api/state` 返回的 `workspaces[0].path` 来自新的默认环境主目录。
- 无其他功能变更。

## 0.1.8

- 兼容 DSH **0.3.0-rc.1**：`engines.dsh` 由 `^0.2.2-rc.5 || ^0.2.3-alpha.2` 扩展为 `^0.2.2-rc.5 || ^0.2.3-alpha.2 || ^0.3.0-rc.1`。此前 DSH 0.3.0 会以 `incompatible-version` 跳过整个 bundle，插件在插件列表里显示为不可用、侧栏也没有入口；插件代码本身无需改动。
- 逐一核对了插件用到的宿主表面在 0.3.0-rc.1 上未变：`sidebar.panellist` / `main` / `sidebar.panellist.trailing` / `settings.general.item` 四个 Slot 仍在且注册字段一致；`ctx.locale.register(ns, dicts)` 与 `ctx.locale.bind(ns)`、`ctx.slots.inject` / `ctx.slots.register`、`webServer.register(route)` 与 `auth: 'required'`、`ctx.tools.register(tool)`、`agent.ctx.tools`、`workspaceRegistry`、`agent/disposed` 均保持兼容签名。
- 实机验证（0.3.0-rc.1）：独立 profile 下侧栏「便签墙」入口出现，面板、工作区筛选、新建/保存便签、设置弹层、LLM 工具开关全部正常；用户 profile 的插件行回到 `active`，四个贡献全部注册生效。
- 无功能变更。

## 0.1.7

- 兼容 DSH **0.2.3-alpha.4**：在运行 0.2.3-alpha.4 的实例上实机复测通过。插件正常加载，四个贡献（侧栏入口 `sidebar.panellist`、主面板 `main`、行尾角标 `sidebar.panellist.trailing`、设置行 `settings.general.item`）全部注册生效；`ctx.tools.register` 仍是 `register(tool)` 原签名，`todo_load_tools` 出现在工具表；`webServer` 的 `auth: 'required'` 路由正常签发。
- 交互回归全部通过：单击预览与切换、双击直接进编辑、Esc 只关面板不退出编辑、未保存改动确认、日期时间选择器（翻月 / 今天 / 明天 / 时刻 chip / 清除 / 完成）、新建自动找空位且取消即删、拖拽持久化、整理只排当前视图（含「已归档」视图）、状态筛选、设置弹层。React 19 运行时下控制台无错误与告警。
- 文档：兼容性表格加入 0.2.3-alpha.4，并按实际 `engines.dsh` 范围把「其他 0.2.x」的说明从「安装会被拒绝」改为「可以安装但未实测」。
- 无功能变更。

## 0.1.6

- 编辑态的「开始 / 结束」时间从原生 `datetime-local` 分段输入换成自绘的日期时间选择器：点字段弹出当月日历，点日期即选定，再用「时」「分」两个下拉调时间，不用再记住「年/月/日 --:--」的输入格式。
- 日历支持「‹ ›」翻月，今天用描边标出、已选日期填实；点面板外面或按 Esc 收起，Esc 只关面板、不会顺带取消编辑。
- 面板里加了「今天 / 明天」快捷日期和 09:00 / 14:00 / 18:00 三个常用时刻 chip：点一下就填好日期或时分，命中当前值时会高亮，省得翻日历、拨下拉。
- 时间选择即时生效，面板保持打开，可以接着改日期或时分；面板底部有「清除」和「完成」，「开始」字段有值时标签旁也多一个「清除」。
- 分钟按 5 分钟一档；已有值不在档位上（例如 07 分）时原样保留，打开面板不会悄悄改掉。
- 便签贴着屏幕底部时面板改为朝上弹，避免被墙面的滚动区域裁掉；面板文案同样有中英文两套。
- 修复：只看某个状态（例如「已归档」）时点「整理」，被筛掉、墙上不显示的便签仍会占掉前面的格子，导致便签整体后移、左边空出一格。现在「整理」只排当前视图里的便签（从墙的左上角开始），看不见的便签一个都不提交、位置完全不变；反过来在「全部」视图整理也不会再顶走归档，切回去归档照样从第一格排起。

## 0.1.5

- 状态「已撤销」（`cancelled`）替换为「已归档」（`archived`）：入口、标签、筛选、计数、工具参数与无障碍文案全部改为归档，不再保留两套状态。
- 已归档便签默认不占墙面：只有点顶部「已归档」chip 才显示，切回「全部」或其它状态即恢复隐藏；与搜索、工作区筛选的叠加方式与原有状态筛选一致。
- 归档不是删除：数据保留，编辑态把状态改回「规划中 / 进行中 / 已完成」即可取消归档；保存归档时提示可在「已归档」里查看。
- 旧任务文件里的 `cancelled` 在载入时一次性迁移为 `archived`，存储版本升到 2；LLM 的 `todo_list` 默认与 `all` 都不含归档，只有显式 `status: "archived"` 才返回。

## 0.1.4

- 便签的「编辑」入口改为单击预览、双击编辑：单击弹出只读预览卡（标题、正文、状态、时间、工作区、附件），不进入编辑态；双击便签（或双击预览卡、点预览卡「编辑」）才展开编辑，原有编辑功能不变。
- 单击/双击用 250ms 判定窗口统一处理：窗口内第二次点击直接进编辑，不会先闪一次预览；挂起期间点别处或开始拖动会取消这次单击。
- 预览不是模态：点画布空白、顶栏或按 Esc 关闭；点另一张便签直接切换预览。
- 去掉便签上 pointerup 与 click 双重绑定，激活只走 pointerup（键盘用 Enter/Space 打开预览），拖动结束不会再误触发预览或编辑。
- 预览卡与编辑卡加入入场过渡：从便签位置轻轻摊开（缩放 + 轻微上浮 + 纸片倾斜），预览内容再晚一拍浮出；预览切编辑时同位置淡入，不再瞬切；系统开启「减少动态效果」时不播放动画。
- 便签顶部在状态标签右侧显示工作区小标签（虚线框 + 文件夹图标，名字过长省略、悬停看全名）；未关联工作区时不显示，工作区被移除时显示「工作区已移除」。
- 顶栏新增工作区筛选：全部工作区 / 不关联工作区 / 各工作区；便签引用了已移除的工作区时，下拉里保留「工作区已移除 · id」选项。按某个工作区筛选时，新建便签自动挂到该工作区，不会一创建就从视图里消失。

## 0.1.3

- 时间输入放宽：编辑态默认只显示开始时间；结束时间点「+ 添加结束时间」才展开，点「清除」收起，只填开始也能保存。
- 无数据模型变更（`planEndAt` 仍可为空）。

## 0.1.2

- 兼容 DSH **0.2.2-rc.5**：`engines.dsh` 扩展为 `^0.2.2-rc.5 || ^0.2.3-alpha.2`，并在独立 profile 上实机验证面板、路由、设置行与整合交互。
- 无功能变更；0.2.2-rc.5 的 `webServer` 不识别 `auth: 'required'`，该版本下面板 API 没有登录门禁，仅限本机回环使用。

## 0.1.1

- 首个通过 GitHub Actions **OIDC（Trusted Publishing）** 发布、带 npm provenance 的版本。
- README 增加 npm 版本徽章，安装说明改为「从 npm 安装」。
- 无功能变更。

## 0.1.0

首个版本。

- 便签墙面板：便签自由摆放并记住位置，拖动时边缘自动滚动，整理按「状态 → 最近修改」码齐。
- 便签固定 240 × 200：标题、正文（超出在便签内部滚动）、状态小标签、起止时间；六种暖色纸可选，已完成 / 已撤销整张淡化。
- 点击便签原地展开编辑：标题、正文、纸色、状态、开始/结束时间；「更多字段」里维护关联工作区与文档附件。
- 顶栏搜索（标题/正文/时间）、状态筛选与数量、整理、新便签、设置入口；底部状态与 LLM 开关状态。
- LLM 工具按需加载：`todo_load_tools` 调用后才把 `todo_list` / `todo_update` / `todo_split` 注册进当前 agent；默认关闭，关闭时连入口一起撤销。
- 任务数据保存在 `%DSH_HOME%\dsh-todo\tasks.json`，设置保存在同目录 `config.json`；旧数据自动补摆放位置与默认纸色。
- 侧栏「便签墙」入口与设置 → 通用开关沿用宿主槽位。
