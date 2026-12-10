---
layout: case-study
date: 2022-09-05 16:16:01 -0600
category: case_study
company: Discord
title: "Launching Casual Games in a Place Nobody Asked for Them (Yet)"
summary: Integrated casual games into Discord's voice features, boosting engagement and revenue. Overcame platform constraints to launch Activities, paving the way for partner games.
permalink: /discord-activities.html
eyebrow: "Discord · Activities"
lede: "We brought synchronous, casual games to Discord's voice platform, unlocking new revenue, reactivating voice channels and planting the seeds for a developer ecosystem."
hero_image: /assets/images/discord/Macbook.webp
hero_alt: "Discord Activities running on desktop"
role: Product Designer
year: "2021 onward"
team: "2 PMs, 4 engineers"
scope: "Voice and video surfaces, desktop, global launch"
responsibility: Customer interviews, UX research and data, Spec creation, Design prioritization and strategy, Cross-functional alignment
stats:
  - value: "2×"
    label: "MRR growth vs. forecast during the beta"
  - value: "30%+"
    label: "Week-one retention on servers using Activities"
  - value: "35%"
    label: "Activation in the alpha, against a 20% goal"
tldr: "After Discord acquired our team from Backyard, we had to fit casual games into a platform built for voice and chat, with no real estate and little appetite for complexity. I led the UX from concept through global launch. We phased the rollout to prove engagement, then willingness to pay, and doubled forecast MRR."
---

## Context

In 2021, the team from Ubiquity6/Backyard scaled our pandemic social gaming product from alpha to over 1 million monthly active users in just over eight months. Soon after, Discord acquired us, and we were tasked with bringing our casual games into the platform.

Discord's infrastructure was built for synchronous voice and chat. We saw an opportunity to deepen engagement by layering in lightweight games, but there was no real estate for them, few shared UI patterns and no appetite for complexity. The solution had to feel like Discord: fast, social and invisible until it mattered.

## My role

As the lead designer on the project, I drove the UX from first concept through global launch: research synthesis, interaction design, monetization UI and stakeholder alignment across two PMs and four engineers.

- Framed the hypotheses the rollout was built to test.
- Designed the entry points, the Activity Shelf and the Mini Shelf.
- Partnered with PMs and engineering on the shift from server-based to user-based access, rethinking flows, tooltips and modals.

## Key insight

Research and our Backyard history pointed the same way: people play when it's easy. Users were more likely to play when games were native, games launched from voice calls performed 2–3× better, and monetization worked best when access was social.

Users didn't want games in Discord. They wanted reasons to stay in Discord longer. Games were a means to connection.

## Approach

### Framing the hypotheses

- Activities would increase engagement with voice features.
- Activities could drive paid subscriptions through Boosting or Nitro.
- First-party games would unlock a broader developer ecosystem.

### Working within constraints

- **Platform mismatch:** Discord's infrastructure wasn't designed for real-time multiplayer games.
- **Visual real estate:** Activities had to live in existing controls without overwhelming people.
- **Executive pushback:** We were steered away from changing the chat interface, so voice became our entry point.

### Phase 1: baseline engagement (alpha)

We launched a test bundle to 15% of servers with fewer than 100 members, with entry points in the voice and video controls. Activation reached 35%, well past our 20% goal.

{% include figure.html src="/assets/images/discord/01.webp" alt="Activities launcher in the voice controls" caption="The Activities launcher embedded in the voice and video controls." %}

### Phase 2: willingness to pay (beta)

Next we tested monetization by bundling Activities into server-level Boosts, with a paid menu and a rotating free game. Visuals stayed in Discord's design system, with new patterns for upsell and value communication. The result was a low six-figure MRR gain and a 12% lift in Level 1 server boosting.

{% include figure.html src="/assets/images/discord/BoostGate.webp" alt="Boost-gated activity menu" caption="The Boost-gated activity menu with its upsell prompt." %}

### Evolution and launch

Over the following months I led design for the Activity Shelf, a full surface for discovery, promotions and rotation; the Mini Shelf, a lightweight launcher with recommendations; and voice upsells that reclaimed empty states for contextual nudges.

{% include figure.html src="/assets/images/discord/shelfDetail.gif" alt="Animated Activity Shelf and Mini Shelf" caption="The Activity Shelf and Mini Shelf as shipped." %}

Later, we moved from server-based Boosting to individual Nitro access. I worked with PMs and engineers to make that switch seamless and predictable for people already playing.

{% include figure.html src="/assets/images/discord/ServerToUser.png" alt="Server gating through Boosting on the left, user gating through Nitro on the right" caption="From server gating via Boosting to user gating via Nitro." %}

## Outcomes

- **2×** MRR growth against forecast.
- **30%+** week-one retention on servers using Activities.
- **12%+** lift in boosting during the beta.
- **No negative impact** on core metrics at launch.
- **Press:** TechRadar called Activities [one of Discord's most ingenious additions](https://www.techradar.com/features/discord-activities-might-be-its-most-ingenious-addition-yet).

## Reflection

This project was a lesson in balancing new ideas with platform constraints. We didn't just ship a game platform; we added a new layer of connection to communities. I grew as a systems thinker, a partner to engineering and an advocate for product-led monetization.

<!-- DRAFT: new reflection written for parity. Keaton to confirm or rewrite. -->
**What I'd do differently:** bring the developer ecosystem into the design earlier. Our first-party framing made launch faster, but partner needs shaped the shelf later than they should have.
