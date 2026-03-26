# Google Search Quality Rules

## Platform context

Google Search returns a ranked list of URLs with title, source domain, date, and a short snippet. There are no engagement signals (no likes, views, comments, or upvotes). You do **not** click into the content — evaluation is based entirely on what is visible in the search result itself.

**Role in this skill:** Google is a discovery tool, not a scoring platform. Use it to surface content that may not exist on the other platforms being searched. Apply lightweight filtering on the results, then route any discovered URLs to the appropriate platform for deeper evaluation if possible (e.g., a YouTube link found via Google should be evaluated under YouTube rules).

## Signals and weights

| Signal | Weight | How to collect |
|--------|--------|----------------|
| Intent match | 40% | Does the title + snippet actually address what the user asked for — not just mention the keywords? |
| Source domain | 40% | Is the domain recognizable as a quality source for this topic? |
| Recency | 20% | Is the content recent enough for the topic type? |

## Intent match

Google's relevance ranking ensures the keywords appear, but it does not filter for content type. Check that the result matches **what the user actually wants**, not just what they typed.

**Good match:** Title and snippet clearly indicate the content directly addresses the user's request.

**Poor match (filter out):**
- Job postings that mention the topic as a skill requirement
- Product landing pages that use the keywords but don't address the topic substantively
- News articles that reference the topic but aren't about it
- Content in a clearly wrong language (unless the user asked for multilingual)

## Source domain tiers

| Tier | Examples | Treatment |
|------|----------|-----------|
| Official documentation | docs.anthropic.com, pytorch.org, platform-specific official sites | High trust — score boost |
| Known company tech blogs | netflixtechblog.com, engineering.fb.com, martinfowler.com | High trust — score boost |
| Known platforms | github.com, arxiv.org, stackoverflow.com | Platform rules apply if adapter exists; otherwise moderate trust |
| General publishing platforms | medium.com, substack.com, dev.to | Mixed quality — author unknown, treat as low-moderate trust |
| Unknown personal domains | blog.xyz.io, personal GitHub pages | Low trust — mark as "source unverified" |
| Known low-quality domains | Content farms, SEO aggregators, listicle mills | Filter out |

## Recency

Same as default: prefer < 18 months for fast-moving topics. Fundamentals and foundational concepts are more tolerant of older dates.

If no date is shown in the search result, note it — undated content from unknown sources is a mild red flag.

## Score cap

Because engagement signals are unavailable, confidence is structurally limited:

- Unknown domain + no date → max 5/10
- Known publishing platform (Medium, Substack) → max 6/10
- Known tech blog or recognized author → max 7.5/10
- Official documentation or authoritative org → max 9/10

## How to present Google results

Always note that engagement signals are unavailable:

> "Found via Google — no engagement data available. Quality assessed from title, snippet, and source domain only."

## Red flags

- Title is pure clickbait with no substance in the snippet
- Snippet is generic marketing copy ("Learn everything about X in one place!")
- Domain is a content aggregator republishing others' work without attribution
- Result has no date on a topic where recency matters

## bb-browser commands to use

```
# General search
bb-browser site google/search "[topic]"

# Search within a specific site
bb-browser site google/search "site:github.com [topic]"
bb-browser site google/search "site:arxiv.org [topic]"

# Search for a specific content type
bb-browser site google/search "[topic] tutorial"
bb-browser site google/search "[topic] case study"
```
