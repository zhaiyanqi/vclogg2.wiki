# VCLogg2 log viewer

[简体中文](https://github.com/zhaiyanqi/vclogg2/wiki/Home)

When a request times out, the line just before the error can tell you which service the request was waiting for. Open a log in VCLogg2, search for the failure, then select a match to read the lines around it. You can do the whole investigation locally on Windows, macOS or Linux.

![Guide illustration showing lines 2 and 4 matching a search, with result 4 selected in the original file](https://raw.githubusercontent.com/wiki/zhaiyanqi/vclogg2/images/en/search-context.png)

## Follow a sample investigation

| Start with | What you can find |
| --- | --- |
| One five-line log | Identify the upstream service named just before a timeout and mark the clue. [Trace your first timeout](https://github.com/zhaiyanqi/vclogg2/wiki/EN-Getting-Started) |
| A request handled by the gateway and payments services | Find four related records in a folder and determine which service reported trouble first. [Download and search both logs](https://github.com/zhaiyanqi/vclogg2/wiki/EN-Search-and-Filters#find-a-request-in-a-folder-on-disk) · [Compare the merged timeline](https://github.com/zhaiyanqi/vclogg2/wiki/EN-Result-Export#put-two-services-on-one-timeline) |

For a first installation, [choose the package for your platform](https://github.com/zhaiyanqi/vclogg2/wiki/EN-Installation).

## What are you trying to do?

| I want to… | Open this guide |
| --- | --- |
| Read a file, a folder or yesterday’s session | [Open files and folders](https://github.com/zhaiyanqi/vclogg2/wiki/EN-Opening-Files) |
| Find a phrase in this file or across a directory | [Search logs](https://github.com/zhaiyanqi/vclogg2/wiki/EN-Search-and-Filters) |
| Use a teammate’s filter on my logs | [Download and use a cloud filter](https://github.com/zhaiyanqi/vclogg2/wiki/EN-Cloud-Filters) |
| Keep an important line and explain why it matters | [Mark, color and annotate](https://github.com/zhaiyanqi/vclogg2/wiki/EN-Marks-and-Highlighting) |
| Make dense logs easier to read | [Change font and spacing](https://github.com/zhaiyanqi/vclogg2/wiki/EN-Settings) |
| Search, jump or mark from the keyboard | [Keyboard shortcuts](https://github.com/zhaiyanqi/vclogg2/wiki/EN-Keyboard-Shortcuts) |

For a running service, follow new lines as they arrive. For a handoff, save just the relevant results. [Live logs](https://github.com/zhaiyanqi/vclogg2/wiki/EN-Live-Logs) · [Export results](https://github.com/zhaiyanqi/vclogg2/wiki/EN-Result-Export) · [More workflows](https://github.com/zhaiyanqi/vclogg2/wiki/EN-User-Guide)

## Help and development

[Troubleshooting](https://github.com/zhaiyanqi/vclogg2/wiki/EN-Troubleshooting) · [Privacy](https://github.com/zhaiyanqi/vclogg2/wiki/EN-Privacy-Notice) · [Architecture](https://github.com/zhaiyanqi/vclogg2/wiki/EN-Architecture) · [Build from source](https://github.com/zhaiyanqi/vclogg2/wiki/EN-Building) · [Contribute](https://github.com/zhaiyanqi/vclogg2/wiki/EN-Contributing)
