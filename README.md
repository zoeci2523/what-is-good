# What Is Good?

[中文版](README.zh-CN.md)

An AI agent skill that finds high-quality content by reading community signals — not the content itself.

> Skip the content. Read the signals. Let the community tell you what's worth your time.

## How signal collection works

This skill evaluates content quality by collecting engagement signals from platforms — not by reading the content itself. The depth of signals it can collect depends on your setup:

| Tier | When | What you get |
|------|------|-------------|
| **Full** | [bb-browser](https://github.com/epiral/bb-browser) installed | Structured engagement data: like ratios, upvote counts, comment threads, subscriber counts. Works with platforms that require login (X/Twitter, Zhihu, etc.) |
| **Partial** | Platform has a public API (GitHub, Stack Overflow, etc.) | Same engagement data, no login needed |
| **Minimal** | Neither of the above | Title, URL, snippet, and date only via web search. Quality scores are capped due to limited signals |

**bb-browser gives the best results**, but the skill works without it — it will tell you which tier is active and gracefully degrade. No silent fallbacks.

## What it does

- Scores content 0-10 by engagement ratio, comment quality, author credibility, and recency
- Never reads full content — judges quality from surface signals only
- Works with **any platform** — YouTube, Reddit, GitHub, Hacker News, Stack Overflow, X/Twitter, you name it
- Ships with scoring rules for YouTube, Reddit, GitHub, and Google; add your own with `/what-is-good-customize`
- Default search: GitHub only (to keep token usage low). Add more platforms as you like

## Install

```bash
# Clone the repo and copy only the skill files
git clone https://github.com/user/what-is-good.git /tmp/what-is-good
mkdir -p ~/.claude/skills/what-is-good
cp /tmp/what-is-good/SKILL.md ~/.claude/skills/what-is-good/
cp -r /tmp/what-is-good/references ~/.claude/skills/what-is-good/
rm -rf /tmp/what-is-good
```


## Usage

```
/what-is-good React Server Components best practices
/what-is-good AI agent frameworks 2025
/what-is-good-customize
```

Or just say naturally: *"find good content about distributed systems"*

## How it works

| Step | What happens |
|------|-------------|
| 1 | Parse your topic and select target platforms |
| 2 | Search each platform and collect engagement signals |
| 3 | Read top comments (5-10) to judge community response |
| 4 | Score each result 0-10 based on weighted signals |
| 5 | Present ranked results with reasoning |

## Platform support

This skill works with **any searchable platform**. When the user doesn't specify where to search, it uses the default platform list (GitHub only out of the box).

The skill ships with built-in scoring rules for these platforms:

| Platform | Key signals |
|----------|------------|
| **YouTube** | Like/view ratio, comment quality, channel credibility, bot detection |
| **Reddit** | Subreddit reputation, score x comment combo, post type ranking |
| **GitHub** | Last update, stars, forks, README quality, author identity |
| **Google** | Domain trust tiers, intent match, confidence caps (discovery only) |

For any other platform, the skill applies default quality signals (engagement rate, comment quality, author credibility, recency). You can also create custom scoring rules for any platform with `/what-is-good-customize`.

## Customization

Run `/what-is-good-customize` to:

- **Add or remove** default search platforms
- **Set preferences** for language, content depth, format, recency, and trusted sources
- **Create scoring rules** for new platforms

Config files are stored in your skill's `references/` directory and applied on every search.

## Requirements

- [bb-browser](https://github.com/epiral/bb-browser) (optional but recommended — see signal collection tiers above)

## Project structure

```
what-is-good/
├── SKILL.md                        # Main skill instructions
├── references/
│   ├── default-platforms.md        # Which platforms to search by default
│   ├── user-preferences.md         # Your personal quality criteria
│   └── platforms/
│       ├── youtube.md              # YouTube scoring rules
│       ├── reddit.md               # Reddit scoring rules
│       ├── github.md               # GitHub scoring rules
│       └── google.md               # Google scoring rules
└── what-is-good.skill              # Packaged skill for easy install
```

## License

MIT
