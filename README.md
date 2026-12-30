# 剪映与 CapCut 剪辑技能

我剪一段口播时，先听剪掉停顿后那句话还顺不顺，再看看字幕是不是跟着声音走。两处都对了，才值得把同一套处理套到整条片子上。

我把剪映和 CapCut 的操作说明按任务整理在这里。想知道一项任务应该用界面完成，还是直接读写草稿 JSON，先看 [SKILL.md](SKILL.md) 里的任务表。

## 按手头的任务找文档

| 我现在要做的事 | 从这里开始 |
| --- | --- |
| 把素材接成一条时间线，先试剪一个片段 | [基础剪辑步骤](docs/minimal-command-sop.md) |
| 拆分一个包含字幕、配音和导出要求的任务 | [任务选择和执行顺序](docs/agent-playbook.md) |
| 对照草稿里的轨道、素材和时间参数 | [接口说明](docs/api.md) · [分项规则](rules/) |
| 把一段长视频整理成解说分镜 | [影视解说提示词](prompts/movie_commentary.md) |
| 把技能说明改写成入门教程 | [教程写作提示词](prompts/readme_to_tutorial.md) |

## 我怎么试剪

我先复制一份草稿，再写清系统、剪映或 CapCut 版本、素材位置、目标时长和画幅。比如剪一条竖屏口播，我会先截一小段，保留换气，去掉多余的空白，再回到软件里检查句首有没有被切掉、字幕有没有提前、导出后声音和画面是否同步。

这里收录的是操作文档、规则和提示词。文档中示范的 Python 脚本和运行环境需要另行准备；只查流程和草稿字段，直接阅读上面的文件就可以。

## 参考来源

剪辑流程、任务划分和操作规则参考 [isYangs/jianying-editor-skill](https://github.com/isYangs/jianying-editor-skill)。草稿 JSON 结构部分沿用该项目对 capcut-mate、pyJianYingDraft、pyCapCut、VectCutAPI、jianying-mcp、capcut-mcp-server、capcut-mcp、capcut-ai-editor/SmartCut 和 capcut-cli 的整理，见 [SKILL.md 开头的来源说明](SKILL.md)。
