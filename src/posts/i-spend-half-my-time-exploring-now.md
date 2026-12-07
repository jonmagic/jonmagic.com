---
title: I Spend Half My Time Exploring Now
date: 2026-12-07
tags: [post]
description: I checked four years of my own pull requests, reviews, writing, and training to see whether spending half my time exploring pays back or slows me down.
accent: blue
featured: 1
new: true
---

Last week in [Fifteen Years at GitHub](/posts/fifteen-years-at-github/), I mentioned that I've been spending less time directly implementing software and more time learning, experimenting, and working with people. Looking at how my calendar actually shakes out these days, I spend roughly half my working time exploring.

Sometimes that means building a rough prototype with coding agents to test a hunch, sometimes it means going for a walk and talking through a problem I haven't figured out yet, and sometimes it means reading what someone else built and trying to reproduce it myself so I see where it breaks. A few years ago I would have had a hard time justifying that split to myself, let alone anyone else, because half a day exploring meant half a day not shipping what people were waiting on.

When I first started drafting this, I almost wrote that I didn't know how to measure whether it was paying off, until I realized I hadn't actually checked. If I believe exploration pays back, I should be able to look at my own work over the last few years and see whether I'm delivering more or just keeping myself entertained.

So I wrote down a simple hypothesis and pulled the data. If spending half my time exploring was really compounding, then looking across 2023, 2024, 2025, and every month of 2026 should show real change across code, collaborations, writing, and training, not just busier charts.

## Throwing out the vanity numbers first

My first look at my GitHub profile almost fooled me. Total commits jumped from around 2,000 a year in 2023 through 2025 to more than 15,000 so far in 2026.

Most of that is noise. Several thousand of those commits are automated note backups, and several thousand more came from autonomous coding-agent loops I've been experimenting with over the last couple of months. Commit counts are way too easy to inflate when agents are running, so I threw them out.

Instead, I filtered down to work that had to survive tests, code review, and other humans. I looked at merged pull requests in work repositories, how substantial those changes were, how many pull requests I reviewed for teammates, how many distinct people I worked with, how much I wrote publicly and internally, and how much time went into teaching and enabling others.

## What four years of work actually look like

| Metric | 2023 | 2024 | 2025 | 2026 H1 (Jan–Jun) | 2026 H2 (Jul–Dec 7) | 2026 YTD |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Merged work PRs | 289 (24/mo) | 265 (22/mo) | 269 (22/mo) | 130 (22/mo) | 284 (54/mo) | 414 |
| Median work PR size (lines changed) | 30 | 29 | 95 | 174 | 199 | 190 |
| Work PRs reviewed for others | 388 (32/mo) | 415 (35/mo) | 382 (32/mo) | 175 (29/mo) | 323 (62/mo) | 498 |
| Distinct teammates reviewed | 42 | 54 | 56 | — | — | 85 |
| Internal long-form discussions authored | 4 | 5 | 20 | 13 | 10 | 23 |
| Public blog posts (words) | 1 (546) | 0 (0) | 8 (13,003) | 8 (13,565) | 8 (13,279) | 16 (26,844) |

The biggest difference is between the first half of 2026 and the second half.

From 2023 through 2025, my pace on merged work pull requests barely moved, sitting right around 22 to 24 a month. In the first half of 2026, while I was pouring time into agent workflows, shared skills, training, and experiments, I stayed right on that baseline at 22 a month, even with a couple of weeks of vacation, a family trip, and an offsite in March and April.

Then in July, I started seeing what looked like those investments compounding. Over the last five months, merged work PRs jumped to 54 a month, more in the second half of this year than in any full year from 2023 through 2025.

Those changes got bigger too. Median work PR size climbed from about 30 lines changed in 2023 and 2024 to 95 in 2025 and 190 in 2026, with more than twice as many changes over 500 lines as last year. Bigger PRs aren't necessarily better PRs, and neither the size nor the number of PRs I've merged tells me how much value we've delivered.

I was worried that spending half my time exploring would pull me off into my own corner away from teammates, so I looked at collaboration next. The opposite happened. Work pull requests I reviewed for others climbed from roughly 32 a month in prior years to 62 a month in the second half of 2026, and the number of distinct teammates whose code I reviewed rose from 42 in 2023 and 56 in 2025 to 85 so far this year.

My meeting breadth grew the same way. Looking only at the period after I started capturing meeting notes consistently in mid-2025, the number of distinct people and groups I met with jumped from 58 in the second half of 2025 to 96 in the first half of 2026, reaching 133 across the year.

I can't pretend exploration explains all of this on its own. Frontier models and coding agents got much better across 2025 and 2026, and I can't cleanly separate how much of the second-half jump came from stronger tools versus how I spent my time. Moving into a Principal Engineer role in late 2024 also explains part of the jump in internal writeups and cross-team reach between 2024 and 2025, though my role stayed the same between 2025 and 2026 when the biggest change happened.

I also don't keep a stopwatch proving a 50/50 split every week, and real production work is always a team effort with people building, reviewing, and operating things together. Even with those caveats, I'm not seeing the drop in delivery and collaboration I was worried about. What the numbers don't tell me is how much of the work I'm doing now I wouldn't have known how to do a year ago.

## Expanding my reach through writing and training

My own pull requests only show part of it. The bigger change has been how much farther my reach has grown through writing, training, and turning experiments into things other people can use.

For years I barely blogged, publishing one short post in 2023 and none in 2024. Once I started sharing what I was learning about working with agents in mid-2025, I wrote eight posts totaling about 13,000 words, and so far in 2026 I've doubled that to 16 posts and nearly 27,000 words. Plausible analytics shows last year's traffic was mostly one lucky spike on a single post, while this year more than 13,600 unique readers have visited across multiple posts, including nearly 2,900 people finding guides through search.

A lot of what I built during exploration time turned into public resources or tools anyone could pick up. In January I launched [thisistheway.to](https://thisistheway.to) and [agentconfig.org](https://agentconfig.org) to share practical guides for configuring and working with coding agents. An afternoon playing Minecraft with my daughter and trying to get an agent to talk back to an eight-year-old led to [Tri-State Relay Service](/posts/the-feedback-loop-i-was-missing/), which I still use every day to follow multiple agents without watching every window.

Scratching other itches led to a [session search CLI for Copilot](/posts/github-copilot-session-search-and-resume-cli/) and an open-source continuous software engine experiment in [maxxing](https://github.com/jonmagic/maxxing). I couldn't have put any of those on a quarterly plan, and almost every one of them fed straight back into how I work.

There's a bunch of code that didn't survive those experiments either. In [Building a Continuous Software Engine the Hard Way](/posts/building-a-continuous-software-engine-the-hard-way/) I wrote about throwing away a 27,000-line harness. I don't think I could have built what came next if I hadn't gone down that path first. I needed to build it and live with it for a bit to understand what was getting in my way and what I could get rid of. Sometimes what I learn from going down a path is that I need to turn around and try something different, but I know more going into the next attempt than I did going into the first one.

I saw the same thing happen a week later when it took eight attempts to get a storage backend working and through independent review. The eighth implementation was [11x faster than SQLite on that working-state benchmark](/posts/the-engine-runs-now-what/), but the seven attempts that didn't make it taught us things we needed to know before we could trust the one that did. None of that learning shows up if all I count is the PR that landed.

The same thing happened inside work. My internal long-form technical writeups went from four or five a year in 2023 and 2024 to 20 in 2025 and 23 so far this year. A much bigger chunk of my calendar went into training and enablement, running recurring engineering mobs, leading an AI track for managers at an offsite, putting together hands-on training material for PMs and TPMs, hosting office hours, and helping seed a shared library of reusable agent skills for my org.

Watching teammates pick those workflows up has been my favorite part of the year. That shared skill library has grown to nearly 40 skills authored and adopted across teams, with teammates building their own diagnostic and workflow skills and even presenting those techniques at industry conferences. Helping one teammate go from skeptical about agents to building a reusable workflow for their whole team pays back way more than another solo feature I could have typed myself.

## Leadership means living on the bleeding edge

Going through all of this changed how I think about my job as a technical leader. I used to think staying reasonably familiar with new technology was enough, reading the blog posts, watching a few demos, and jumping in when a project needed it.

With AI and agentic engineering moving this fast, familiarity from a distance falls apart quickly. You can't help managers, PMs, or engineers figure out what is actually possible if you're only repeating vendor demos or high-level summaries. You have to be immersed in the bleeding edge, building real things, watching agents fail in weird ways, throwing away harnesses that get too bloated, and testing where your own assumptions break.

A little over a week ago I handed an agent [a guide I had written](https://thisistheway.to/engine) and watched it build maybe a quarter of what I thought I had taught it, which I wrote about in [The Engine Runs. Now What?](/posts/the-engine-runs-now-what/). Living through that kind of failure firsthand is what makes coaching and training useful. When I sit down with a team or run a mob session, I can show real scars, real guardrails, and real examples of what actually holds up, and that makes it much easier to encourage people to expand their own AI ambitions without feeling like I'm selling them hype.

The models are going to keep getting better whether or not I spend time exploring. Spending time with them is how I figure out what we can do differently now, and turning what I learn into workflows, skills, and training is how the people I work with get to benefit from that exploration too.

## Making room for exploration during the workday

I know I'm fortunate to be in a role with the autonomy to work this way, and I also know I genuinely love tinkering with this stuff on weekends and evenings. Most people have full lives outside of software, and they shouldn't have to burn their spare time just to keep up with how fast engineering is changing.

If teams want the kind of compounding payback I've been seeing this year, exploration has to count as real engineering work during the workday. It doesn't need to start at half of everyone's week. Giving engineers a few protected hours to investigate a recurring pain point, build a small prototype, or test a new agent workflow with a teammate is a much better starting point, and then we can actually look at the evidence over a few months to see what changes in delivery, collaboration, and shared capability. I wouldn't want to measure that time by how many prototypes people ship either. If someone spends an afternoon figuring out why an approach won't work and shares what they learned, the rest of us don't have to spend our own afternoons figuring that out.

I used to worry that spending half my time exploring meant falling behind on the real work. Looking at four years of evidence, I'm doing more and working with more people, not less. I can't tell you how much of that is because of exploration, but when I look at what I'm able to do now I can trace so much of it back to things I started tinkering with before I knew what they'd amount to.

Spending more time out on the bleeding edge also leaves me with another question. When learning and building get this much cheaper, how many of the problems we decided weren't worth solving years ago deserve another look?
