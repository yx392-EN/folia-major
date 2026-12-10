# 修改说明（相对上游 v0.7.21）

本仓库是 [chthollyphile/folia-major](https://github.com/chthollyphile/folia-major) 的非官方修改版。
基线版本：**v0.7.21**（commit `33b25ff`，上游 `package.json` 中的版本号也是 0.7.21）。
修改日期：**2026-10-30**。

**所有改动只发生在 `electron/main.cjs` 一个文件内**，共 +451 / −44 行，渲染层（React）源码零改动。
这是刻意的设计：功能通过主进程注入 CSS、轮询鼠标位置、监听数据属性来实现，不侵入前端构建产物。

---

## 1. 顶部停靠 + 自动隐藏

把原本在窗口底部的播放控制条和右侧悬浮球工具组移到屏幕顶部，鼠标移入屏幕顶部热区才显示，移开自动隐藏。

- 通过 `webContents.insertCSS()` 注入 `TOP_DOCK_CSS`，以 `cssOrigin: 'user'` 覆盖样式：
  - `[data-ponder="player-bar"]` 改为 `position: fixed; top: 10px; left: 50%`
  - 祖先容器带 Tailwind 的 `translate: -50%`，会成为 `position: fixed` 的包含块，因此先把它 `translate: none` 清掉
  - `.lattice-tools` 从 `bottom: 64px` 改为 `top: 64px`
  - `.lattice-tools-stack` 原本相对悬浮球向上展开，搬到顶部后会跑到屏幕外，改为向下展开并限制 `max-height`
- 显隐由 `<html data-folia-top-dock="0|1">` 上的 CSS 过渡控制（220ms）
- 主进程每 `120ms` 轮询 `screen.getCursorScreenPoint()`，判断是否落在当前显示器顶部 `150px` 热区
- 离开热区后延迟 `900ms` 再隐藏，避免鼠标短暂移出时闪烁
- 窗口从托盘唤回时重建轮询并按鼠标位置立即校正一次

## 2. 全局快捷键修复

上游设置页里的"自定义快捷键"选了命令、但没填字母时不会生效；且窗口失焦后快捷键失效。

- 用 `globalShortcut` 注册 `Alt + <字母>`
- 字母来源：渲染层 `localStorage.custom_shortcut_letter`
- 若为空，自动写入 `f` 并 `reload()` 一次，让渲染层重新读取设置
- 每 `5s` 同步一次设置，改动设置后无需重启
- 触发时向渲染层 `dispatchEvent` 一个带 `altKey` 的 `keydown`，复用原有快捷键逻辑

## 3. 窗口层级：始终位于普通窗口之下

原版支持"窗口置顶"，会和桌面整理软件（如 Nexus）冲突。

- `applyMainWindowAlwaysOnTop` / `applyRemoteControlAlwaysOnTop` 强制 `setAlwaysOnTop(false)`
- 初始化、setter、IPC、Linux 歌词模式、遥控窗口五处入口全部强制返回 `false`
- 配置项 `MAIN_WINDOW_ALWAYS_ON_TOP_SETTING_KEY` / `REMOTE_CONTROL_ALWAYS_ON_TOP_SETTING_KEY` 一律写回 `false`，避免旧配置把窗口重新置顶

## 4. 后台内存优化

原版隐藏到托盘后仍保留完整尺寸的 GPU 合成表面，常驻内存约 1.3 GB。

- **隐藏前缩窗**：隐藏到托盘时先把窗口缩到 `64×64`、`opacity = 0`、鼠标穿透，保持 20 秒让 Chromium 重建较小的合成表面，之后再真正 `hide()`
  - 缩窗前记录原尺寸（最大化时用 `getNormalBounds()`），唤回时先恢复尺寸再 `show()`
  - 临时把最小尺寸从 `350×100` 放宽到 `64×64`，恢复时改回
  - `suppressWindowStateSave` 阻止 64×64 被写进窗口状态配置
- **音频服务并入主进程**：`disable-features=AudioServiceOutOfProcess`，省掉常驻的 audio utility 进程
- **关闭原生崩溃收集器**：注释掉 `crashReporter.start()`，省掉 `crashpad-handler` 进程（文本日志仍照常写入 `logs/`，只是不再生成 `.dmp`）
- **允许后台节流**：`backgroundThrottling: true`（主窗口与遥控窗口，原为 `false`）

实测效果（Windows 11 / Electron 43.7.5 / 窗口 1708×1068）：

| 指标 | 原版 | 修改后 |
|---|---|---|
| 隐藏到托盘后私有内存 | ~1.3 GB | 448–478 MB |
| GPU 进程私有内存 | ~520 MB | 165–184 MB |
| 窗口正常显示时 | — | ~800 MB |

---

## 注意

- 早期版本曾尝试关闭硬件加速、把 `force-gpu-mem-available-mb` 压到 8MB、限制 JS 堆来进一步压内存，**会导致 Chromium 丢弃整层画面、窗口碎裂无法操作**，这些改动已全部撤销，请勿重新引入。
- 关闭崩溃收集器后不再生成 `.dmp` 转储文件，排查原生崩溃会缺少转储，可自行恢复该行。
- 本修改版禁用了应用自动更新（上游更新会覆盖 `app.asar`）。

## 许可

本仓库与上游一致，采用 **AGPL-3.0**。原版权归 chthollyphile 及上游贡献者所有。
