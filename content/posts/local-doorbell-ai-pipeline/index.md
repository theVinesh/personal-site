---
title: "Ditching My Doorbell Subscription for a Local AI Pipeline"
description: "Building a mostly local doorbell monitoring pipeline with instant snapshots, plain-language captions, and video clips — eliminating two-thirds of noisy alerts without a monthly fee."
image: "header.jpg"
imageAltAttribute: "Illustration of a compact black mini PC with a glowing amber LED on a wooden windowsill overlooking a brick front porch with a video doorbell, warm porch lantern, and a cardboard parcel on the welcome mat"
tags:
    - ai
    - homelab
    - local-llm
    - home-automation
date: 2026-12-29T16:34:00+00:00
lastmod: 2026-12-29T16:34:00+00:00
---

*Part 1 of a multi-part series. Future posts will cover local inference benchmarking, fine-tuning, and distillation.*

## Why I Built This

I knew when I bought my doorbell camera that rich notifications were locked behind a subscription. I paid for it for a year, then stopped.

Without the plan, the alerts became almost useless — generic text saying motion was detected, with no thumbnail and no context:

![Generic motion detection notifications with no thumbnail or context](generic-notifications.png)

Tapping into the app just showed a paywall asking me to resubscribe to see recordings:

![Subscription paywall shown in the camera app feed](app-paywall.jpeg)

After enough times opening the app to stare at an empty porch, I started ignoring the notifications altogether.

So I built a small, mostly local monitoring pipeline on my home server. Now, when something happens at the door, I get a snapshot, a short plain-language caption, and a video clip when needed — all sent to my chat app, with no monthly subscription.

![Night-vision doorbell snapshot with an edited caption describing a man with a package on the porch](telegram-caption.png)

## How the Setup Works

At a high level, the pipeline runs on a small mini PC at home in a dedicated container alongside my home automation setup:

1. **Motion trigger** — Home automation picks up motion and doorbell events from the camera.
2. **Local pre-filter** — A lightweight object detector checks the snapshot first to drop empty frames and casual passers-by on the footpath.
3. **Instant photo, delayed caption** — Instead of making me wait for the vision model, the snapshot goes out immediately. A few seconds later, once the model finishes describing the scene, the message caption is edited in place.
4. **Local vision-language model** — A small quantized vision model running on CPU writes the short description and classifies the event.
5. **Follow-up video clip** — If motion continues past the first frame, a short clip is encoded and sent as a follow-up.
6. **Event archive** — Snapshots, clips, and labels are saved locally so I can review mistakes and build a dataset for later training.

### Where the Latency Actually Comes From

Here's roughly how long each step takes once an event fires:

- **Local object-detector pre-filter:** ~0.2–0.25 s
- **Snapshot delivered to chat:** ~4.2 s from trigger
- **Local vision model caption (edited in place):** ~11.5–12 s
- **Follow-up video clip:** longest and least predictable — occasionally timing out altogether

The surprise for me was that the local AI isn't the real bottleneck. **Pulling the media and video stream from the camera's cloud introduces the biggest latency in the pipeline.** Because the camera doesn't expose a direct local stream, every event has to round-trip through the vendor's cloud before my server can even grab a clip. Everything that happens *after* the frame lands on my box is fast and predictable.

## How It Evolved

I didn't start with a local model on day one. The pipeline moved through four stages:

1. **Raw delegation to a cloud LLM** — Send the image straight to a cloud model with a simple prompt just to prove the flow end to end.
2. **Engineered prompt + cloud LLM** — Tightened the instructions so the model could tell the difference between someone walking on the public footpath and someone actually approaching the door.
3. **Local filter + cloud LLM** — Put a fast local detector in front of the cloud call to drop obvious noise early and cut unnecessary requests.
4. **Completely local processing** — Replaced the cloud LLM with a small quantized vision-language model running right on the home server, paired with the instant-photo-then-edit-caption flow.

The only piece still touching the outside world for media is the camera's own cloud stream.

## Summary So Far

Since going online, my pipeline has caught **195 events** — and notified me only **70 times** (with categories and plain-language captions).

The other **123** were noise I didn't need a ping for: empty scenes, shadows, and people just walking past on the footpath. (The remaining couple were uncategorised or edge cases.)

That's roughly **two-thirds of my doorbell notifications eliminated** — and for the third that *do* arrive, I immediately know what happened without opening a paywalled app.

## What's Next

In **Part 2**, I'll dig into running the vision model locally on older hardware — including why offloading to an integrated GPU turned out to be slower and worse than plain CPU. After that, I'll cover how this archive doubles as a dataset for **fine-tuning** and **distillation**.
