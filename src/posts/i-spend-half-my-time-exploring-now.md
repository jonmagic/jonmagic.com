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

Sometimes that means building a rough prototype with coding agents to test a hunch, sometimes it means going for a walk and talking through a problem I haven't figured out yet, and sometimes it means reading what someone else built and trying to reproduce it myself so I see where it breaks.

A few years ago I would have had a hard time justifying that split to myself, let alone anyone else, because half a day exploring meant half a day not shipping what people were waiting on.

I've started questioning whether that distinction makes sense anymore.

## The work that doesn't survive

A little over a week ago I threw away a 27,000-line harness I'd built while figuring out how to run a [continuous software engine](/posts/building-a-continuous-software-engine-the-hard-way/).

It would be easy to look at those discarded lines of code and conclude that I'd wasted a bunch of time. But I couldn't have built what came next without having built the thing I threw away. I needed to experience the complexity firsthand to understand which parts were necessary and which parts were getting in my way.

The code didn't survive, but the understanding I'd gained came with me.

I've been thinking about how much traditional engineering productivity measures miss this kind of work. We count what gets merged, what gets deployed, and what gets delivered, but we rarely account for the understanding we accumulate along the way, especially when it comes from paths we ultimately abandon.

With coding agents making it dramatically cheaper to explore an idea through implementation, I'm finding myself much more willing to go down those paths. Sometimes the most valuable thing I learn is that I should turn around and try something different.

But I still wanted to know whether spending this much time exploring was coming at the expense of everything else.

## Throwing out the vanity numbers first

When I first started drafting this, I almost wrote that I didn't know how to measure whether exploration was paying off, until I realized I hadn't actually checked.

I pulled four years of my own engineering activity across code, collaboration, writing, and training.

My first look at my GitHub profile almost fooled me. Total commits jumped from around 2,000 a year in 2023 through 2025 to more than 15,000 so far in 2026.

Most of that is noise. Several thousand of those commits are automated note backups, and several thousand more came from autonomous coding-agent loops I've been experimenting with. I threw them out.

Instead, I looked at merged work pull requests, reviews for teammates, distinct collaborators, writing, and teaching. None of these perfectly measures engineering impact either, but together they tell a more interesting story.

## What four years of work actually look like

| Metric | 2023 | 2024 | 2025 | 2026 H1 (Jan–Jun) | 2026 H2 (Jul–Dec 7) | 2026 YTD |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Merged work PRs | 289 (24/mo) | 265 (22/mo) | 269 (22/mo) | 130 (22/mo) | 284 (54/mo) | 414 |
| Work PRs reviewed for others | 388 (32/mo) | 415 (35/mo) | 382 (32/mo) | 175 (29/mo) | 323 (62/mo) | 498 |
| Distinct teammates reviewed | 42 | 54 | 56 | — | — | 85 |
| Internal long-form discussions authored | 4 | 5 | 20 | 13 | 10 | 23 |
| Public blog posts (words) | 1 (546) | 0 (0) | 8 (13,003) | 8 (13,565) | 8 (13,279) | 16 (26,844) |

The biggest difference is between the first half of 2026 and the second half.

From 2023 through 2025, my pace on merged work pull requests barely moved, sitting right around 22 to 24 a month. In the first half of 2026, while I was pouring time into agent workflows, shared skills, training, and experiments, I stayed right on that baseline, even with a couple of weeks of vacation, a family trip, and an offsite in March and April.

Then in July something changed. Over the last five months, merged work PRs jumped to 54 a month. I've merged more work PRs in the second half of this year than in any full year from 2023 through 2025.

I was also worried that spending half my time exploring would pull me off into my own corner away from teammates, but the opposite happened. Work pull requests I reviewed for others climbed to 62 a month in the second half of 2026, and the number of distinct teammates whose code I reviewed reached 85 this year, up from 56 last year.

My meeting breadth grew too. Looking only at the period after I started consistently capturing meeting notes in mid-2025, I went from meeting with 58 distinct people and groups in the second half of 2025 to 96 in the first half of 2026, reaching 133 across the year.

I don't want to pretend these numbers prove that I'm delivering twice the value I was a year ago. A merged PR is not a business outcome, and a code review doesn't tell you how much you helped someone.

Frontier models and coding agents also got much better throughout this period, and I can't cleanly separate their improvement from changes in how I work. I moved into a Principal Engineer role in late 2024, which explains some of the earlier changes in collaboration and writing, though my role stayed the same between 2025 and 2026.

I also don't keep a stopwatch proving a 50/50 split every week, and real production work is always a team effort.

But the thing I was afraid of, that spending this much time exploring would leave me delivering less and helping fewer people, isn't what I see in the numbers.

## How exploration compounds

The more interesting question for me is how the things I've learned while exploring have changed what I'm capable of doing.

An afternoon playing Minecraft with my daughter and trying to get an agent to talk back to an eight-year-old led to [Tri-State Relay Service](/posts/the-feedback-loop-i-was-missing/), which I still use every day to follow multiple agents without watching every window.

Scratching an itch around finding old coding-agent sessions led to a [session search CLI for Copilot](/posts/github-copilot-session-search-and-resume-cli/). Copilot has since added its own session search and resume tools, but the time I spent exploring that local session data wasn't just about building a CLI. I learned more about the tools I use every day and what else I could build with them.

A month of experimenting with continuous software engines, including that 27,000-line harness I threw away, led to something I could use to tackle much more ambitious engineering problems.

In [The Engine Runs. Now What?](/posts/the-engine-runs-now-what/), I wrote about a storage backend that eventually benchmarked at 11 times the speed of SQLite for a particular working-state workload. It took eight attempts to get there, with independent reviewers rejecting the first seven implementations. Those rejections exposed problems that needed to be understood before the eighth implementation could be trusted.

That same pattern played out when I handed an agent [a guide I'd written](https://thisistheway.to/engine) and watched it build maybe a quarter of what I thought I had taught it. Discovering the gap between what I understood and what I'd actually communicated made the guide better. I used what I learned to improve the guide and keep working on the open-source engine in [maxxing](https://github.com/jonmagic/maxxing).

I couldn't have put most of these experiments on a quarterly plan. I didn't know enough at the beginning to describe what they would become.

That's increasingly what I value about exploration. It changes my understanding of what's possible, and that understanding carries into everything I do next.

Better models help, but having access to a more capable model doesn't automatically change how I work. Exploring with it is how I figure out what to delegate, where I still need to be involved, what kinds of verification I need, and how to turn those lessons into something I can use again.

## Expanding my reach through writing and training

The other thing that changed is how much of what I learn ends up being useful to people other than me.

For years I barely blogged, publishing one short post in 2023 and none in 2024. Once I started sharing what I was learning about working with agents in mid-2025, I wrote eight posts totaling about 13,000 words. So far in 2026 I've doubled that to 16 posts and nearly 27,000 words.

Plausible analytics shows last year's traffic was mostly one lucky spike on a single post, while this year more than 13,600 unique visitors have found their way to my blog across multiple posts, including nearly 2,900 people finding guides through search.

In January I launched [thisistheway.to](https://thisistheway.to) and [agentconfig.org](https://agentconfig.org) to share practical guides for configuring and working with coding agents.

The same thing has happened inside work. My internal long-form technical writeups went from four or five a year in 2023 and 2024 to 20 in 2025 and 23 so far this year. A much bigger chunk of my calendar went into training and enablement, running recurring engineering mobs, leading an AI track for managers at an offsite, putting together hands-on training material for PMs and TPMs, hosting office hours, and helping seed a shared library of reusable agent skills for my org.

Watching teammates pick those workflows up has been my favorite part of the year. That shared skill library has grown to nearly 40 skills authored and adopted across teams, with teammates building their own diagnostic and workflow skills and even presenting those techniques at industry conferences.

Helping a teammate go from skeptical about agents to building a reusable workflow for their whole team pays back way more than another solo feature I could have typed myself. And now that teammate is exploring things I haven't thought of and teaching me what they've learned.

## Leadership means living on the bleeding edge

I used to think staying reasonably familiar with new technology was enough, reading the blog posts, watching a few demos, and jumping in when a project needed it.

With AI and agentic engineering moving this fast, familiarity from a distance falls apart quickly. You can't help managers, PMs, or engineers figure out what is actually possible if you're only repeating vendor demos or high-level summaries.

You have to build real things, watch agents fail in weird ways, and test where your own assumptions break. When I sit down with a team or run a mob session, I can show real scars, real guardrails, and real examples of what actually holds up, and that makes it much easier to encourage people to expand their own AI ambitions without feeling like I'm selling them hype.

And sometimes what I learn is that the new approach isn't ready for the problem I'm trying to solve. Knowing where something doesn't work is useful too. It's just as important to be able to tell a team why I wouldn't recommend a new workflow as it is to show them something that works.

The models are getting better whether or not I spend time exploring. What isn't automatic is turning those improvements into capabilities that the people I work with can actually use. That's increasingly how I think about my job as a technical leader.

## Making room for exploration during the workday

I know I'm fortunate to be in a role with the autonomy to work this way, and I also know I genuinely love tinkering with this stuff on weekends and evenings. Most people have full lives outside of software, and they shouldn't have to burn their spare time just to keep up with how fast engineering is changing.

If teams want to see whether they can get similar benefits, exploration has to count as real engineering work during the workday. It doesn't need to start at half of everyone's week. Giving engineers a few protected hours to investigate a recurring pain point, build a small prototype, or test a new agent workflow with a teammate is a much better starting point.

Then we can spend a few months looking at what changes. Are we solving problems we couldn't solve before? Are we reducing the time we spend on recurring work? Are the things one person learns making their way into the rest of the team's workflows? Are we discovering sooner that an approach isn't going to work?

I'd be careful not to turn exploration into another activity metric. I don't want someone to feel like they need to ship a prototype every Friday to justify the time they spent learning. If they discovered that something we'd been considering is a dead end, I want them to share what they learned so the rest of us don't have to go down that same path.

I used to worry that spending half my time exploring meant falling behind on the real work. Looking at four years of my own work, I see no sign that my increased exploration has come at the expense of my ability to contribute. More importantly, when I look at the things I've built and the ways I've been able to help other people, I can trace so many of them back to experiments I didn't know would amount to anything when I started.

The code I throw away is part of that story too.

Spending more time out on the bleeding edge also leaves me with another question. When learning and building get this much cheaper, how many of the problems we decided weren't worth solving years ago deserve another look?
