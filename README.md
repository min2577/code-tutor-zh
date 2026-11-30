# code-tutor-zh

一个教初学者读代码的中文 Agent Skill。每次讲一个小模块，拿具体数据走一遍，讲完停下来等你确认。

## 怎么讲

- 用白话解释代码在做什么，保留源码里的英文变量名和关键字，方便回去对照。
- 读不懂原代码时，写一份能和源码逐句对上的中文伪代码。
- 遇到链式调用或框架写法时，用普通 Python 拆开，再展示每一步的输入和结果。
- 按指定行号开始讲。讲完一段可以回复 1 继续，也可以先问卡住的地方。

教学规则和三份讲解模板都在 [SKILL.md](SKILL.md)。

## 在 Codex 中使用

1. 把 [SKILL.md](SKILL.md) 保存到 `~/.agents/skills/code-tutor-zh/`。只想在某个项目里使用时，可以放到该项目根目录的 `.agents/skills/code-tutor-zh/`。
2. 在 Codex 中调用 `$code-tutor-zh`。如果列表里暂时没显示，重启 Codex 后再试。

> 用 `$code-tutor-zh` 从第 107 行开始讲。先用一组具体的数据演示输入和输出。一次讲一小段，我回复 `1` 再继续。

[Codex 技能安装与调用说明](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## 许可证

[MIT](LICENSE)
