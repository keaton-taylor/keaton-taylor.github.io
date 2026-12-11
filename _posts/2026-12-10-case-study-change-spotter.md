---
layout: case-study
date: 2026-12-10 09:01:00 -0600
category: case_study
published: false  # hidden until visuals are ready; set to true to turn back on
company: Change.org
title: "Keeping the Quality Bar When AI Writes the UI"
summary: Built Spotter, an automated design quality gate for AI-generated UI, and a one-file-per-experiment workflow. Both spread to other teams without a launch.
permalink: /change-spotter.html
eyebrow: "Change.org · Design Systems & Practice"
lede: "Our squad moved fast, and more of our UI came from engineers and AI tools. I built the systems that kept that speed from turning into drift, and other teams picked them up on their own."
hero_image: /assets/images/change/spotter-hero.svg
hero_alt: "A Spotter report flagging issues on a generated screen"
role: Lead Product Designer
year: "Jun – Dec 2026"
team: "Me, with my PM and engineers as first users"
scope: "Design quality and workflow across the growth team"
responsibility: Tool design and build, Design system governance, Workflow design, Teaching and adoption
stats:
  - value: "37"
    label: "Automated accessibility and design system checks"
  - value: "3 inputs"
    label: "Checks code, design files and screenshots"
  - value: "2+ teams"
    label: "Adopted the tools beyond my squad"
tldr: "As engineers and AI tools produced more of our UI, quality varied and specs drifted from what shipped. I built Spotter, an automated quality gate against the design system, and co-created a one-file-per-experiment workflow. Both spread to other teams because they solved problems those teams already had."
---

## Context

In summer 2026 our squad started building its own experiments on one-week sprints. Engineers and AI coding tools were producing much of the UI, and quality started to vary from test to test. Some variants were off-system. Some failed basic accessibility. A designer reviewing every screen by hand would have become the bottleneck the new workflow was meant to remove.

There was a second problem. Tickets, designs and prototypes kept drifting apart. In a retro, the squad named design drift from the original ticket as its biggest bottleneck.

## My role

My manager offered me ownership of automated design evaluation, and I pitched and built what became Spotter. I co-created the experiment workflow with my PM.

- Designed and built Spotter, from the checks to how it reports.
- Added the naming conventions that keep the experiment workflow in sync.
- Shared both openly while they were rough, which is how other teams found them.
- Argued in a leadership check-in for engineers owning low-design-need work end to end, with Spotter as the safety net.

## Key insight

Automate the objective checks so people can spend their review time on judgment. Contrast ratios, token use and component choice have right answers. Whether a design tells the right story doesn't.

## Approach

### Spotter: an automated quality gate

Spotter checks AI-generated design output against the company design system, with 37 checks for accessibility and on-system use. It reads code, design files and screenshots, so it works wherever the UI was made. It runs in two modes:

- **Eval** gives a read-only verdict, for reviewing a test variant or a production change.
- **Helper** applies the fixes it can, then reports what's left for a person to decide.

{% include figure.html src="/assets/images/change/spotter-modes.svg" alt="Diagram of Spotter's Eval and Helper modes" caption="Eval gives a verdict. Helper fixes what it can, then reports the rest." %}

### Share it early

I posted the work-in-progress board, open questions included, to the wider design team instead of waiting for a polished launch. That openness is what let another team pick it up and extend it.

### experiment.md: one source of truth per test

With my PM, I built a set of skills that make one file the spine of every experiment: the hypothesis, metrics, variants, prototype link and engineering handoff. I added the conventions that keep files, tickets and designs in step: a Revision (R1, R2) is a round of a test, and a Version (V1, V2) is an arm within it. When a test changes, the file changes first.

{% include figure.html src="/assets/images/change/spotter-experiment-md.svg" alt="Anatomy of an experiment.md file" caption="Anatomy of an experiment.md file." %}

## Outcomes

- **The growth team ran on Spotter**, and my manager called it a step toward raising quality across all teams.
- **Another product team** adopted Spotter, and one of its engineers extended it.
- **A sister squad** copied the shared-repo workflow, saying it fixed a pain point.
- **Every test** on our squad started from a written hypothesis and a single spec file.

## Reflection

**Tools spread when they fix someone else's pain.** Neither of these had a launch. Other teams found them because they solved problems they already had.

**A design system is meant to be used without a designer.** Spotter is what makes it safe for engineers to own simple UI work end to end.

**What I'd do differently:** plan the teaching from the start. Both of my manager's follow-up asks were about spreading the practice, and I'd build that into the rollout next time instead of after it.
