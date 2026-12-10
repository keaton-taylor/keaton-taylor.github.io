---
layout: case-study
date: 2017-09-14 16:17:01 -0600
category: case_study
company: Treehouse
title: "Creating a Student-First Culture for Treehouse Techdegree"
summary: Redesigned how Techdegree students find live help, lifting office hours attendance by 25% and winning back students who had drifted away.
permalink: /treehouse-techdegree.html
eyebrow: "Treehouse · Techdegree"
lede: "A full-stack student support experience designed to rebuild trust, drive re-engagement and make live help visible."
hero_image: https://ktportfolio.sirv.com/img/th_mbp.png?profile=portfolio
hero_alt: "The redesigned Techdegree dashboard on a laptop"
role: Product Designer
year: "2019"
team: "1 PM, 1 engineer"
scope: "Techdegree dashboard and student support"
responsibility: Research, Customer data, PRD creation, Product design, Cross-functional communication, Presenting to leadership
stats:
  - value: "+25%"
    label: "Office hours attendance"
  - value: "2 of 5"
    label: "Students won back in exit interviews"
  - value: "MVP"
    label: "Backend that cut Success Team overhead"
tldr: "Techdegree students weren't failing for lack of effort. They were failing alone. Studying the students who succeeded showed that live community made the difference, so I redesigned the dashboard to make help visible, human and immediate. Office hours attendance rose 25%."
---

## Context

Techdegree is Treehouse's structured program for career changers. Despite strong content and clear learning paths, engagement with its live support, like office hours, was very low, often under 20%. Students who dropped out told us the same thing in different ways:

> "It feels connected and informational, but I still don't know who to talk to." A former Techdegree student

## My role

I was the sole designer and owned the experience end to end, from student research to stakeholder alignment to handoff.

- Facilitated cross-functional reviews and ran iterative prototyping sessions.
- Co-led prioritization with the PM to pick the highest-impact surfaces.
- Partnered with the Success Team to design around their bandwidth.
- Presented the work to leadership.

## Key insight

We studied "Bright Spot" students, who succeeded under the same constraints as everyone else. They joined Slack early, attended office hours regularly and built accountability through light community touchpoints.

Making live community tools visible and approachable would improve conversion, retention and outcomes.

## Approach

### Mapping the lifecycle

We mapped every student entry point and touchpoint to find the highest-leverage changes.

{% include figure.html src="https://ktportfolio.sirv.com/img/student-lifecycle.png?profile=portfolio" alt="The student lifecycle across the dashboard, learning space and workspaces" caption="The student lifecycle." %}

### Lowering the anxiety of asking for help

Slack isn't obvious to everyone, and in a learning context asking for help can feel risky, especially for new or underrepresented students. For our Bright Spot students, though, Slack was the backbone of their support. So we didn't replace it. We made its benefits feel visible, human and immediate, starting with a help link that deep-linked into the right channel.

{% include figure.html src="https://ktportfolio.sirv.com/img/TD_Q2_Slack_status_test1%402x.png?profile=portfolio" alt="A help link that deep-links into the right Slack channel for each Techdegree" caption="A help link that opens Slack in the right channel." %}

### Supporting students at risk

Students who dropped off early usually cited confusion or second thoughts, not dissatisfaction. We explored gentle nudges triggered by early inactivity to offer support, a course change or a check-in.

{% include figure.html src="https://ktportfolio.sirv.com/img/retargeting.png?profile=portfolio" alt="Concepts for nudging students who are struggling" caption="Behaviorally triggered nudges for at-risk students." %}

### Decisions and tradeoffs

- **Scoped the MVP to the dashboard.** Legacy code elsewhere would have added delivery risk, so we focused on modern, high-traffic surfaces.
- **Hardcoded schedules to validate demand.** Instead of building scheduling infrastructure up front, we hardcoded office hours and tested demand first.
- **Chose familiarity over novelty.** We leaned into Slack because successful students already used it. Our job was to reduce friction, not invent a new chat tool.

{% include figure.html src="https://ktportfolio.sirv.com/img/Treehouse%20current.png" alt="The Techdegree dashboard before the project" caption="The dashboard when we started." %}

{% include figure.html src="https://ktportfolio.sirv.com/img/th_mbp.png" alt="The Techdegree dashboard as shipped" caption="The dashboard as shipped." %}

## Outcomes

- **+25%** office hours attendance.
- **2 of 5** students won back in exit interviews.
- **Better Slack activation** among new trial students.
- **Less Success Team overhead** through partial automation.

> "The new dashboard made it easier to connect with students who actually needed help. We stopped guessing who was struggling." Techdegree Student Success Rep

## Reflection

This wasn't just a UX upgrade. It was a trust repair. Making live support feel personal, available and timely helped students re-engage on their own terms.

<!-- DRAFT: new reflection written for parity. Keaton to confirm or rewrite. -->
**What I learned:** the best evidence for a design direction was already in our data, in the students who were succeeding. Studying bright spots beat studying failures.

<!-- DRAFT: new reflection written for parity. Keaton to confirm or rewrite. -->
**What I'd do differently:** build the scheduling backend into the plan from the start. Hardcoding proved demand quickly, but it left the Success Team carrying manual work longer than it needed to.
