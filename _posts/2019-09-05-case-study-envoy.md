---
layout: case-study
date: 2020-07-01 16:16:01 -0600
category: case_study
company: Envoy
title: "Mobile Design and the Early Days of the Pandemic"
summary: Redesigned Envoy's mobile sign-in for touchless check-in at the start of COVID-19, using Bluetooth proximity and clearer invites.
permalink: /envoy.html
eyebrow: "Envoy · Mobile"
lede: "When COVID-19 hit, nobody wanted to touch a shared kiosk. We redesigned Envoy's mobile app so people could sign in to the office without touching anything."
hero_image: https://ktportfolio.sirv.com/img/invite-signin.png?profile=portfolio
hero_alt: "Several steps of the Envoy invite and sign-in flow"
role: Product Designer / PM
year: "2019 – 2020"
team: "2 engineers"
scope: "Envoy mobile app, iOS and Android"
responsibility: Spec creation and facilitation, Interaction design, UI design, Testing, Client and leadership presentation
stats:
  - value: "Touchless"
    label: "Sign-in from your phone using Bluetooth proximity"
  - value: "iOS + Android"
    label: "Redesigned invite and sign-in flows"
tldr: "At the start of the pandemic, customers urgently needed a way to sign in without touching a shared kiosk. As both designer and PM, I specced and designed a touchless sign-in using Bluetooth proximity, redesigned the invite flow, and covered the edge cases that make location tech unreliable."
---

<!-- TODO(Keaton): add adoption or usage numbers for the stats and Outcomes if you have them. -->

## Context

Envoy runs visitor and employee sign-in for offices. As the pandemic began, we were flooded with customer requests about safety and hygiene. Employees and cleaning crews needed a touchless, intuitive way to sign in at the Envoy kiosk, and companies wanted preventive measures that didn't slow their offices down.

Over several weeks we interviewed workplace teams at customers like Lululemon to understand their needs. Check-in didn't fit social distancing or hygiene practices, and demand for safety features was surging.

## My role

I worked as both product designer and PM, alongside two engineers.

- Wrote the spec and facilitated the team through it.
- Designed the interaction and UI for the invite and sign-in flows.
- Tested the flows and presented the work to clients and leadership.

## Key insight

The safest kiosk is one you never touch. The phone people already carry could do the kiosk's job, as long as sign-in felt as reliable as tapping a screen.

## Approach

### Hypotheses

- Bluetooth Low Energy (BLE) would make touchless check-in seamless.
- Letting visitors sign in from their phone would improve safety.
- An updated UI that follows platform patterns would increase adoption.
- Handling edge cases for visitor permissions would improve security.

{% include figure.html src="/assets/images/envoy/signingFlow.gif" alt="The full invite and sign-in flow" caption="The invite acceptance flow." %}

### Design overhaul

The redesign put upcoming invites at the top of the app, literally. Following current iOS and Android design languages gave the app a more refined feel and set clear expectations for how things should work.

{% include figure.html src="/assets/images/envoy/UIchanges.webp" alt="The visitor invite moved into a more familiar modal" caption="Updates to the visitor invite." %}

### Touchless sign-in

BLE detects when someone is near the kiosk, so they can sign in without touching it. BLE pings are intermittent, so we designed a pull-to-refresh pattern that let people nudge it along.

{% include figure.html src="/assets/images/envoy/proximity.gif" alt="Pull to refresh to detect the kiosk" caption="Pull to refresh while BLE finds the kiosk." %}

### Edge cases

We built workflows for visitors who lack location permissions or are too far from the kiosk. Either case leads to a clear "learn more" state with instructions to fix it. Apple's Location Services checks were especially tricky when someone had previously said no.

{% include figure.html src="https://ktportfolio.sirv.com/img/presence-required.png?profile=portfolio" alt="The presence-required workflow with its two main edge cases" caption="The presence-required workflow and its two main edge cases." %}

## Outcomes

- **Touchless sign-in shipped** on iOS and Android, built on Bluetooth proximity.
- **A redesigned invite flow** that follows each platform's patterns.
- **Clear recovery paths** for the permission and distance cases that break location tech.

## Reflection

**Stay customer-centric.** Responding to customers in real time strengthened trust and showed we were serious about building the workplace platform for what came next.

**Move fast with new technology.** Integrating BLE quickly set us apart from competitors and let us ship to learn. Taking that risk made the difference.

<!-- DRAFT: new reflection written for parity. Keaton to confirm or rewrite. -->
**What I'd do differently:** instrument adoption from day one. We moved fast to meet the moment, and better measurement would have made the impact easier to show.
