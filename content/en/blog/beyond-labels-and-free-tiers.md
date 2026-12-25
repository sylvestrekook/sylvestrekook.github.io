---
title: "Beyond Labels and Free Tiers: Evaluating AI APIs on Privacy and Real-World Limits"
date: 2026-12-26T10:05:00+11:00
slug: beyond-labels-and-free-tiers
description: "AI pricing pages flatter you with free tiers and big quotas. Privacy promises and per-minute limits decide what actually happens."
categories:
  - Technology
tags:
  - ai-engineering
  - privacy
  - zero-data-retention
  - api-reliability
  - rate-limiting
draft: false
cover:
  image: "/images/posts/beyond-labels-and-free-tiers-cover.png"
  alt: "Minimalist illustration of translucent cards passing through a teal privacy prism into metered light-pulse channels."
  caption: ""
  relative: false
---

AI APIs are easy to compare and hard to understand. Pricing pages show free tiers and monthly quotas. Privacy pages show one reassuring sentence. Both are useful starting points, and both can mislead.

## Why Brand Names Are a Poor Proxy

Choosing an AI provider is often done by feel. One company sounds safer because it is famous. Another sounds honest because it is cheap or unfamiliar. Both are guesses.

A more useful question is narrower: what happens to the text you send? A provider that promises zero data retention means it does not keep a copy of your request or your reply. Imagine a bank teller who writes your transaction on a scrap of paper and shreds it before leaving the window. The transaction still happens. The paper does not survive the shift.

"Non-training" is the companion promise. It means your text is not used to teach or improve the model. A student who reads your notes is one thing; a student who copies them into their own textbook is another. Get both promises in writing, and get them for the plan you actually use.

## Read the Fine Print as a Set of Conditions

Privacy terms are rarely a single switch. They come in layers, and the layers matter more than the headline.

Default retention is what happens if you do nothing. Opt-in means you must actively turn a setting on. A strict routing filter decides which servers or regions handle your traffic. Safety retention is a small exception: certain content may be kept for a short time to meet a legal or abuse-handling obligation. Free tiers often sit outside all of this. A generous trial and a paid plan can differ in ways the pricing page does not say.

The practical move is to read the terms for the specific plan, then look for the privacy section, then check whether the setting is on by default. A single sentence in a blog post is not the same as the contract.

## The Daily Quota Is Not the Bottleneck

Free tiers advertise daily limits. "One hundred requests a day" sounds safe. It is only safe if your work fits inside the rhythm of the day.

Most systems also limit how many requests you can send per minute. Call it the requests-per-minute cap. Think of a shop with one open till. Customers arrive faster than the till can serve them, so the shop starts refusing people at the door. The daily total may still look fine on paper.

Bursts break this. Ten small jobs may finish in seconds. If they arrive together, the queue at the till fills and the shop says "later". Shared capacity makes it worse: many users drawing on the same pool can slow everyone down, even when each of you is below your own limit.

## Uptime Charts Can Be True and Still Useless

A public status page reports that the service was reachable. That is a narrow fact. It says nothing about whether your request succeeded with a useful answer, or whether it was accepted at all.

HTTP 429 is the usual signal. It is a numbered reply from a server, and 429 means "too many requests". Picture the queue at that till again: the door is open, but the system is politely refusing you.

A status page averages over time. A burst of failures in one minute can hide behind a day of mostly healthy traffic. A small probe, a few real calls at different times of day with a rolling success count, shows what a status page smooths over.

## Check What the Endpoint Actually Does

A provider may offer many interfaces, and they do not all do the same thing. One endpoint might write full text. Another might only answer with a tool call, a structured instruction telling another program what to run. If your code expects sentences and receives a tool call, the failure looks like a bug in your code.

Verify the behaviour with a small test before you build on it. Then separate two things: what is true today, and what the platform promises for the future. Today's observation can change next month. A rule written in the documentation is a different kind of claim.

## A Checklist Worth Repeating

Before adopting a provider, do four things.

Read the primary documentation for your plan, not a summary of it. Confirm the privacy setting and whether it is default or opt-in. Pace your client conservatively, sending a little slower than you think you need to. And test the live endpoint yourself with a small request, at a busy hour.

Labels are cheap. Verification costs a little time once. The difference shows up later, when the privacy question, the bill, or the failed request arrives.

The views expressed here are personal and do not represent any employer or organisation.