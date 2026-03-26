# What Is Good?

[English](README.md)

一个 AI agent skill，通过读取社区信号来发现高质量内容 —— 而不是阅读内容本身。

> 跳过内容，读取信号。让社区告诉你什么值得看。

## 信号采集机制

这个 skill 通过采集平台上的互动信号来评估内容质量，而不是阅读内容本身。能采集到多深的信号取决于你的环境：

| 层级 | 条件 | 能获取的信号 |
|------|------|-------------|
| **完整** | 安装了 [bb-browser](https://github.com/epiral/bb-browser) | 结构化互动数据：点赞比、投票数、评论区内容、订阅量。支持需要登录的平台（X/Twitter、知乎等） |
| **部分** | 平台有公开 API（GitHub、Stack Overflow 等） | 同样的互动数据，无需登录 |
| **最低** | 以上都没有 | 仅有标题、URL、摘要和日期（通过网页搜索）。由于信号有限，质量评分会有上限 |

**bb-browser 能获得最好的效果**，但没装也能用 —— skill 会告诉你当前处于哪个层级，并自动降级处理。不会静默回退。

## 功能

- 从 0-10 分评估内容质量，维度包括互动率、评论质量、作者可信度、时效性
- 不读全文 —— 仅从表面信号判断质量
- 支持**任意平台** —— YouTube、Reddit、GitHub、Hacker News、Stack Overflow、X/Twitter 等等
- 内置 YouTube、Reddit、GitHub、Google 的评分规则；可通过 `/what-is-good-customize` 添加更多
- 默认只搜 GitHub（节省 token），可自行添加更多平台

## 安装

```bash
# 克隆仓库，只复制 skill 文件
git clone https://github.com/user/what-is-good.git /tmp/what-is-good
mkdir -p ~/.claude/skills/what-is-good
cp /tmp/what-is-good/SKILL.md ~/.claude/skills/what-is-good/
cp -r /tmp/what-is-good/references ~/.claude/skills/what-is-good/
rm -rf /tmp/what-is-good
```


## 使用

```
/what-is-good React Server Components 最佳实践
/what-is-good AI agent 框架 2025
/what-is-good-customize
```

或者直接用自然语言：*"帮我找分布式系统相关的好内容"*

## 工作流程

| 步骤 | 做什么 |
|------|--------|
| 1 | 解析话题，选择目标平台 |
| 2 | 搜索各平台，采集互动信号 |
| 3 | 读取热门评论（5-10 条）判断社区反馈 |
| 4 | 按加权信号对每条结果评 0-10 分 |
| 5 | 展示排名结果及评分理由 |

## 平台支持

这个 skill 支持**任意可搜索的平台**。当用户没有指定搜索范围时，使用默认平台列表（开箱即用只有 GitHub）。

内置评分规则的平台：

| 平台 | 关键信号 |
|------|---------|
| **YouTube** | 点赞/播放比、评论质量、频道可信度、机器人检测 |
| **Reddit** | 子版块声誉、分数x评论量组合、帖子类型排序 |
| **GitHub** | 最近更新时间、star 数、fork 数、README 质量、作者身份 |
| **Google** | 域名信任度分层、意图匹配、置信度上限（仅作发现用途） |

其他平台会使用默认质量信号（互动率、评论质量、作者可信度、时效性）。你也可以通过 `/what-is-good-customize` 为任意平台创建自定义评分规则。

## 自定义

运行 `/what-is-good-customize` 可以：

- **增删**默认搜索平台
- **设置偏好**：语言、内容深度、格式、时效性、信任来源
- **创建评分规则**：为新平台定制

配置文件存储在 skill 的 `references/` 目录下，每次搜索时自动应用。

## 环境要求

- [bb-browser](https://github.com/epiral/bb-browser)（可选但推荐 —— 详见上方信号采集层级）

## 项目结构

```
what-is-good/
├── SKILL.md                        # 主 skill 指令
├── references/
│   ├── default-platforms.md        # 默认搜索平台
│   ├── user-preferences.md         # 个人质量偏好
│   └── platforms/
│       ├── youtube.md              # YouTube 评分规则
│       ├── reddit.md               # Reddit 评分规则
│       ├── github.md               # GitHub 评分规则
│       └── google.md               # Google 评分规则
└── what-is-good.skill              # 打包好的 skill 文件
```

## 许可证

MIT
