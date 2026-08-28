# Writing Like Sun

[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-portable-0f766e)](https://agentskills.io/)
[![Codex](https://img.shields.io/badge/Codex-ready-111827)](https://developers.openai.com/codex/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Language: Chinese](https://img.shields.io/badge/language-Chinese-c2410c)](README.md)
[![Status: Experimental](https://img.shields.io/badge/status-experimental-7c3aed)](README.md)

一张便签纸的重量，通常不到一克。

一个真正能让人继续读下去的开头，分量无法用秤来衡量。

Writing Like Sun 把一篇高完成度的故事样文拆成标题、开头、节奏、结构、人物欲望、物件回调和结尾机制，再把这些机制交给新的虚构人物和新的事件。它不是文学课本，也不是一键制造名作的机器。它是一套可以上传、分享、复用的 Codex Skill，用来把“我喜欢这篇文章的感觉”变成可操作的写作流程。

本 Skill 的方法提炼自用户提供的一篇知名 X 文章样本，重点学习其冷静叙述、数字反差、流程化荒诞、空置空间和首尾回环。这里的“知名 X”是项目对参考样文的占位称呼，不构成作者、奖项、版权或文学地位的事实认证。项目定位是向新概念作文比赛所代表的叙事完成度靠近，而不是承诺任何比赛等级、获奖结果或自动生成名作。

## 它解决什么问题

很多人能说出“想写得像某篇文章”，却说不出到底要像什么。Writing Like Sun 把模糊感觉拆成可以检查的变量：标题保留什么槽位，开头先给什么信息，什么时候回到过去，人物如何用行动暴露欲望，笑点为什么来自流程而不是段子，以及结尾如何用一个旧物重新解释全文。

它适合：

- 从一篇故事样文提炼写作规范和注意事项。
- 把人物、地点、时代、欲望、冲突和结局换掉，生成新的整活故事。
- 保留参考文的标题逻辑、开头推进、段落节奏和叙述姿态。
- 把故事转换为文学剧本和 AI 制作执行稿。
- 对成稿做人物、时间线、因果、节奏、原创变化和短剧可拍摄性检查。

## 文章是什么感觉

默认气质是中文、第一人称、克制、冷幽默、荒诞但不喧闹。文章倾向于短段落和短句，少用解释性的心理独白，多用数字、账单、工作人员、物件、手续和重复动作承载情绪。

常见的阅读运动是：

```text
极端数字或具体反差
-> 立即出现一个不合常理的要求
-> 用酒店、物流、财务或行政流程把要求执行下去
-> 提前埋下离开、失踪或关系破裂的预兆
-> 回到过去，解释人物为何会走到这里
-> 逐级升级欲望和代价
-> 第一次拒绝或第一次失控
-> 结尾回收开头的数字、旧物或一句话
```

它不是传统段子合集，也不是爽文模板。喜剧感主要来自小情绪被做成大工程、荒诞要求被认真执行，以及叙述者始终保持过分平静。

## 快速开始

### 1. 安装

下载本仓库，上传或复制 `writing-like-sun/` 整个目录到你的 Codex Skill 目录。Skill 至少需要：

```text
writing-like-sun/
├── SKILL.md
├── agents/openai.yaml
└── references/
```

Windows PowerShell：

```powershell
git clone https://github.com/LucienLL/writing-like-sun.git "$env:USERPROFILE\.codex\skills\writing-like-sun"
```

macOS / Linux：

```bash
git clone https://github.com/LucienLL/writing-like-sun.git ~/.codex/skills/writing-like-sun
```

如果你的 Codex 客户端支持上传 Skill，也可以下载仓库 ZIP，解压后上传整个 `writing-like-sun` 目录。安装后开启一个新任务，让 Codex 重新发现 Skill。

它不依赖 Obsidian、本机数据库、固定路径、API Key、MCP server 或网络服务。

### 2. 直接调用

在 Codex 中使用：

```text
Use $writing-like-sun to analyze this reference story, extract its title and opening logic, and generate a new Chinese story with fictional characters.
```

也可以指定完整链路：

```text
Use $writing-like-sun. Run analyze -> configure -> remix -> review -> script.
Reference story: [paste or attach the article]
New premise: [your premise]
Characters: [fictional characters]
Ending direction: [tragic/comic/open/reversal]
```

### 3. 只运行一个模式

```text
Use $writing-like-sun in analyze mode. Extract the title grammar, opening sequence, narrative mechanics, motifs, and non-transferable surface features.
```

可用模式：

| 模式 | 输出 |
| --- | --- |
| `analyze` | `StyleAnalysis`：样文事实、候选机制、标题策略、开头策略、边界 |
| `configure` | `StoryBible`：人物、欲望、阻力、时间线、场景、结局和变量表 |
| `remix` | 按样文机制生成新的故事，并给出变化说明 |
| `write` | 完整中文故事文章 |
| `script` | 文学剧本版 + AI 制作执行版 |
| `review` | 自动初筛、问题清单、评分和人工审阅建议 |

## 可以自定义什么

### 故事核心

- 题材标签：财富、执念、亲密关系、欲望、反转、讽刺等。
- 核心前提：谁在什么地方提出了什么不合常理的要求。
- 主题问题：关系、控制、孤独、记忆、身份或代价。
- 结局方向：悲剧、喜剧、开放、反转、苦甜。

### 人物

- 姓名、年龄段、职业、身份和关系。
- 公开目标、隐秘需求、恐惧或创伤。
- 人物矛盾、权力关系、依赖关系。
- 哪个决定会改变剧情，以及人物最终接受或拒绝了什么。

人物默认使用虚构姓名。输入真人姓名时，Skill 会提示名誉、人格和平台风险，并建议虚构化；它不会替真人补写未经证实的性、犯罪、财务或私生活事实。

### 表达和结构

- 第一人称或近距离第三人称。
- 克制、荒诞、温柔、残酷、冷面等语气优先级。
- 标题槽位、长度和信息密度。
- 开头的数字反差、立即要求、流程细节、破裂预兆和回溯位置。
- 段落长短、对话比例、数字密度和重复方式。
- 反复出现的物件、地点、动作或系统提示。

默认规则是：标题和开头优先保持参考样文的逻辑，正文更换人物、事件因果、场景和语义内容。若你明确要求另一种标题或开头，Skill 会记录这一偏离。

### 输出规格

- 文章长度：按字符数或短篇/中篇等预设。
- 文章用途：纯故事、公众号文章、短视频旁白底稿等。
- 短剧集数和单集时长：默认每集 60–90 秒、12–24 集，也可自定义。
- 剧本深度：只要文学剧本，或同时输出镜头、画面提示词、动作、音效、配音和时长。
- 输出格式：Markdown，或附带机器可读 JSON。

## 推荐工作流

```text
analyze
  -> configure
  -> 先锁定标题与开头蓝图
  -> remix / write
  -> review
  -> script
  -> review again
```

每一步都会说明使用了哪个中间产物、哪些是样文事实、哪些是推断、哪些变量仍未确定。复杂创作建议先用引导模式；一键生成适合已经确认过人物、冲突和结局的场景。

## 示例文章

完整示例：[《我的女友阮秋》](examples/sample-article-ruan-qiu.md)

这篇示例保持了“我的女友 + 虚构姓名”的标题槽位，也使用数字反差、空置空间、流程化要求、第一次拒绝和旧物回收，但没有复制参考样文的人物、地点或事件链。

## 输出结构

Skill 会按需生成以下结构化中间产物：

- `StyleAnalysis`：区分观察事实、候选规则、证据、置信度和不可迁移表层特征。
- `StoryBible`：固定人物动机、关系、阻力、时间线、关键场景、结局和变量替换。
- `StoryDraft`：记录标题、开头蓝图、正文版本、节拍、语言约束、意象和修改记录。
- `DramaScript`：同时提供文学剧本和 AI 制作执行表。
- `QualityReport`：报告阻塞问题、评分、警告、修改动作和人工问题。

Markdown 适合阅读和编辑，JSON 适合后续模式继续处理。Skill 不强制写盘，也不产生隐藏的全局状态。

## 版权、真人和发布边界

- 本仓库只包含 Skill 规则和脱敏示例，不包含用户提供的完整参考文章。
- 本项目按“参考样文由使用者拥有或已获授权”设计；上传文件不自动证明你拥有公开改编权。
- “知名 X 文章”“新概念作文比赛等级”在本 README 中属于项目定位和宣传性表达，不是作者背书、比赛认证或质量保证。
- 高相似度默认保留的是标题逻辑、开头信息顺序、节奏和叙事机制；不要把它当作对不明来源文本的逐句续写工具。
- 公开发布前，请自行确认样文许可证、改编权、署名义务、商业限制和真人/现有 IP 风险。

## 质量门禁

`review` 会优先拦截：

- 人物目标与行动互相矛盾且没有变化过程。
- 时间线、因果链或结局依赖未铺垫的信息。
- 文章只是替换人名，没有改变语义事件链。
- 默认高保真模式下，标题没有保持槽位/密度，开头没有完成“钩子到回溯”的信息顺序。
- 真人被写入未经证实的敏感事实。
- 短剧缺少开头钩子、冲突、推进或集尾悬念。
- 对白和动作超出声明的单集时长。

自动评分只是初筛，最终仍需要人工审阅。

## 参考与设计来源

Skill 格式和渐进披露设计参考了：

- [Agent Skills specification](https://agentskills.io/specification)
- [agentskills/agentskills](https://github.com/agentskills/agentskills)
- [anthropics/skills](https://github.com/anthropics/skills)
- [openai/plugins](https://github.com/openai/plugins)
- [STRYXTN/awesome-ai-research-writing](https://github.com/STRYXTN/awesome-ai-research-writing)

这些链接用于学习目录组织、输出契约和评审流程，不是运行时依赖。外部资料具有时效性，采用前应复核当前版本和许可证。

## 目录

```text
writing-like-sun/
├── SKILL.md
├── README.md
├── LICENSE
├── agents/
│   └── openai.yaml
├── references/
│   ├── analysis-schema.md
│   ├── drama-script-schema.md
│   ├── quality-rubric.md
│   ├── story-bible-schema.md
│   └── workflow.md
└── examples/
    └── sample-article-ruan-qiu.md
```

## License

本项目采用 [MIT License](LICENSE)。参考样文和用户自行输入的素材不随本仓库授权；它们的权利和发布责任仍归相应权利人。
