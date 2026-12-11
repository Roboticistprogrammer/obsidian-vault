---
tags: [Hardware, CAD, Text-to-CAD, Robotics, MCP, Claude-Code, Codex, Open-Source, Code-as-Everything]
source: https://youtu.be/ajzFkkiyLMM
channel: Canonical Ubuntu
speaker: Jake (creator of Text-to-CAD)
title: "Text to CAD: How I designed a robot with LLMs and open source tools"
length: ~28 min
---

# Text-to-CAD: Designing a Robot with LLMs and Open-Source Tools

## Overview
**Text-to-CAD** is an open-source **local MCP plus a set of skills** for **Claude Code / Codex**. You prompt for a physical product (3D-printed or sheet-metal), and the agent **writes code that generates the CAD files**.
- Open-sourced ~6 months before the talk: **~26K GitHub stars, ~500K downloads**.
- **Users:** mainly 3D-printing hobbyists and small companies without mechanical-engineering backgrounds.

### Origin story
- Jake has a software background (WhatsApp, then co-founded an options-exchange fintech) and studied mechatronics in Australia. He wanted to get back into robotics.
- Inspired by the **SO-101**, an open-source 3D-printed arm (~$100 bill of materials, cheap servos), he set out to build a **sturdier sheet-metal version**.
- **Onshape** was hard after 10 years away from CAD. The tools are powerful, but **designing 3D on a 2D screen needs a huge toolset**.
- He turned to Codex. Models then were weak at **spatial reasoning**, so he painstakingly built the arm with open-source CAD kernels and scripting. **That toolchain became Text-to-CAD.**

## What Text-to-CAD Is
1. **Skills library**: Markdown files teaching the agent tools outside its training knowledge.
2. **CAD package (Python)**: wraps **build123d** (a feature-scripting language) on top of **OpenCascade** (an open-source kernel). It's less powerful than proprietary **Parasolid**, but fine for simple parts and 3D printing.
   - **The key contribution is speed.** Kernels are slow, and rebuilding plus exporting a STEP file took **~2 minutes per edit** even for the arm. It **keeps geometry in memory ("warm")** so edits update fast.
3. **MCP App**: a newer protocol on top of MCP that puts **custom UIs inside Codex / Claude Code**. Chat on the left, live CAD viewer on the right.

### Viewer editing tools (design is subjective, so feedback is key)
- **Topology selection**: click a part, face, or edge to get a **unique ID**, then paste it in a prompt ("move this hole right, make it 2x bigger"). The agent **expands the topology** around that ID to understand the context.
- **Sketch annotations**: built on **Excalidraw**. It locks the 3D perspective, lets you draw on top, and attaches the result as an image to context. **For when language isn't enough.**

## The CAD Loop
```
Prompt → agent writes build123d Python (saved to disk)
      → snapshot render → agent reviews image ("does this match the request?")
      → geometric checks (e.g. specified measurements)
      → self-feedback / user feedback → iterate
```
Two capabilities matter most as models scale:
- **Snapshotting**: fast visual feedback on what was built.
- **Provenance**: map a **face or edge back to the exact line of code** that created it. Essential for codebases of tens of thousands of lines.

## Failure Modes (especially ~6 months ago)
- **Poor prompt adherence and intuition**: a "sheet-metal bracket" came out as an unmanufacturable multi-layer mess.
- **Compounding failures** on multi-part designs. His **benchmark** is a full robot-arm spec he gives each new model to design end to end in one go, and **none has succeeded yet**.
- **Export hallucinations**: wrong DXF exports and tolerances meant **holes came back stretched** after a week's wait for SendCutSend parts.

### The paradox: in vs out of distribution
- **Fable 5.1 one-shot a complex car-engine concept** in ~2 days, because engines are well represented in training data and vision encoders.
- **Novel sheet-metal robot brackets fail**, even with **Opus 5.5** (better, but still not a real arm). They're **out of distribution** for both the language model and the vision encoder, and the review snapshots look "alien" to the model.

### Models are improving fast
- New CAD evals drove the gains: Will Patrick's "teaching LLMs to solid model", and Michael Rabinovich's (Hugging Face) technical-drawing-to-part benchmark with **volumetric comparison**.
- **Astra** (~1–2 months before the talk) was a big step. **Fable 5.2** and **Opus 5.5** closed the gap on **understanding renders of their own output**.
- One-shot **tendon-driven robot hand** concept: hard because of deformable parts and few public examples.
- **Most impressive:** the arm **shook when stopping**. Astra ran a **modal (vibration) analysis** and suggested **adding a collar to the shoulder bracket**, a counterintuitive change (open a closed gap, then add a collar) that stabilized it.

## Beyond CAD: "Everything Is Code"
- **FEA** via **CalculiX** (open source), with results fed back into the model code.
- **Engineering drawings and tolerances**: labeling for machine shops can take as long as the CAD itself, so agents doing it is high value.
- **Fabrication-aware skills**: SendCutSend provided **LLM-friendly specs**, so every edit is checked (bend too close to a hole, wrong thickness…).
- **3D printing** is the biggest use case. *Anecdote:* he designed a camera mount **on his phone at the gym**, started the print remotely, and found it on the build plate when he got back.
- **Robot software**: the control stack (inverse kinematics, path planning) was written by Claude in ~30 minutes. It took him a semester at university.

### Why code-as-CAD wins
- **Compression and version control for free**: commit code, not heavy 3D files. The examples directory is **~10 GB of models from <3 MB of code**. SolidWorks' built-in versioning is clunky by comparison, and Git is far better.
- **Build pipelines and verifiable requirements**: parametric CAD → **URDF** (robot description of joints and ranges) → IK/path planning → end-effector control. Ask "if I cut shoulder range by 20° each side, how many dead spots?" and the answer propagates back to the parametric model.

## Hot Takes (where it's going)
1. **The Midjourney model for hardware**: engineers write detailed requirements, launch **hundreds to thousands of agents in parallel** on spec variants, then a human reviews, mixes, and matches. It would hugely lower the barrier to hardware, but it's still expensive.
2. **The "bitter lesson" for 3D is code.** Jonathan Barron (Google) argues input → output beats input → intermediate → output (e.g. video straight to pixels). Precision rules out diffusion-style approaches for CAD, which is why code-as-CAD emerged. Jake's take: **everything becomes code**, meaning code-as-model, code-as-image, code-as-video (e.g. a Python script generating Blender video), and **code-as-action** for robots. Editing code beats regenerating artifacts.
3. **Implicit modeling as the native 3D language for agents.**
   - **Explicit / B-rep** (STEP, meshes) defines every face and vertex. It's human-oriented and needs heavy kernels.
   - **Implicit**, e.g. **signed distance functions (SDFs)**: shapes defined by math primitives and composition. Fewer lines, and it suits agents that are strong at code and math. It's unpopular today because B-reps work and tools are built around them, and math is less intuitive for people.
   - **There's no good open-source implicit CAD kernel yet**, which is a big open-source opportunity.

## Q&A
- **Structured error messages from kernels?** OpenCascade's errors are weaker than Parasolid's, but should improve fast as agents and agent users contribute to open source.
- **Multi-LLM quality control?** He used a **"gauntlet loop"**: blind critic sub-agents with **fresh context** and different criteria (aesthetics, mechanics). That's how he one-shot big models. Now **agents are good enough to self-verify** when needed.
- **Getting involved:** the repo welcomes contributors. It's "still a toy" with lots missing for real products.
- **How many arms?** On the **6th iteration**. Each sheet-metal batch takes ~a week to arrive.

## Key Takeaways
- **CAD as code** lets coding agents do hardware design, and gives you Git, pipelines, and verifiable requirements for free.
- The agent loop needs **fast snapshots** and **topology-to-code provenance**, plus **UI feedback** (selection and sketching) because design is subjective.
- Models excel **in distribution** (engines) and struggle with **novel parts**, though recent models are closing the gap, even doing modal analysis.
- Integrate **simulation (FEA)**, **drawings/tolerances**, and **fabricator specs** as skills.
- Future: **massively parallel design exploration**, **everything-as-code**, and **implicit (SDF) kernels** built for agents.

## Related
- [[agent-orchestration-patterns]]
- [[formal-verification-coding-agents]]
- [[Claude-Code-Mods]]
