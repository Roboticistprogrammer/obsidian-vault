---
tags: [Social-Media, UGC, Creator-Program, Growth, Viral, Claude, AI-Workflows, Content-Factory]
source: https://www.youtube.com/watch?v=_EoL9DN3Bx8
channel: Greg Isenberg (The Startup Ideas Podcast)
speaker: Victor Gao (Composio), hosted by Greg Isenberg
title: "How to go viral (without getting lucky)"
length: ~48 min
---

# How to Go Viral at Scale (Without Getting Lucky)

## Overview
Victor Gao runs short-form and UGC (user-generated content) growth at **Composio**. In 6 months his program produced **350M+ organic views, 1M+ new users, and 10x daily signups**. Companies that win at content understand two things:
1. **The theory**: what content is worth making and how to make it win.
2. **The systems**: creator programs, and the AI workflows that tie them together.

> [!quote] Core thesis
> "Going viral is supply and demand."

## Theory: Social Media as an Economy
- **Demand** = viewers. **Supply** = creators and companies.
- On a supply/demand graph, x is the number of videos in the market and y is views per video. The **equilibrium** is the average views you can expect in that market.
- **Niches are industries; formats are markets.** "AI" is a niche. AI tutorials, AI news, and AI launches are formats. **Real competition happens within a format**: tutorials compete with tutorials.
- **Breadth:** target a little **broader than your ICP** (ideal customer profile) to catch adjacent buyers. Too broad gives low-quality viewers. Too narrow caps virality.

### Find the arbitrage: high demand, low supply
- **Spot outliers**: videos with **high views relative to the creator's follower count**.
  - 1M views from a 10M-follower account means the *audience* drove it.
  - 1M views from a 1K-follower account means the *video/format* drove it. That's an outlier.
- Look for formats where **small accounts keep breaking out**.
- **Formats decay.** Once a format pumps, everyone copies it: supply rises, demand fades, and the arbitrage closes. **Speed wins**, and AI helps because it can watch more videos than you.

## Three Ways to Win a Format
### 1. Supply the best videos
- "Best" ≠ highest production. It's **whatever your audience prefers**: human, low-edit, fun, polished.
- *Example:* an AI sports SaaS found an outlier basketball-challenge channel (~100K subs, millions of views) with poor quality. They **copied the format and made it better** (quality, topics, visuals). The first 10 YouTube videos got **70M+ views**, the first one **15M+**, and the channel was monetized from the first video.

### 2. Take a proven format to a new niche
- Past success proves the format's fundamentals. You just have to execute well in your context.
- *Example:* MrBeast's "$1 vs $10,000 cake" (~200M views) became **"$1 vs $1M engineer"**: a $1 engineer with AI vs a hand-coding "million-dollar" engineer. It got **2.6M+ views on Instagram and 1M+ on TikTok, on brand-new accounts**.
- Greg's point: move a proven format from a **low-LTV space** (kids, chocolate bars) to a **high-LTV space** (B2B AI). LTV = lifetime value of a customer.

### 3. Dominate through scale (creators)
- **Hit-rate math:** one great creator at a 90% hit rate gives 0.9 hits per format. **100 creators at 10% give 10 hits, about 11x more.**
- *Example:* the "Claude just killed YouTube" format, found through the outlier finder. Victor wrote the script, provided references **and ready-made overlays**, and sent it to creators. Dozens posted, and several passed 100K views.

## The Three Claude Workflows (via Composio MCP)
Everything runs in **Claude plus Composio**, a single MCP connection to 2,000+ apps. The apps he uses are **Bloss** (creator/UGC tracking), **PostHog** (signups, activation), **Google Sheets** (creator lists), and **pay-per-call scraping tools** for Instagram and TikTok. Composio is agent-agnostic, so the same connections work in other agents.

### Workflow 1: Outlier Finder (weekly, ~$0.10/run)
1. Watchlist of **~30 creators under 50K followers** in the niche (tech / AI / productivity), kept in a Sheet.
2. Scrape every reel each creator posted that week.
3. Score each reel's **views relative to that creator's median**.
4. Explain **why it worked**, and rate its **fit out of 10** for the brand, with execution notes. You must give context on your product and angles.
5. The human picks formats, scripts them, tests them, then sends them to creators.
- **Monthly audit**: Claude finds new creators to watch and drops inactive, irrelevant, or too-large ones.
- Why not VidIQ? He still uses it for YouTube long-form. A custom agent workflow is **more customizable with fewer limits**.

### Workflow 2: AI Video Editor (Claude skill per editing style)
- **Talking-head shorts editor**: takes a ~1 min phone recording, transcribes it, paces it, cuts dead space, and adds visuals, text, captions, and SFX. Output is a **split-screen explainer** with graphics on top.
- **Outputs four files:** full edit with captions, full edit without captions, top visuals with SFX, top visuals with no audio. This lets you use native platform captions or hand the overlay to other creators.
- **Taste rules written into the skill:**
  - Strong visual hook in the first 2 seconds
  - One idea per scene
  - Recreate real UIs when showing products
  - Never fake stats
  - No random heavy glow (it looks too AI)
  - No background music by default
- Iterate by prompting ("use the real logos", "remove dead space"). **Attaching reference videos** works best, and you can feed it brand guidelines.
- Greg: in a **content factory**, compare models (Fable 5.2, Opus 5.5, Grok…) per content style and keep the best.

### Workflow 3: Daily Growth Dashboard
- Every morning Claude pulls **Bloss** (views, engagement, posts) and **PostHog** (signups, activation). It builds a dashboard for yesterday, 7 days, and 30 days: views, videos posted, creators active, views↔signups correlation, signups/day, activation, platform split, creators named in the signup survey, and format-level insights.
- **Why:** organic attribution is close to impossible (no click tracking; people type the URL later). So you **read correlations** and decide.

| Signal | Action |
|---|---|
| Views ↑, signups flat | Find which content is producing "empty views" |
| Creator keeps being named in signup survey | Incentivize them to post more |
| Fewer creators posting | Check who's inactive |
| One platform dropping | Check posting volume on that platform |
| New format being tested | Watch signups over the next few days |

## Composio's Creator Program
- **Recruits inexperienced creators**, often doing their first brand deal. The team supplies formats, scripts, and overlays, so creators only need to **film clearly and talk confidently**. This is far cheaper than influencer deals with similar results.
- **Sourcing:** AI-assisted Instagram outreach to small, on-niche creators, plus **paid referral bonuses**. Creators know other creators, and referrals become the main channel once there's a base.
- **Dedicated new accounts** on Instagram, TikTok, and Facebook, posting only about Composio. Handles look like "<name>hacks".
  - Why: **1–3 posts/day** about one company feels natural only on a dedicated page. It doesn't clash with the creator's existing audience, and it gives control over custom links and the account's look.
  - **Creators own the accounts.**
- **Pay:** $30 base per video, plus performance bonuses up to **$2,500** for million-view videos.
- **Stats (6 months):** 350M views, 20,000+ videos, 100+ creators, **~$1 CPM** (cost per 1,000 views).
- **Paid ads:** they're experimenting with boosting winners on Meta. Conversion and attribution are better, but it costs far more per signup than organic.
- **Organic halo:** enough volume makes *unpaid* creators start posting about the product (100K–1M+ view videos), which compounds.

## Views ≠ Success
- **Not all views are equal.** A MrBeast-level audience has low LTV, while a B2B audience has high LTV.
- Trade-off curve: **Reach** (how many see it) vs **Depth** (how much each viewer is affected). Good content sits near the edge of the curve. Hitting both is a unicorn, so **choose what to optimize for**: awareness or conversions/meetings.
- **Before making any content, ask:**
  1. Who are you trying to reach?
  2. What are you trying to get them to do?
  3. How will you measure success?

## The Overall System
```
AI finds formats (outlier finder)
   → Scripts sent to creators via Discord
   → Creators film (often using AI editing)
   → Videos tracked in Bloss
   → Claude growth dashboard (Bloss + PostHog)
   → Double down on winners, kill losers ↺
```
> [!important] Division of labor
> **Creators make the videos; agents run everything around them.**

**Results:** signup rate **10x** in a few months. **~60% of attributed signups come from creators.** Almost all of it is organic.

## Caveat
At 100+ creators, **operations dominate**: managing creators, answering questions, payouts. Expect to spend more time on ops than on content strategy. Still, content is "the best growth channel in the world" for almost any company.

## Key Takeaways
- Treat virality as **supply and demand**. Look for **outlier formats** where small accounts break out, and move fast before the window closes.
- Win a format by **making it better**, **moving it to a new niche** (ideally low-LTV → high-LTV), or **scaling it through many creators**.
- **Hit rate × volume beats individual brilliance.**
- Automate scouting, editing, and analytics with Claude skills plus integrations. Humans pick formats and write scripts.
- Optimize for **business metrics** (signups, activation), not views.

## Related
- [[how-social-algorithms-work]]
- [[software-factory]]
- [[ai-content-studio-claude]]
