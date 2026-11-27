---
title: "Christmas lights 2026"
date: 2026-11-17
lastmod: 2026-11-17
draft: false
aliases: [/posts/christmas-lights-with-ai-agents/]
summary: "An addressable-pixel Christmas display for the house, from no idea about controllers to hardware on order. A running log with dated entries."
tags: [christmas-lights, ai, wled, diy]
ShowToc: true
---

This year I'm putting a proper Christmas display on the house: addressable pixels, WLED effects and, eventually, a show synced to music. I write software for a living and do electronics as a hobby, but I'd never built anything like this. I'll add dated entries to this post as the project moves.

The code and research notes are in [the project repo](https://github.com/mateusz-plociennik/christmas-lights) and the show page is at [mattyslights.remotefalcon.com](https://mattyslights.remotefalcon.com). <!-- TODO verify: repo is public before publishing -->

I used AI agents for much of the research, Claude Code at first and then GitHub Copilot CLI. Without them I'd probably have put this off for another year, because I don't have enough evenings for that much reading. What to build and what to buy were my calls, and I overruled the agents' suggestions more than once. <!-- TODO verify: "put off for another year" -->

## 1 November: where to start

I knew roughly what I wanted it to look like and nothing about controllers. I gave Claude Code two photos of the house, pointed it at [auschristmaslighting.com](https://auschristmaslighting.com) (the Australian community forum) and asked for a DIY design with local suppliers and prices.

I got back a plan with lights drawn over the photos, in three tiers: about 400 pixels on an ESP32 running [WLED](https://kno.wled.ge/), a mid tier with a dedicated controller and xLights, and a premium tier I was never going to buy. About half the prices were estimates because shops blocked the lookups. One piece of advice I kept from that day was to buy Mean Well power supplies from a local shop instead of cheap unbranded ones.

## 2 to 8 November: narrowing it down

I spent the next week working through the options, by then in Copilot CLI. I'd forgotten which tool I'd used the first time, so I asked Copilot to look through my old sessions. It found the Claude Code conversation on disk and carried on from there.

The plan changed a few times:

- Icicles, then not. I wanted dense per-pixel icicles along the roofline, driven as a matrix. The seller's dimension drawing showed 15 cm between columns and 2.5 cm between pixels vertically, which makes a shallow, stretched grid. They were expensive too, so I switched to linear strings.
- 24V instead of 5V. The first string comparison assumed 5V. I prefer 12V or 24V because higher voltage means less current for the same power, and the roofline is long. In that comparison the 24V seed strings also came out cheaper per pixel.
- WLED to start with. I wanted to know whether a cheap WLED board would be a dead end. It isn't: a WLED board is a pixel controller running open firmware, and it can take data from xLights later. Gledopto ESP32 boards went on the shortlist.
- More power than first estimated. An RGBW 24V seed listing said 0.33 W per pixel, but also 3 mA per RGB channel and 5 mA for white. Three colour channels plus white at 24V comes to about 0.336 W, so the supply size I'd been given was too small and I went bigger.

AliExpress kept showing CAPTCHAs to the agent, so I let it drive my logged-in Chrome through the Playwright browser extension. It selected the actual product variants and read the real prices and "Sold By" lines across two stores, which saved me hours of clicking.

I kept each session to one question (suppliers, controllers, power) and had it end with written notes in the repo for the next one, since the agents remember nothing between sessions. The notes date every source and say what it doesn't prove. Prices are labelled by where they came from: a search result card, the selected variant or checkout. Forum owners' measurements and anecdotes are kept apart from manufacturer claims, and when I asked for "user opinions" they went in separately. Those notes later became a small wiki in `docs/wiki/`, and they're the reason I trusted the research enough to spend money on it.

## Mid-November: the show page

[Remote Falcon](https://remotefalcon.com) is a free service that gives a light show a public page where visitors can request songs or vote. I wanted the page to show the house, lit up. <!-- TODO verify: dates of the show page work -->

The first drawings looked, as I put it at the time, "very 90s… like paint". I clicked on parts of the rendered page with an annotation tool and left notes ("roof doesn't stick to the wall", "palm trees are trimmed from the top"), and added a site plan. The scene was eventually rebuilt in real metres through a single camera with a proper vanishing point. It took a couple of hours of back and forth, and drawing it is where I settled the design.

Then the live page looked different from my local copy. Remote Falcon renders custom pages through a library that lowercases tag names, which breaks SVG gradients. Moving the drawings into image files fixed that, until the embedded images were stripped on save. The fix came from Remote Falcon's open-source UI: it has an API, so there's now a deploy script that uploads the images and saves the page in one command. Working alone, I'd probably have stopped at "the images don't show".

## 17 November: hardware ordered

The design, as drawn on the show page:

- the first-floor roofline in warm white;
- the ground floor as a single line of RGBW seed pixels following the wall; <!-- TODO verify: RGBW still the plan for the ground floor -->
- three palm trees wrapped in lights;
- a mega tree on the lawn, with placement still to decide.

What I ordered:

- 2× Mean Well XLG-200-24-A, 24V 200 W LED power supplies;
- a GLEDOPTO controller, the WLED Wi-Fi option from the shortlist; <!-- TODO verify: exact model and quantity; "WLED / Wi-Fi" is inferred -->
- Ray Wu 24V seed pixel strings. <!-- TODO verify: which strings (RGB vs RGBW), how many pixels -->

I'll start with WLED effects and grow into a sequenced show with xLights and Falcon Player (FPP). The estimate for 600 RGBW pixels at full white was about 200 W, so two 200 W supplies leave headroom. I'll set the real numbers once I've measured. <!-- TODO verify: how the two PSUs will be split across strings/props -->

Nothing has been tested yet. So far it's research, a drawing and a shopping cart.

### Still to do

- Test every roll on arrival with a single-pixel chase, to check each pixel is addressable and in order. Forum owners report batch variance and mislabelled rolls.
- Check WLED support for the RGBW pixels. The chip on that listing isn't in WLED's LED type table, so colour order and white handling need testing. <!-- TODO verify: only relevant if the order includes the RGBW strings -->
- Measure full-white current and the voltage at the far end of each string, then decide power injection and fusing from those numbers.
- Sort out the mains side. The XLG supplies have bare mains leads and I don't do DIY mains work, so either a licensed electrician makes a compliant connection or I use a different supply. <!-- TODO verify: how you're handling the mains side -->
- Hope delivery is on time. AliExpress estimates aren't promises, and December is close.
- Find a weatherproof enclosure for the controller and power distribution.
- Build the show: an FPP host, the house laid out in xLights, a few sequenced songs, all connected to Remote Falcon. The show is planned for December. <!-- TODO verify: dates, hours, FM radio -->
- Decide on the mega tree's placement and parts.

Next entry when the hardware arrives and I've measured something.
