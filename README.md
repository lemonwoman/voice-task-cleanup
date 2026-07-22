# Voice Task Cleanup

一个用于 Codex 的语音输入清洗 Skill。它会先整理语音转文字的结果，再把内容转换成清晰、可执行的任务，最后继续完成任务。

## 它能做什么

- 删除口头禅、重复表达和已经被自己否定的句子。
- 根据上下文修正常见的语音识别错别字、同音字和技术名词。
- 保留仍未确定的选项，不擅自替用户做重要决定。
- 把编程或产品需求整理成目标、背景、要求、排除项、未知信息、执行计划和验证方式。
- 把会议或一般语音笔记整理成摘要、要点、决定、行动项和待确认问题。
- 整理完成后继续执行原任务，而不是只返回一份改写后的文字。

## 安装

需要先在电脑上安装 Node.js，使终端可以使用 `npx`。

在 PowerShell、Windows Terminal 或其他终端中运行：

```powershell
npx --yes skills add lemonwoman/voice-task-cleanup -g -y
```

参数说明：

- `-g`：安装为当前用户的全局 Skill，可以在不同项目中使用。
- `-y`：自动确认安装提示。

也可以直接在 Codex 中发送：

> 请使用 skill-installer，从 https://github.com/lemonwoman/voice-task-cleanup 安装全局技能 voice-task-cleanup，并在安装后验证。

安装完成后，重新打开 Codex 或开始一个新任务。

## 验证安装

运行：

```powershell
npx --yes skills list -g --json
```

如果输出中出现 `"name": "voice-task-cleanup"`，说明安装成功。

## 使用方法

当请求明确来自语音输入，或者内容包含口述、听写、自我纠正和明显的语音识别错误时，Skill 会优先整理内容。

你也可以显式调用它：

```text
请使用 $voice-task-cleanup，先整理下面这段语音输入，再执行任务：
我想让你看看上传那里，呃不是旧的那个，是新的剧本上传流程，看看为什么上传以后没有进入审核。
```

整理后的任务会接近下面的结构：

```text
目标：排查新版剧本上传后没有进入审核步骤的问题。
要求：同时检查前端和后端，并修复最小范围的根因。
排除项：不要重新设计上传流程，也不要修改旧版流程。
验证：确认上传成功后可以进入审核步骤，并运行相关测试。
```

## 工作边界

- 这个 Skill 不读取麦克风，也不负责把音频转成文字；它处理的是已经完成语音转写的文本。
- 对代码、命令、网址、文件路径、ID 和引号中的原文保持谨慎，不会在没有明确依据时擅自修改。
- 如果一个模糊选项会影响费用、安全、数据删除或用户可见行为，它会保留不确定性并询问用户。

## 更新

```powershell
npx --yes skills update voice-task-cleanup -g -y
```

## 卸载

```powershell
npx --yes skills remove voice-task-cleanup -g -y
```

## 仓库结构

```text
voice-task-cleanup/
├── SKILL.md
├── README.md
└── agents/
    └── openai.yaml
```

- `SKILL.md`：Skill 的触发条件和执行规则。
- `agents/openai.yaml`：Codex 界面显示名称、简短说明和默认提示语。
