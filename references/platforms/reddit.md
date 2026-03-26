# Reddit Quality Rules

## Platform context

Reddit is the best platform for **community opinion, real-world experience, and peer recommendations**. Unlike YouTube, content here is discussion-first. The subreddit matters as much as the post itself — the same question asked in r/learnmachinelearning vs r/MachineLearning gets very different quality responses.

## Signals and weights

| Signal | Weight | How to collect |
|--------|--------|----------------|
| Subreddit reputation | 25% | See trusted subreddits list below — subreddit is a weight multiplier, not just a filter |
| Score × comment count combo | 25% | See combo scoring guide below |
| Comment depth and quality | 30% | Read top 3 comments + their replies |
| Post type | 10% | See post type ranking below |
| Recency | 10% | < 2 years for tech posts. Timeless discussions can be older |

## Score × comment count combo

Reddit score (upvotes minus downvotes) alone is not enough. Always read score and comment count together:

| Combo | Meaning | Action |
|-------|---------|--------|
| High score + many comments | Community both validates AND engages — best signal | Prioritize |
| High score + few comments | People agree but have nothing to add — content may be shallow | Use with caution |
| Low score + many comments | Controversial or nuanced — topic has depth, no consensus yet | Read comments to judge |
| Low score + few comments | Community ignored it | Skip |

**Reference thresholds** (context-dependent by subreddit size):
- r/MachineLearning: score > 100 = notable, > 500 = significant
- r/AI_Agents, r/LocalLLaMA: score > 50 = solid, > 200 = strong
- r/learnmachinelearning: score > 30 = solid

## Post type ranking

Posts are not equal. Rank them in this order when scores are similar:

1. **Experience/battle-tested** ("I spent 8 months...", "Here's what I learned after...") — real firsthand knowledge, hardest to fake
2. **Question threads with rich answers** ("How do you learn agents?") — value is in the comments, not the post itself
3. **Curated resource lists** ("Here's a roadmap", "Best resources for...") — useful as index, but verify the resources independently
4. **News/announcements** — low learning value, high recency value
5. **Self-promotion** ("I built X, check it out") — skip unless score + comments are both very high

## Trusted subreddits by category

**AI / ML:**
- r/MachineLearning (research-grade, high bar)
- r/LocalLLaMA (practical LLM use)
- r/learnmachinelearning (beginner-friendly but monitored)

**Software Engineering:**
- r/programming
- r/softwarearchitecture
- r/ExperiencedDevs (senior perspective)

**Web / Frontend:**
- r/webdev
- r/reactjs
- r/javascript

**Be skeptical of:**
- Very large general subreddits for technical topics (r/technology, r/artificial)
- Subreddits with < 10K members for niche topics (too small to filter quality)

## Comment quality rules

**High quality signals:**
- Top comment is long, structured, and cites specific experience ("we ran into this at work...")
- Multiple replies building on the top comment
- Commenters disagree productively (shows the topic has depth)
- Links to papers, repos, or official docs in comments
- Moderator or domain-expert flairs on top commenter

**Low quality signals:**
- Top comment is a one-liner joke with no substance
- Nobody is engaging with the post beyond upvoting
- Comments are mostly beginner-level and don't address the actual question
- Post has many upvotes but < 10 comments (people upvoted without engaging)

## Red flags specific to Reddit

- Post is from a company/product account (check post history)
- All top comments are positive with no critique — Reddit usually has at least one skeptic
- Post has been removed or heavily downvoted in comments
- The subreddit has "no self-promotion" warnings in the sidebar and the post looks like promo

## bb-browser commands to use

```
# Search Reddit for a topic
reddit search "[topic]"

# Get top posts from a specific subreddit
reddit subreddit "[subreddit-name]"

# Get comments for a specific post
reddit comments "[post-id]"

# Get post details
reddit post "[post-id]"
```
