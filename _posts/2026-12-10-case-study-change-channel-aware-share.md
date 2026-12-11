---
layout: case-study
date: 2026-12-10 09:03:00 -0600
category: case_study
published: false  # Change.org work is kept out of the portfolio for now; set to true to publish
company: Change.org
title: "Meeting Sharers Where They Already Are"
summary: Matched Change.org's post-sign share button to the app someone arrived from. Facebook and WhatsApp versions shipped globally and lifted sharing on both channels.
permalink: /change-channel-aware-share.html
eyebrow: "Change.org · Supporter Growth"
lede: "If you came to a petition from a WhatsApp message, you probably want to send it back to WhatsApp. We made that the obvious next step, and it shipped to every Facebook and WhatsApp visitor worldwide."
hero_image: /assets/images/change/channel-aware-hero.webp
hero_alt: "Three versions of the post-sign share sheet: the control with Copy link, Share to WhatsApp as the primary button, and Share to Facebook as the primary button"
role: Lead Product Designer
year: "Jul – Oct 2026"
team: "PM, engineering lead, squad engineers"
scope: "Post-sign share step, all markets"
responsibility: Experiment strategy, Interaction design, Coded prototypes, Readouts, Cross-functional alignment
stats:
  - value: "+17–19%"
    label: "Facebook shares per person who opened the share step"
  - value: "+8–10%"
    label: "WhatsApp shares per person who opened it"
  - value: "~10 weeks"
    label: "From first test to global ship, across four rounds"
tldr: "Everyone saw the same share grid after signing, with copy link up front. I led four rounds of tests that made the app you arrived from the primary action. The win came from moving shares out of copy link and into the channels that recruit new signers, and it shipped globally for Facebook and WhatsApp."
---

## Context

Change.org grows when people who sign a petition bring friends along. Most new signatures arrive through a link someone shared, so the moment right after signing is one of the most valuable surfaces on the site. My squad owned that moment, and we were measured on new signers recruited per person who saw it.

After signing, everyone saw the same share sheet: a grid of channels with copy link front and center. It didn't matter whether you'd arrived from a Facebook post, a WhatsApp group or a search result. There was a hard constraint too. Facebook doesn't let us pre-fill the text someone shares, so we couldn't lean on clever copy. If we wanted more sharing in the channels where petitions spread, the flow itself had to change.

## My role

I led design across all four rounds, from the first WhatsApp test to the versions that shipped. I worked as a triad with our PM and engineering lead, and I owned the hypothesis, the variants and the readouts for each round.

- Designed every arm we tested, and answered the build questions on copy and color for the productized versions.
- Coded the Facebook test prototype myself and handed it to engineering as a pull request. An engineer on the PR gave the credit back: the design arrived ready to build.
- Wrote and shared the round-one readout with the wider design team, including the parts that didn't go well.

## Key insight

The people most likely to share into a channel are the people who just came from it. They're already in that conversation, with those friends, in that app. We didn't need to convince anyone to share more. We needed to put the share where they were already going.

## Approach

### Round 1: a loss that wasn't

The first version made Send on WhatsApp the primary button and pulled WhatsApp out of the grid. WhatsApp shares went down, and I wrote the readout as a negative result with the thesis intact: we'd broken a habit people already had.

When the full results matured, the story changed. Total sharing was up slightly, and copy link dropped by almost a fifth. Those shares moved into other channels, which recruit new signers far better than a pasted link. The test had won by accident, through a shift in where people shared rather than more sharing.

{% include figure.html src="/assets/images/change/channel-aware-r1.webp" alt="Two share sheets side by side: the control with Copy link as the primary button, and a variant with Share to WhatsApp as the primary button" caption="Round 1: control vs. WhatsApp as the primary action." %}

### Round 2: building the accident on purpose

For round two I kept the familiar grid intact, raised the arrival channel to a primary button and demoted copy link. The shift was now the design, not a side effect. Both channels won: WhatsApp lifted new signers per viewer by about 7%, and Facebook by 11–19%.

{% include figure.html src="/assets/images/change/channel-aware-r2.webp" alt="Four round-two share sheets with different placements of the primary channel button and icon grid, ending with Share to Facebook as the primary button" caption="Round 2: layout and placement variants, and the same channel-aware button for Facebook." %}

### Knowing where to stop

Not every market behaved the same way. An international Facebook version blew past the kill line we'd set before launch, so we stopped it and focused on the top eight markets, where both channels held. A follow-up that added a caption sheet before posting to Facebook also lost. Extra steps cost more than they give.

### Decisions and tradeoffs

- **Keep the grid, change the emphasis.** Removing a channel broke habits. Promoting one while keeping the rest protected them.
- **Ship the simplest arm.** The button-only version carried most of the lift with the least risk, so that's what went global.
- **Pre-register kill lines.** Agreeing on stop rules before launch let us cut the international test quickly without debate.

## Outcomes

- **Shipped globally** to every Facebook and WhatsApp arrival.
- **+17–19%** Facebook shares per opener in the top eight markets.
- **+8–10%** WhatsApp shares per opener, with 9–10% more people sharing.
- **A faster way of working.** Shipping coded prototypes cut a handoff out of the cycle, and my PM pointed to it as one way the squad stopped being its own bottleneck.

## Reflection

**Read your own losses twice.** I called round one a loss in public. The full data showed a clear mechanism, and that mechanism is what we shipped. I now wait for the matured read before telling the story.

**Check the biggest account.** In one read, a single person sharing many petitions swung the result by several points. The team now checks the largest sharer in each arm before trusting a lift.

**What I'd do differently:** test the demoted-copy-link idea on its own first. We found the real lever by accident, and a cleaner first test would have found it a round sooner.
