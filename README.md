# Skills

个人可复用的 agent skill 集合。每个 skill 一个目录，入口固定为 `<skill-name>/SKILL.md`，文件头是 YAML front matter（`name` + `description`）。

本仓库不绑定某个特定 agent：Qoder、DSH 等读取 `skills/<name>/SKILL.md` 的工具都能直接用。

## 安装

把 skill 目录放进你所用工具的 skills 目录即可。

**方式一：克隆后复制（推荐，不会破坏已有 skill）**

```sh
git clone https://github.com/chenlihao19950428/Skills.git
# 然后把需要的 <skill-name>/ 目录复制到：
#   Windows: C:\Users\<你>\.qoder-cn\skills
#   macOS/Linux: ~/.qoder-cn/skills
```

**方式二：直接克隆到 skills 目录**（仅当该目录为空或不存在时）

```sh
git clone https://github.com/chenlihao19950428/Skills.git ~/.qoder-cn/skills
```

更新：`git pull` 后重新复制对应目录。

## Skills

| Skill | 用途 | 触发场景 |
| --- | --- | --- |
| [requirement-alignment-gate](requirement-alignment-gate/SKILL.md) | 写第一行业务代码前，把「要做什么、不做什么、怎么复用、有哪些副作用」问清楚并留下书面结论；产出复用/扩展/新增映射表、接口差分表和分批实施计划 | 收到功能或改造需求、前端先行的规格/原型；要改遗留接口、共享表、多端共用代码；双轨兼容 |

## 新增 skill

1. `mkdir <skill-name>`，写 `SKILL.md`，front matter 至少包含 `name` 和 `description`（description 写清「什么时候用它」，触发词放进去）。
2. 正文写流程、模板和反例；不要写本机绝对路径、账号、内部项目名。
3. 提交并在上面的表格里加一行。

## 写作约定

- **可迁移**：只写方法论与可复用的字段/命令示例，不依赖某个仓库里的文件。
- **反例脱敏**：真实事故可以保留（它解释了规则从哪来），但去掉项目名、人名、内部系统名，并把具体字段标注为示例。
- **自包含**：SKILL.md 单独拿走也能用，不要求读者先看其他文档。
