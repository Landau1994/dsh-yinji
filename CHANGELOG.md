# Changelog

## 0.2.1 — 2026-12-29

- **DSH 0.4 适配**：注入改为 `remote:workspaceFiles`；`workspaceFiles.list/changes` 改用
  `{ path }` 位置参数；文件预览改用绝对路径打开。`package.json` 声明
  `engines.dsh: ^0.4.0-rc.1`。
- **文件树自动刷新更可靠**：watch `ready` / 重新挂载 / 窗口回到前台时补读已展开目录；
  watch 事件去抖；Host 正常结束 watch 时按 1s→2s→4s→8s→16s→30s 退避重开，`ready` 后重置。
- **读取失败退避重试**：保留上次成功列表，按 1s→2s→4s→8s→10s 重试；目录折叠或标签页关闭时
  取消重试。`not-found` / `outside-workspace` / `not-directory` / `host-not-authorized` /
  `watch-unsupported` 等终态失败不再无限重试。
- **测试**：冒烟测试增至 18 例，新增终态失败分类与退避封顶覆盖。

## 0.2.0 — 2026-10-26

- 新增：**左侧栏工作区选择性隐藏**。真实工作区行 hover 出现隐藏按钮；隐藏时整块
  `groupSection`（工作区行 + 嵌套工作区 + 本组会话）一起收起；标题栏眼睛计数按钮打开
  管理弹层，支持逐项恢复与全部恢复。
- 新增：左侧名单按 workspace id 存 `localStorage['dsh-yinji.workspaces.v1']`，刷新、
  重开 DSH 仍然有效，多窗口通过 `storage` 事件同步；三种视图（按工作区 / 按工作区树 /
  单列表）与搜索开合后状态保持。
- 新增：`test/smoke.mjs` 增加左侧工作区名单相关纯函数测试（共 16 例）。

## 0.1.0 — 2026-10

- 首个版本：接管右侧栏「文件」标签页，对工作目录的文件树做**选择性隐藏**。
- 单个隐藏（目录隐藏整棵子树）、多选隐藏、父目录隐藏计数徽标、已隐藏项目管理面板与
  全部恢复；按工作区根目录持久化；展开状态与滚动位置保持，目录沿用 `workspaceFiles.changes`
  自动刷新。
- 纯浏览器插件：宿主半为空，卸载后内置文件树自动恢复。
