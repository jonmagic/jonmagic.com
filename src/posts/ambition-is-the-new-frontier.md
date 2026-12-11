---
title: Ambition Is the New Frontier
date: 2026-12-11
tags: [post]
description: Sorting 25 years of files while installing a backyard slide, reading about Shopify's 90-day Rust rewrite, and revisiting old decisions now that testing them is so much cheaper.
accent: green
featured: 1
new: true
further_thinking:
  - date: 2023-03-28
    title: "X's Astro Teller on Managing Moonshot Innovation"
    url: https://hbr.org/podcast/2023/03/xs-astro-teller-on-managing-moonshot-innovation
    author: Astro Teller (HBR IdeaCast)
    note: >-
      Astro Teller talks about tackling the monkey before the pedestal, testing the hardest, riskiest assumption first with cheap experiments and rewarding teams when they kill weak bets early. That lines up with how I'm using these tools, testing how an idea holds up under different circumstances early instead of guessing.
---

A couple of weekends ago, I was out in the yard installing a slide on my daughter's play structure when I decided to finally deal with my `Documents` folder.

Over 25 years I'd collected nearly thirteen thousand files in `~/Documents`, a mix of PDFs, scans, old spreadsheets, and random app folders synced to iCloud. Every couple of years I'd give up, dump everything into a dated archive folder, and start fresh, because sorting it by hand was never worth giving up my weekends.

While I worked on the slide, I opened ChatGPT conversation mode on my iPhone, [connected remotely to my Mac](https://learn.chatgpt.com/docs/remote-connections), and started talking through how I wanted my files organized. It did all of the work right there while we were talking.

<figure class="prose-float prose-float--photo">
  <img src="/images/posts/ambition-is-the-new-frontier/slide.webp" width="1024" height="1361" alt="A bright blue spiral tube slide newly attached to a wooden backyard play structure, with an extension ladder leaning against the platform" loading="lazy">
</figure>

Two hours later, all 12,917 files were sorted into four main categories, with every duplicate checked by checksum before moving to Trash, and I was taking my first test ride down the slide. Nearly 2,000 scanned pages went through OCR, including a sideways scan that got rotated and indexed cleanly.

I went into that afternoon just wanting tidier folders, and by the end I had a local SQLite catalog indexing roughly 16,000 searchable pages and sections, plus a reusable skill so future agents know how to search and file new records without guessing.

It didn't finish everything. Encrypted PDFs, two damaged files, and more than a hundred media files without transcripts went into a follow-up list so I could see what was still untouched.

That afternoon brought me right back to the question I left off with in [I Spend Half My Time Exploring Now](/posts/i-spend-half-my-time-exploring-now/). When learning and building get this much cheaper, how many of the problems we decided weren't worth solving years ago deserve another look?

## Testing old constraints on real systems

Over the last 15 years at GitHub, I've kept plenty of old systems, tools, and awkward workarounds around because replacing them felt too expensive and risky. Most of the time, that was the right call. When engineering hours are scarce, you learn to focus on the thing that will drive the most impact per minute of human attention.

Earlier this week I spent an evening reading [Shopify's writeup on rewriting their Storefront Renderer in Rust](https://shopify.engineering/rust). In 90 days, a small team replaced the Ruby renderer behind 20 years of Liquid themes, served 80 billion requests on Black Friday and roughly 350 billion across five days with zero incidents, cut CPU utilization by more than half, and dropped median server response time by 48%.

They only took the rewrite on after months of Ruby tuning hit a wall, and their first attempt using a 40-minute deploy-and-replay loop was way too slow. So they built a local spec runner from existing integration tests and production diffs that checked responses and side effects in under a second. From there, agents worked through more than 34,000 specs behind automated review while engineers strengthened the guardrails, ran over a billion live comparisons against Ruby, and shifted traffic gradually behind routing rules they could undo without a deploy.

Shopify had to build a machine to drive toward a goal, and building my own continuous engine in [The Engine Runs. Now What?](/posts/the-engine-runs-now-what/) is what changed what I even consider attempting. Now I use it everywhere. At work lately, I pointed it at building a deterministic simulator to replay policy ideas against a year of historical traffic so we could see where a change broke down before debating it in meetings or risking live users.

Both work the same way. You start with a belief, build a loop that can test it against real data or real behavior, and see if the old assumptions still hold up.

## Cheaper code still needs real pushback

For most of my career I've been firmly against "not invented here" thinking, reaching for existing libraries and tools instead of rolling my own. Lately I've been questioning almost every assumption I had about that. When writing focused code gets this cheap, living with an awkward workaround or pulling in a giant dependency for one small job stops making automatic sense.

Colleagues have pushed back on that instinct, and they make good points. One teammate reminded me that open source has never been only code. When you adopt a mature library or system, you also get shared testing, shared observability, and shared security response. If you clean-room something privately to escape friction or dependency churn, you can end up trading visible upstream patches for silent bugs you now own alone, along with the long tail of operating and maintaining it.

I'm constantly thinking through how a system would operate under a different set of circumstances, and now that it's so much cheaper, I can actually test it instead of guessing. Half the time, talking through a problem or running a small test shows me a simpler answer or a good reason to leave the existing system alone.

## Pulling on old threads

I've never been afraid to pull on a thread. What I'm guilty of is pulling on the same thread enough times, getting the same answer, and eventually stopping because I didn't think the answer could change. I don't think that is true anymore. I've spent years scaling my ambitions to the time and tools I had. Now I'm trying to figure out how much bigger they could be.

Pick one thing that has annoyed you for years, write down what you think might be possible now, and run the smallest test you can against real data or real specs. If the test shows the old decision still holds today, share what got in the way so the team knows what would have to change before it's worth trying again. That works a lot better when teams treat this kind of testing as part of the job.

## What deserves our attention?

I spent much of the past year figuring out how to get agents to take on harder work, from organizing 25 years of personal files to running continuous engineering loops overnight.

Over the last two weeks, I've been spending more time deciding what to ask them to do in the first place. Where I'm seeing the biggest payoff is designing experiments and workflows where an agent loop can verify its own work against real checks, whether that's a continuous engine or a simpler goal-driven loop.

Now that an agent can check its own work, the list of things we could attempt is growing much faster than the time we have to think them through.

So how do we make every minute of human attention count when almost anything looks buildable?
