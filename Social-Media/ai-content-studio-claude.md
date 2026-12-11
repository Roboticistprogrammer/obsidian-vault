---
tags: [Social-Media, Content-Creation, Claude, Claude-Code, Repurposing, Automation, Short-Form, Content-Factory]
source: https://www.youtube.com/watch?v=lE6xYnwjTmE
channel: Ryan Lanyon
speaker: Ryan Lanyon
title: "How I Make a Month of Content With Claude"
length: ~9 min
---

# AI Content Studio: A Month of Content from 1 Hour of Filming

## Overview
Ryan built an **AI content studio** in Claude (Code / desktop) with skills that handle research, scripts, editing, trial reels, scheduling, and analytics. **The only thing he does is film, about 1 hour per week.**

**Results (November):** 100 posts across 4 platforms and 3 accounts. Instagram grew from ~400 to ~2.1K followers in 5 days. No editor or social media manager.

> [!quote] Why plain prompting fails
> Ask Claude for a script with only a topic and you get average output. It has no **audience, voice file, style, results database, or past decisions**. The system feeds every step that context, so the output sounds like *you*.

**Principles:**
- **You bring the ideas and the filming.** Keep ideas genuine. **Don't AI-generate the videos**; they look bad.
- **AI amplifies what's already yours.** It can't amplify something that isn't authentic or good to begin with.

## The Pipeline (8 stages)
| # | Stage | What happens | Tools |
|---|---|---|---|
| 1 | **Research** | Find what works in the niche: competitor and outlier scraping combined with *your own* historical post data | VidIQ, Amplify, Metricool, Instagram reel scraper, X scraper |
| 2 | **Ideas** | Generate, score, and pick the next batch (batch filming) | Claude |
| 3 | **Script** | AI drafts and **you fine-tune for your voice**. Write **4–7 hooks**, shortlist them, and caption | Claude |
| 4 | **Film** | ~1 hour/week, the only manual step | Camera/phone |
| 5 | **Edit** | Cut, caption, and style using your brand guide/templates | **Hyperframes** (free; alternatives: DaVinci Resolve, Higgsfield) |
| 6 | **Clip & review** | Fix small AI mistakes on a visual timeline. Native captions and titles | **Instagram Edits (Mac)**, controlled via MCP |
| 7 | **Trial reels + schedule** | 4–7 trial-reel variants per reel. Everything lands as **drafts** in the content calendar for review | Instagram Edits, **Metricool** |
| 8 | **Learn** | Feed results back: which styles, captions, hooks, and posting times worked and why | Metricool, VidIQ |

### Two editing tricks
- **Render a sample first.** Have Hyperframes edit ~10 seconds, approve the look, *then* render the whole video. This avoids burning tokens and time on full renders that miss what you had in mind.
- **Finish in a visual timeline.** A Hyperframes render is final, so cutting or restoring one word means re-rendering everything. Sending it to Instagram Edits lets you (or an editor) make small fixes by hand.

## Repurposing: One Filming Session → A Week of Posts
- **~6 Instagram reels per week**, each turned into **≥4 trial reels**
- Every reel is reposted as a **YouTube Short** and on **Facebook**
- **1 YouTube long-form video per week**, plus a weekly **newsletter**
- The script becomes a **carousel built by Claude in your own Figma file**, posted to Instagram and then LinkedIn
- Shorts are rewritten as **LinkedIn text posts** or animated graphics
- Optional: **lead magnets/guides** sent automatically through DM automation (ManyChat etc.)

## Demo Walkthrough
1. **`/ideate` command** in Claude Code. It pulls competitor outliers and your own outlier data, then **asks you prompting questions** ("What did you build this week?", "What contrarian takes do you have?").
2. You answer in a **voice memo** and add any ideas from the week.
3. Ideas land in a **Notion content hub pipeline**: Idea → Writing → Ready to film → Filmed → Editing → Scheduled → On hold → Published. You can filter by channel (newsletter, YouTube, LinkedIn, Instagram).
4. **Style learning:** Claude measures **reference reels** for length, cuts, pace, and look, then writes the style down. **Every note you give is saved as a rule**, so the system improves with use.
5. **Editing rules:** Claude transcribes the take, finds stumbles and retakes, and shows its keep/cut plan. It **only cuts at the end of a phrase** and **never builds a sentence you didn't say**.
6. **Feedback loop:** Claude reviews post and trial performance, and the results feed the next research brief. A **monthly PDF report** is generated.

## Your Remaining Job
1. Read the brief, then go for a walk.
2. Pick the ideas to film, and film them.
3. Give notes to the editor (Claude).
4. **Approve every post.** Nothing goes out without your review.

## Stack
- **Core:** Claude desktop/Code, Hyperframes, Instagram Edits (Mac), Metricool, Figma, Notion
- **Research:** VidIQ, Amplify (optional), Instagram reel scraper, X scraper
- **Plumbing:** Homebrew, Node.js, FFmpeg, **Cloudflare R2** (hosts videos so they can be pushed straight into Metricool)
- He shares a **starter kit** (scripts and folder structure) to point Claude Code or Codex at. It's linked in the video description.

## How to Start
**Don't build it all at once.** Start with **research**, then answer your idea-prompting questions (he mentions "five questions"). That step alone ends the blank-page problem and keeps ideas specific to you and your business.

## Key Takeaways
- **Context is the moat:** voice file, brand guide, reference reels, and a results database turn generic AI output into your output.
- **Human:** ideas, filming, final approval. **AI:** everything else.
- Cut wasted renders with **sample renders** and a **visual-timeline finish**.
- **One shoot, many formats:** reels → trials → Shorts → carousels → LinkedIn → newsletter.
- **Close the loop:** analytics feed the next batch's research.

## Related
- [[go-viral-at-scale-ugc-creators]]
- [[how-social-algorithms-work]]
