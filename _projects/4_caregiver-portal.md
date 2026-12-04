---
layout: page
title: Caregiver Portal
description: Concept for a patient portal that helps caregivers book a parent's visit and check eligibility for financial help.
img: assets/img/case-studies/caregiver-portal.webp
importance: 1
category: UX design
related_publications: false
---

<p><em>Self-initiated concept project. Not affiliated with any health system. All names and people shown are fictional.</em></p>

| | |
| --- | --- |
| **Problem** | Caregivers who manage a parent's care juggle shared logins, phone calls, and financial-assistance information that is hard to find. |
| **Role** | Sole designer: concept, UX and UI design, prototyping, accessibility review |
| **Timeline** | December 2026 |
| **Methods** | Proto-personas, journey mapping, wireframing, rapid prototyping, responsive design, design iteration, accessibility review |
| **Tools** | Figma Make, Figma |
| **Outcome** | A working, responsive prototype of two caregiver flows on desktop and mobile, plus a plan for testing it |

## Try the prototype

<div style="max-width: 420px; margin: 1.5rem auto;">
  <iframe src="/caregiver-portal/" title="Caregiver portal prototype" loading="lazy"
          style="width: 100%; height: 820px; border: 1px solid #7A8A90; border-radius: 16px;"></iframe>
</div>
<p style="text-align: center;">
  <a href="/caregiver-portal/" target="_blank" rel="noopener">Open the full prototype</a>
  &nbsp;·&nbsp;
  <a href="/caregiver-portal/?gallery" target="_blank" rel="noopener">See all screens</a>
</p>

## The problem

Most patient portals are built for one person managing their own care. Adult children who help an aging parent often end up signing in with the parent's password, calling the clinic to book visits, and searching separate pages to learn whether financial help is available.

This concept starts from three working assumptions, to be checked with real caregivers:

1. Caregivers need to act **on behalf of** someone else without ever losing track of whose account they are in.
2. Booking a visit should take a few focused steps, not a phone call.
3. Financial assistance feels risky and confusing, so people avoid it unless the first step is short, private, and clearly non-binding.

## Who it's for

**Maya (proto-persona):** a working adult who manages appointments and bills for her father, James. She mostly uses her phone, often in short breaks during the day. She wants to get tasks done quickly and be sure she has done them for the right person.

_Proto-personas are assumption-based. They guide the design until research with real caregivers replaces them._

## Current experience

{% include figure.liquid loading="lazy" path="assets/img/case-studies/caregiver-portal/journey-map.webp" class="img-fluid rounded z-depth-1" zoomable=true alt="Journey map with five stages, from noticing a need to dealing with the bill, showing actions, thoughts, feelings, pain points and opportunities" %}
<div class="caption">An assumption-based journey map of how Maya manages her father's care today. The two lowest points, getting into his account and dealing with the bill, shaped the two flows.</div>

Each opportunity in the bottom row became a concrete feature: the "who you're helping" band, provider and time on one step, the visit checklist, and the short eligibility check.

## Wireframes

{% include figure.liquid loading="lazy" path="assets/img/case-studies/caregiver-portal/wireframes.webp" class="img-fluid rounded z-depth-1" zoomable=true alt="Four low-fidelity phone wireframes: home, booking step 2, eligibility questions and likely result" %}
<div class="caption">Low-fidelity wireframes of the key screens, focused on hierarchy: whose care you're managing comes first, then one task and one main action per screen.</div>

## Getting started

{% include figure.liquid loading="lazy" path="assets/img/case-studies/caregiver-portal/onboarding.webp" class="img-fluid rounded z-depth-1" zoomable=true alt="Three phone screens: welcome, adding a care recipient, and the caregiver home screen" %}
<div class="caption">The caregiver adds the person they help, then lands on a home screen that always shows whose care they are managing.</div>

## Flow 1: Book a visit for Dad

{% include figure.liquid loading="lazy" path="assets/img/case-studies/caregiver-portal/booking-flow.webp" class="img-fluid rounded z-depth-1" zoomable=true alt="Four phone screens of the booking flow: visit type, provider and time, review, confirmation" %}
<div class="caption">Three short steps and a confirmation: choose the visit type, pick a provider and time, review, then get a short checklist for the visit.</div>

## Flow 2: Check for financial help

{% include figure.liquid loading="lazy" path="assets/img/case-studies/caregiver-portal/assistance-flow.webp" class="img-fluid rounded z-depth-1" zoomable=true alt="Three phone screens of the financial assistance flow: questions, likely result, application" %}
<div class="caption">A few plain-language questions lead to a likely result before any application, with the option to save and come back later.</div>

## Key design decisions

**1. Always show whose care you're managing.**
When Maya acts for her father, a plum band with his photo and a label such as "Booking for Dad" appears on every screen of the task. The color is always paired with text and a photo, so it never carries meaning on its own.

**2. One decision per step, with a review before anything is final.**
Booking is split into visit type, provider and time, and review. A progress indicator shows where you are, and nothing is booked until the review screen. The confirmation ends with a short, practical checklist instead of a dead end.

**3. Lower the stakes of asking for financial help.**
The eligibility check comes before the application. It says up front that it takes about three minutes, that answers are private, and that the result is an estimate that won't affect care. People can see what documents they'll need, then start the application or save it for later.

**4. Design for one hand and short sessions.**
On phones, the main action sits in a bar at the bottom within thumb reach, and a floating tab bar keeps Home, Visits, Messages, Billing and Account one tap away. During a task, the tab bar steps aside so the flow has the caregiver's full attention, and every new screen opens at the top.

## Responsive design

{% include figure.liquid loading="lazy" path="assets/img/case-studies/caregiver-portal.webp" class="img-fluid rounded z-depth-1" zoomable=true alt="The caregiver home screen on desktop and on a phone" %}
<div class="caption">The same home screen on desktop and mobile. On desktop, navigation moves to the top bar and flows sit in a centered card.</div>

## Iterations

The first version worked on desktop but broke down on a real phone. I tested it on my phone and in mobile browser views, found the problems below, and fixed each one.

{% include figure.liquid loading="lazy" path="assets/img/case-studies/caregiver-portal/iteration-tab-bar.webp" class="img-fluid rounded z-depth-1" zoomable=true alt="Before and after: the tab bar on the home and account screens" %}
<div class="caption">Before: a flat bar that was missing on the Account screen. After: one shared, floating tab bar on every main screen, with the current tab highlighted.</div>

{% include figure.liquid loading="lazy" path="assets/img/case-studies/caregiver-portal/iteration-scroll.webp" class="img-fluid rounded z-depth-1" zoomable=true alt="Before and after: opening the billing screen after scrolling" %}
<div class="caption">Before: a new screen opened wherever the last one was scrolled to, so Billing appeared halfway down. After: every screen and every step opens at the top.</div>

| Problem found in mobile testing | Fix |
| --- | --- |
| The tab bar looked different on each screen and was missing on Account | One shared tab bar, pinned to the bottom on every main screen |
| The page drifted sideways after tapping a form field | Form fields use 16px text, so iPhone Safari no longer zooms in; the page scrolls only vertically |
| New screens opened partway down | Each screen and each step starts at the top |
| The splash screen sat below center | It now fills exactly the visible screen |
| Buttons at the bottom sat under the iPhone home bar | Bottom bars leave room for the home bar |

## Accessibility

- Text and controls meet WCAG 2.2 AA contrast in the teal, plum and neutral palette.
- Form fields use 16px text on phones, so iPhone Safari doesn't zoom in when a field is tapped.
- Main buttons and tab bar items are at least 44px tall, and every button, link and field shows a visible focus outline.
- Color is never the only cue: the parent's profile, statuses and errors always include text.
- Motion and transparency respect the system's "reduce motion" and "reduce transparency" settings.
- The page scrolls only vertically on phones, while pinch-to-zoom stays available.

## Process

1. **Frame the problem:** proto-persona, journey map and the opportunities it revealed.
2. **Structure:** wireframes of the key screens for both flows.
3. **Build:** generated the first working version in Figma Make to move quickly.
4. **Iterate:** tested on a phone, fixed the problems found, and checked accessibility.

Using AI for the first build let me spend most of the time on the journey, the structure and the iterations rather than on layout from scratch.

## What I'd test next

This concept hasn't been tested with users yet. A first round of moderated usability testing with five to eight people who help manage a parent's care would cover:

| Task | What success looks like |
| --- | --- |
| Book a primary care visit for your father next week | Completed without help, and the participant can say who the visit is for |
| Find out whether your father might qualify for help with medical bills | Reaches the likely result and understands it is an estimate |
| Switch to your own account and back | Participant notices which profile is active without being prompted |

I would also ask how caregivers currently get access to a parent's account, since that setup step is assumed in this concept.

## Reflection

Designing for someone acting on behalf of another person changes small details everywhere: labels, confirmations, and even the photo in the header. The biggest open question is trust. A real version would need to show how access was granted and what the parent can see, and I'd want to design that with caregivers and older adults together.
