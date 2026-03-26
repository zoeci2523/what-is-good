# YouTube Quality Rules

## Platform context

YouTube is the primary platform for long-form tech tutorials, conference talks, and course-style content. Quality varies enormously. The key insight: **engagement ratio and comment depth tell you more than view count alone**. A 50K-view video with deep comments often beats a 2M-view video with shallow ones.

## Signals and weights

| Signal | Weight | How to collect |
|--------|--------|----------------|
| Like/view ratio | 25% | likes ÷ views. Good tech content: > 4%. Excellent: > 8% |
| Comment quality | 30% | Read top 5 pinned/top comments (see guide below) |
| Channel subscriber count | 15% | > 50K = established. > 500K = major channel. Context matters — a 10K-sub niche channel can outperform a 1M generalist |
| Recency | 20% | < 12 months preferred for frameworks/tools. < 3 years ok for fundamentals |
| Video description quality | 10% | Has timestamps? Links to resources? = creator put effort in |

## Comment quality rules

**Read the top 5 comments. Look for:**

High quality:
- Comments that quote or reference a specific timestamp ("at 12:30 you said X, but...")
- Technical follow-up questions that got answered by the creator or community
- Comments recommending related resources or follow-up videos
- Someone saying "I've used this in production and..."

Low quality:
- "Great video!" × 10 with nothing else
- Generic praise with no specifics
- Comments asking basic questions that suggest viewers didn't understand the content

Red flags:
- Multiple comments saying "this is outdated" or "this doesn't work anymore"
- Creator has not responded to any comments (signals low engagement)
- Comments disabled or heavily filtered

## Channel credibility signals

- Channel focuses on one area (system design, ML, web dev) = more trustworthy than generalist
- Videos have consistent production quality (not a requirement, but a signal)

## Red flags specific to YouTube

- View count is very high but comment count is suspiciously low (could be ad-promoted)
- Video title uses excessive clickbait ("I learned X in 24 hours and got hired at FAANG")
- No timestamps in a video > 20 minutes
- Comment section shows mostly bot-like accounts praising the video

## Bot comment detection (learned from real examples)

Coordinated spam campaigns target popular AI/tech videos. Pattern to watch for:

**Hard signal — almost certainly bots:**
- Multiple top comments (2+) mention the same product/tool by name, in otherwise unrelated conversation
- Those comments have abnormally high likes (1000+) compared to typical comment likes on that video
- The product mentioned is not what the video is about (e.g., "Pneumatic Workflow" appearing in AI agent tutorials)
- Same product appears in top comments across multiple unrelated videos in the same search results

**What to do when detected:**
- Mark the video's comment quality signal as **invalid** — do not use comments to judge this video
- Fall back to: view count, like/view ratio, channel reputation, and recency only
- Still recommend the video if other signals are strong, but flag: "comment section polluted by spam bots"

**Real example (March 2025):** "Pneumatic Workflow" spam appeared in top comments of multiple popular AI agent videos simultaneously, with likes in the thousands. The videos themselves (Tech With Tim, Liam Ottley) were legitimate, but comment quality signals were rendered useless.

## bb-browser commands to use

```
# Search for videos on a topic
youtube search "[topic]"

# Get video details including like count, view count, comment count
youtube video "[video-id]"

# Get top comments for a video
youtube comments "[video-id]"

# Get channel info (subscriber count, video count)
youtube channel "[channel-id]"
```
