# claude-skill-记录

Claude Code skill，一句话记笔记或日记。

## 功能

说"记笔记"或"记日记"，AI 自动判断类型并写入对应文件。说法模糊时会先确认。

**笔记模式**
- 创建格式化 Markdown 笔记，写入 `Notes/` 目录
- 自动更新 `Notes/AI笔记索引.md`，按分类归档

**日记模式**
- 追加写入 `Journal/<YYYY-MM-DD>.md`，带时间戳
- 30 分钟内的感悟合并到同一时间块
- AI 生成 2-3 句精炼反馈，写入文件同时展示给用户
- 自动更新 `Journal/日记索引.md`（按时间倒序）
- 每次写入后更新当天文件的 `summary` frontmatter 字段

## 安装

```bash
cp -r . ~/.claude/skills/记录
```

之后在 Claude Code 里说"记日记"或"记笔记"即可触发。

## 触发词

`记一下` `记录` `帮我记` `记日记` `记笔记` `写日记` `写笔记`

## 需要提前创建的目录

```
Notes/
Notes/AI笔记索引.md
Journal/
Journal/日记索引.md
```

## License

MIT
