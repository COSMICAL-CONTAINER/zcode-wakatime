# zcode-wakatime · 让 WakaTime 统计 ZCode 使用时长

[WakaTime](https://wakatime.com) 是最受程序员欢迎的编程时长统计服务：在编辑器里装一个插件，它就自动统计你每天写代码的时间、语言、项目分布，生成日报、周报和年度总结。它官方支持 30+ 编辑器和 IDE——VSCode、JetBrains 全家桶、Neovim、Visual Studio……

本项目是 ZCode 的备用计时方案：通过 ZCode hook 在提交提示词、工具调用后发送 WakaTime 心跳，使用时长按工作目录归属项目。单文件、零第三方依赖（仅 Python 标准库），支持 Windows、Linux 和 macOS。已使用 WakaTime 原生 ZCode 统计的用户不需要此 hook。

## ⚠️ 安装前必读：原生统计与 hook 二选一

WakaTime CLI 自 [v2.24.0](https://github.com/wakatime/wakatime-cli/releases/tag/v2.24.0)（2026-08-07）起内置 ZCode 会话解析器，默认会尝试原生解析：每次 `wakatime-cli` 心跳调用都会顺带读取 `~/.zcode/cli/db/db.sqlite`，本插件自己的调用也算。原生解析与本项目的 hook 是两条独立路径，可能上报同一段 ZCode 活动。

- **原生统计已启用，或无法确认是否启用：不要安装 hook。** 看板暂时没有 ZCode 数据，不能证明原生统计已关闭。也不要只凭没装 VS Code 插件就判断原生统计没开：本 hook 也会调用 WakaTime CLI。
- 只有确认 **hook 实际调用的 CLI，以及本机其他会运行的 CLI，都不会原生上报 ZCode**，才继续安装。需要准备 Python、脚本能找到的 `wakatime-cli` 和可用的 WakaTime API Key。不要为了满足前置条件先装 VS Code 的 WakaTime 插件。
- 已经同时使用两种方式、想保留原生统计：只移除 `~/.zcode/cli/config.json` 的 `hooks.events.UserPromptSubmit` 和 `hooks.events.PostToolUse` 中指向 `zcode_wakatime_hook.py` 的条目，保留其他 hook，重启会话。若通过插件注册了同一 hook，也要停用该注册。此操作不会修改历史记录。

## 一键安装（复制给 ZCode 里的 GLM）

```text
请按下面的检查结果决定是否安装 zcode-wakatime：
https://github.com/COSMICAL-CONTAINER/zcode-wakatime

1. 先只读检查 hook 会用到的 wakatime-cli，以及本机其他 WakaTime CLI 的版本和配置。
   判据：版本不低于 v2.24.0 即视为默认会原生解析，按原生统计已启用处理。
   只有确认这些 CLI 都不会原生上报 ZCode，且 Python、CLI、API Key 均已就绪，才继续。
   原生统计已启用、无法确认状态或缺少依赖时，说明原因并停止：
   不下载脚本、不改配置、不安装编辑器插件、不输出 API Key。
2. 分别检查 UserPromptSubmit 和 PostToolUse 在用户配置 ~/.zcode/cli/config.json、
   工作区配置和已启用插件中的注册情况。可在「设置 → Hooks」核对来源和状态。
   工作区配置可能位于 <project>/.zcode/config.json 或 <project>/zcode.json。
   同一事件已有指向 zcode_wakatime_hook.py 的 hook 就跳过该事件。按实际脚本判断，
   忽略 Python 命令和路径写法的差异。其他用途的 hook 不影响判断。
   若该脚本仅在工作区生效、只匹配部分工具、被禁用、待审核、脚本缺失或同一事件有多份，
   列出来源和状态后停止整个安装，不自动启用、提权、清理或扩大作用域。
   用户级安装会影响其他工作区。若只能核查当前工作区，无法确认其他受影响工作区
   是否已注册同一脚本，先停止并请用户决定。若 hooks.enabled 显式为 false，
   报告后停止，不修改总开关。两个事件均检查完并确认可以继续后，再执行下一步。
3. 两个事件都已配置则不做改动；否则只为缺少的事件添加以下钩子块。优先复用已有脚本；没有才下载到固定目录
   （如 ~/.zcode/zcode-wakatime/），并使用脚本的绝对路径：
   {"hooks":[{"type":"process","command":"python",
     "args":["<脚本绝对路径>"],"timeoutMs":5000,"statusMessage":"WakaTime 心跳"}]}
4. 保留其他配置；如需新建 hooks 配置，设置 hooks.enabled 为 true。
   若已有配置但不确定 hook 是否启用，先报告，不自行改总开关。校验 JSON 后再写入，并提醒我重启会话。
```

> **Windows 提示**：如果每次触发 hook 都会闪黑框，可把该 hook 的 `python` 换成 `pythonw`（或 `pythonw.exe` 的完整路径）。

## 方式二：手动安装

按上面相同的步骤检查原生统计与依赖，只补缺少事件的 hook。修改后校验 JSON，再重启 ZCode 会话。

## 工作原理

- 钩子（`hooks/hooks.json`）在 UserPromptSubmit / PostToolUse 触发脚本；脚本读取事件 JSON 里的 `cwd` 作为项目目录
- 同一项目 **60 秒**内只发一条心跳（WakaTime 的时长分组超时为 2 分钟，节流贴近该值可避免 AI 长任务空档截断累计），状态存于 `~/.wakatime/zcode-wakatime/` 的 marker 文件 mtime，无内容写入
- 以**分离进程**调用 `wakatime-cli --entity ZCode --entity-type app --project <目录名> --category coding`，钩子毫秒级返回，不阻塞会话
- 断网自动走 wakatime-cli 离线队列，联网补发

## 类别说明

心跳类别用 `coding`——实测这是唯一计入编码时长的类别；`ai coding` 类别只进 WakaTime 的 AI 分析页、不产生时长（已实测验证）。想单独归类改脚本里的 `--category` 即可。

## 目录结构

```
zcode_wakatime_hook.py        钩子脚本（单文件，仅 Python 标准库）
hooks/hooks.json              钩子声明
.zcode-plugin/plugin.json     ZCode 插件清单（官方插件市场开放上架后，将第一时间打包提交）
```

## 隐私

本插件不上传任何代码内容：心跳只含项目名、时间戳和类别；WakaTime API Key 始终留在本机 `~/.wakatime.cfg`，不经过本插件读写。

## 许可

MIT License © 2026 [COSMICAL-CONTAINER](https://github.com/COSMICAL-CONTAINER)

协作：ZCode 智能体（GLM，Z.ai）

## 致谢

- [WakaTime](https://wakatime.com) —— 程序员时长统计
- [ZCode](https://zcode.z.ai) —— GLM 氛围编程工具
