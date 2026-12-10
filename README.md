# zcode-wakatime · 让 WakaTime 统计 ZCode 使用时长

[WakaTime](https://wakatime.com) 是最受程序员欢迎的编程时长统计服务：在编辑器里装一个插件，它就自动统计你每天写代码的时间、语言、项目分布，生成日报、周报和年度总结。它官方支持 30+ 编辑器和 IDE——VSCode、JetBrains 全家桶、Neovim、Visual Studio……

但支持列表里**没有 ZCode**（Z.ai 的 GLM 氛围编程工具）。你在 ZCode 里干活的时间，WakaTime 完全统计不到——AI 分析页虽然能看到 GLM 的 token 消耗，但那是另一条日志解析管道，不计时长。**本项目就是为补上这块空白而来的**：用 ZCode 钩子实现 WakaTime 插件，每次提交提示词、每次工具调用后自动发心跳，使用时长按工作目录归属项目（⚠ 2026-12 起 wakatime-cli 已能原生统计 ZCode 时长，与本插件并存会双计时，安装前先看下一节说明）。单文件、零第三方依赖（仅 Python 标准库）、Windows/Linux/macOS 通用。

## ⚠️ 安装前必读（2026-12 更新）：先确认你真的需要它

较新版本的 wakatime-cli（≥ v2.26.2）已内置 **ZCode 会话解析器**：它读取 ZCode 的本地数据库 `~/.zcode/cli/db/db.sqlite`，把 ZCode 的使用时长（含文件粒度、语言识别、AI 增删行）直接上报 WakaTime，编辑器归因为 **ZCode**。任何一次 wakatime-cli 调用都会顺带触发它——装了 WakaTime 插件的 VS Code、Claude Code 等都算触发源。

因此：

- **如果你本机已有任何其他 wakatime-cli 触发源（如 VS Code 的 WakaTime 插件），不要再装本插件**——同一段使用会被两边各记一遍（本插件归因为 `Zcode`），而 WakaTime 无法合并编辑器条目，看板会永久出现两个条目、总时长虚高；
- 本插件适用于：本机**没有**任何其他 wakatime-cli 触发源，或你明确想完全掌控心跳管道（只要项目粒度、不想上报文件级信息）的场景；
- 已经两者并存、想停掉本插件的：删除 `~/.zcode/cli/config.json` 里 hooks.events 的 UserPromptSubmit / PostToolUse 中指向 `zcode_wakatime_hook.py` 的钩子块，重启会话即可；历史数据里的两个条目无法合并，但停用后不再增长。

## 一键安装（推荐：直接丢给 ZCode 里的 GLM）

把下面整段话复制发给 ZCode 会话，GLM 会自动完成全部安装：

```text
请帮我安装 zcode-wakatime 插件（让 WakaTime 统计你的使用时长），仓库：
https://github.com/COSMICAL-CONTAINER/zcode-wakatime

步骤：
1. 下载仓库里的 zcode_wakatime_hook.py 到固定目录（如 ~/.zcode/zcode-wakatime/）
2. 编辑 ~/.zcode/cli/config.json，在 hooks.events 的 UserPromptSubmit 和 PostToolUse
   两个数组里各追加一个钩子块（保留已有钩子，不要删改别的）：
   {"hooks":[{"type":"process","command":"python",
     "args":["<脚本绝对路径>"],"timeoutMs":5000,"statusMessage":"WakaTime 心跳"}]}
3. 确认 hooks.enabled 为 true，改完校验 JSON 合法
4. 完成后提醒我重启 ZCode 会话生效
```

> **Windows 提示**：如果安装后每次触发钩子会闪黑色命令行框，把钩子里的 `"command": "python"` 换成 `"command": "pythonw"`（或 pythonw.exe 的完整路径）即可——pythonw 是无控制台版本，效果完全相同。

> 前置：本机装过任意 WakaTime 编辑器插件（`~/.wakatime/` 下有 wakatime-cli、`~/.wakatime.cfg` 里有 key）。没装过的话先在 VSCode 里装个 WakaTime 插件并登录一次。

## 方式二：手动安装

见上一节"一键安装"里的步骤 2-3，用编辑器改 `~/.zcode/cli/config.json` 即可；或把 README 直接丢给任何 AI 编码工具照做。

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
