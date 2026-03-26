---
name: what-is-good
description: Find high-quality content on any topic by reading community signals instead of content. Search multiple platforms (YouTube, Reddit, GitHub, Google, etc.) in parallel and score results by engagement ratio, comment quality, author credibility, and recency. Trigger when user asks to find good content, best resources, quality tutorials, or says "what is good about X". Also provides `/what-is-good-customize` for configuring platforms and personal preferences.
---

# What Is Good?

Skip the content. Read the signals. Let the community tell you what's worth your time.

## Data collection tiers

Detect which tier is available before searching:

1. Run `bb-browser --version`. If it succeeds → **Full tier**: structured engagement data from any platform, including those requiring login.
2. If bb-browser is not found → tell the user: *"bb-browser is not installed. Searching via public APIs and web search — engagement signals will be limited for some platforms."* Then use **Partial tier** (public APIs: GitHub, Stack Overflow, etc.) or **Minimal tier** (web search only: title, URL, snippet, date — confidence cap applies per `references/platforms/google.md`).

Do not silently degrade. Always tell the user which tier is active.

---

## Workflow

### Step 1 — Parse the request

**No topic provided?** Show the welcome message below, then stop and wait for user input.

```
👋 What Is Good — find quality content by reading community signals

Usage:
  /what-is-good [topic]              Search for quality content on a topic
  /what-is-good-customize            Configure platforms and preferences

Examples:
  /what-is-good React Server Components best practices
  /what-is-good best AI agent frameworks 2025
  /what-is-good system design interview resources

Current setup:
  Active platforms: [read from default-platforms.md]
  Browser CLI: [detect opencli / bb-browser / neither]
  User preferences: [configured / not configured]

💡 Tip: Run /what-is-good-customize to add platforms, set language preferences, or create custom scoring rules.
```

Otherwise identify:
- **Topic**: what the user is looking for and why
- **Platforms**: if not specified, load [default-platforms.md](references/default-platforms.md) and use platforms listed under "Active"
- **Recency**: default to content from the last 18 months if not specified

### Step 2 — Load rules

1. Check [user-preferences.md](references/user-preferences.md) — if it has content, apply on top of all platform rules (user preferences take priority)
2. For each target platform, check if `references/platforms/[platform].md` exists:
   - Exists → load and follow those rules
   - Does not exist → use Default Quality Signals below

### Step 3 — Search and collect signals

For each platform:

1. **Do NOT read full content** — collect surface-level signals only (author stats, engagement numbers, date)
2. Read comments until you can confidently judge quality — typically 5-10 comments. Read more if top comments are bots or spam
3. Score the result

Collect enough results per platform for meaningful comparison before filtering.

### Step 4 — Score and rank

Score each result 0-10 using signals collected. Apply weights from platform file if it exists, otherwise use defaults below.

Each result MUST include:
- **Link** to the original content (full URL, clickable)
- Score and brief reasoning
- Which signals stood out
- Any red flags

Return count: follow user request if specified. Otherwise return enough to be useful — err on the side of more.

### Step 5 — Present

Show ranked list, then ask:

> "Does this look right? You can:
> (A) Accept and use these results
> (B) Adjust the search (different platforms, date range, etc.)
> (C) Customize this skill → `/what-is-good-customize`"

---

## Default Quality Signals

Used when no platform-specific file exists.

| Signal | Weight | What to look for |
|--------|--------|-----------------|
| Author credibility | 20% | Follower/subscriber count relative to platform norms |
| Engagement rate | 25% | Likes or upvotes / views — ratio > raw numbers |
| Recency | 20% | < 18 months for fast-moving tech topics |
| Comment volume | 10% | More comments = more community interest |
| Comment quality | 25% | See below |

### Comment quality

**High quality:** comments reference specific points, technical discussion or corrections, author responded, comments recommend follow-up resources.

**Low quality:** only "great post!" or emoji, comments say content is outdated/wrong, very few comments relative to views, comments disabled or locked.

### Red flags (automatic score penalty)

- Content > 2 years old for fast-moving topic
- Author < 1K followers claiming authority (without other signals)
- High views but very low like ratio
- Comments disabled

---

## Platform references

Detailed scoring rules for each supported platform:

- [YouTube](references/platforms/youtube.md) — like/view ratio, comment quality, channel credibility, bot detection
- [Reddit](references/platforms/reddit.md) — subreddit reputation, score x comment combo, post type ranking
- [GitHub](references/platforms/github.md) — last update, stars, forks, README quality, author identity
- [Google](references/platforms/google.md) — domain trust tiers, intent match, confidence caps (discovery only)

---

## Customize

When the user invokes `/what-is-good-customize` or asks to configure the skill:

### 1 — Show current config

Read config files and display:

```
What Is Good — current config

Active platforms: YouTube, Reddit, GitHub, Google
Custom rules: YouTube Y  Reddit Y  GitHub Y  Google Y

User preferences: not configured
```

### 2 — Ask what to change

### 3 — Edit the correct file

| Intent | File to edit |
|--------|-------------|
| Language, depth, format, recency, source preferences | [user-preferences.md](references/user-preferences.md) — fill in the relevant section |
| Add/remove a platform from default search | [default-platforms.md](references/default-platforms.md) — move to Active / Available / Unreliable |
| Add quality rules for a new platform | Create `references/platforms/[name].md` using the template below |

### New platform template

```markdown
# [Platform Name] Quality Rules

## Platform context
[Brief description of this platform's community and content type]

## Signals and weights
| Signal | Weight | How to collect |
|--------|--------|----------------|
| ... | ...% | ... |

## Comment quality rules
[What good vs bad comments look like on this platform]

## Red flags specific to this platform
[Things that are uniquely suspicious here]
```
