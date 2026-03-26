# GitHub Quality Rules

## Platform context

GitHub is the primary platform for evaluating **tools, libraries, and codebases**. Raw star count is a vanity metric — what matters is **recent activity, community health, and real-world adoption signals**. A repo with 500 stars and active weekly commits often beats one with 10K stars and no activity in 2 years.

## Signals and weights

| Signal | Weight | How to collect |
|--------|--------|----------------|
| Last update date | 30% | `updated_at` from API — proxy for active maintenance |
| Star count | 20% | Raw star count, contextualized by repo type and age |
| Fork count | 20% | High forks = people are using and building on it |
| README quality | 20% | See README rules below — empty README is a hard penalty |
| Description + link | 10% | See link scoring below |

**Bonus signals (add points, never subtract for absence):**
- Author is a known official org (openai/, anthropics/, microsoft/, langchain-ai/, google-deepmind/ etc.) → significant bonus
- Description contains a link → see link scoring below

## Evaluating last update date

**Healthy:**
- Updated within last 30 days for an active tool or framework
- Updated within last 6 months for a course/tutorial repo

**Caution:**
- Last update > 6 months ago for a framework or SDK
- Last update > 2 years ago for any fast-moving AI topic

**OK to be old:**
- Educational snapshots (course companion repos that are "done")
- Stable utility libraries with no open issues

## Author identity (bonus only)

Individual authors publish high-quality repos all the time — being an individual is never a penalty.

| Author type | Effect |
|-------------|--------|
| Known official org (openai/, anthropics/, microsoft/, etc.) | Big bonus — quality backed by org reputation |
| Known individual with established presence (linked website, other popular repos) | Moderate bonus |

## Link in description (bonus only, tiered)

Having a link in the repo description signals the author put extra effort in. No link is not a penalty.

**How to evaluate:**
1. Check if description contains a link
2. If yes → click through and assess the destination

| Link destination | Effect |
|-----------------|--------|
| Official course platform (deeplearning.ai, coursera, fast.ai, etc.) | Large bonus — quality backed by platform |
| Major company / official docs site | Large bonus |
| Active personal website or blog with substantial content | Small bonus |

## README quality signals

**Hard penalty — README with no real content:**
- Only has the auto-generated GitHub template with no actual content filled in
- No description of what the project does
- No examples, no usage instructions

This is a strong negative signal regardless of star count.

**Good README has:**
- Clear one-paragraph description of what it does
- Code examples or usage instructions
- Link to documentation or further reading


## Red flags specific to GitHub

- Repo is a fork of another project with minimal changes
- "Awesome-X" list repos — useful for discovery but don't count as quality content themselves
- Issues are disabled or all discussions are closed

## How to collect data

**Via bb-browser adapter (requires GitHub tab open and logged in):**
```
bb-browser site github/repo "[owner/repo]"
```
Returns: stars, forks, description, updated_at, open_issues_count, language.

**Via GitHub public API (no login required):**
```
curl https://api.github.com/repos/[owner/repo]
```
Same data, faster, no browser needed. Use this as the default for bulk repo lookups.

**To find repos:** Use `bb-browser site google/search "site:github.com [topic]"` — GitHub's own search adapter does not exist in bb-browser.
