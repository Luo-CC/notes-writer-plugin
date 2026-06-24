# Notes Writer - 笔记书写插件

个人知识库笔记风格指南，适用于编程、电路、PCB、元器件、考研理论、毕业设计、工具教程等所有笔记类型。

## 包含的技能

| 技能名 | 说明 |
|--------|------|
| `笔记书写` | 提供12条通用写作规则 + 11种笔记类型专属模板 + 各类型示例 |

## 安装

在 Claude Code 中执行以下两步：

**第一步：添加 marketplace**

```
/plugin marketplace add notes-skills https://github.com/Luo-CC/notes-writer-plugin.git
```

**第二步：安装插件**

```
/plugin install notes-writer-plugin@notes-skills
```

## 使用

安装后，输入以下任意关键词即可自动调用：

- "写笔记" / "记一下" / "写个XX笔记"
- "整理笔记" / "补充笔记" / "续写笔记"

或手动调用：

```
/笔记书写
```

## 文件结构

```
notes-writer-plugin/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   └── 笔记书写/
│       ├── SKILL.md
│       └── references/
│           ├── style-guide.md
│           └── examples.md
└── README.md
```
