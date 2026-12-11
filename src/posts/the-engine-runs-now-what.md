---
title: The Engine Runs. Now What?
date: 2026-11-30
avatar: /images/posts/the-engine-runs-now-what/social.webp
tags:
  - post
description: >-
  A week into running the continuous software engine I built at work across four repositories, how I am trying to tell real engineering from commit-count theater, and what comes next when human review is still the real bottleneck.
featured: 4
popular: true
accent: red
further_thinking:
  - date: 2026-11-28
    title: "Announcing Verified Garbage: An experimental formally verified cryptography library"
    url: https://verified-garbage.dev/posts/announcing-verified-garbage/
    author: Python Cryptographic Authority (PyCA)
    note: >-
      A textbook example of when a continuous engine actually earns its keep. Humans hand-review the Lean specs for the cryptographic algorithms and CPU instruction sets as the trusted computing base, and then agents can aggressively optimize assembly underneath across six architectures while Lean proves correctness and constant-time execution. It also points to one way past the PR-review bottleneck, moving human review up from line-by-line implementation diffs to the specs and invariants underneath.
---

I went on a couple of long walks over the weekend talking through everything that happened over the past seven days, partly to clear my head and partly because I wanted to figure out if I was fooling myself.

Last Monday I published [Building a Continuous Software Engine the Hard Way](/posts/building-a-continuous-software-engine-the-hard-way/) when the engine I built at work wasn't even 24 hours old. Back then the whole bar was just whether it would stay upright another night without me babysitting it, or if I'd wake up to another mess and have to start over yet again.

Seven days in, it's still humming along under `launchd` on my Mac, and on Friday night I pointed it at a fourth repository. Across all four repos it has landed 924 verified tasks.

Honestly, my first reaction to seeing a number like 924 is skepticism. Commit counts are too easy to game. An agent can burn through hundreds of tiny changes renaming variables and writing generous tests and make a chart look busy while shipping nothing useful. So all week I kept asking myself one question. Is this machine actually shipping real capabilities and features that hold up, and how do I show that when I can't share the internal code or even name the projects?

The best proof I have right now is what happened when four separate repositories had to depend on each other, what the engine threw in the trash before it touched `main`, a couple of hard benchmark receipts, and an open-source sibling repo anyone can click into today.

## Four layers pushing back on each other

Toy demos look great right up until one piece of code actually has to use another piece of code under a real workload. What made this week feel different was watching all four repositories stack up on top of each other so gaps at the top kept forcing real fixes all the way down to the bottom.

<figure>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="/images/posts/the-engine-runs-now-what/stack-downward-pressure-dark.webp">
    <img src="/images/posts/the-engine-runs-now-what/stack-downward-pressure-light.webp" alt="Four-layer stack diagram showing requirements propagating downward from a larger internal application to the streaming library, the embedded storage engine, and the continuous engine built at work" width="100%" loading="lazy">
  </picture>
</figure>

I can't talk about the business problem the fourth project solves, only that it's a larger internal project built on top of the streaming library, which uses the embedded storage engine underneath. The minute I pointed the engine at that fourth repo on Friday night, real workloads started poking holes in everything below it.

The bigger project needed KQL window math the streaming library didn't have yet, like overlapping hopping windows filtered by distinct-count ratios, rounded shares, and mean durations. So those requirements went straight down into the streaming library.

At the same time, the streaming library swapped out SQLite for the custom embedded storage engine as its working-state backend, and that blew up assumptions synthetic benchmarks had never touched. Overnight the storage engine stopped chasing abstract RocksDB numbers and started fixing real caller pain, like compacting scratch space from 98 MB down to 9.5 MB and making flushes and compactions cleanly retryable when the storage engine disk runs out of space.

Then having sibling repos depend on each other's compiled builds broke assumptions in the engine I built at work. When an upstream library landed a commit, downstream repos needed fresh builds without picking up uncommitted local edits or a broken checkout. So over the last two days the engine had to build automatic sibling rebuilds, stale-build warnings on its own dashboard, and fail-closed fleet rollouts that stop advancing if you pause or drain a checkout.

Slop falls apart fast when four layers are leaning on each other like that.

## Why 418 rejected diffs is my favorite number

If you want to know whether a continuous engine has real standards or is just rubber-stamping agent output, don't look at what landed. Open the SQLite ledger and look at everything it refused to land.

<figure>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="/images/posts/the-engine-runs-now-what/honest-ledger-dark.webp">
    <img src="/images/posts/the-engine-runs-now-what/honest-ledger-light.webp" alt="Dot-matrix chart of 1,360 recorded attempts across the three core repositories showing 658 promoted, 418 rejected by fresh review, 121 check failures, 53 network drops, 34 livelocks, and strict first-try rates climbing from 53.8 percent to 79.2 percent" width="100%" loading="lazy">
  </picture>
</figure>

Early in the week, seeing nearly a third of attempts bounce off independent review made me wonder if my prompts were too loose. By day five I realized those rejections are the whole reason I can close my laptop, go for a walk, and not dread what I'm going to find when I get back. I went back and audited those rejections too, just to make sure the engine wasn't mostly tripping over its own formatting rules, and roughly three out of four turned out to be real bugs, broken contracts, or builders trying to weaken tests rather than style nits.

And the whole setup got steadier as the guardrails tightened. First-try completions jumped sharply in the second half of the week, and when the fourth repo spun up on Friday night with all of those rules already in place, nine out of ten tasks passed checks and fresh review on the very first try.

## Eight tries to beat SQLite, and knowing when to throw away a win

One task this week made the review gates concrete for me. Wiring the custom storage engine into the streaming library as a pluggable working-state backend didn't land on the first try, or the second, or the fifth.

It took eight attempts.

Seven times in a row, a fresh reviewer read the diff and sent it back, catching a candidate-store leak and a missing package contract along the way. On attempt eight it finally cleared the full test suite and thousands of crash-recovery replays, and came out 11x faster than SQLite.

<figure>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="/images/posts/the-engine-runs-now-what/benchmarks-and-reverts-dark.webp">
    <img src="/images/posts/the-engine-runs-now-what/benchmarks-and-reverts-light.webp" alt="Comparison chart pairing the 11.1x working-state speedup over SQLite after 8 review attempts with seven storage engine benchmark candidates showing faster kernels reverted when they exceeded the 1.05x peak RSS limit" width="100%" loading="lazy">
  </picture>
</figure>

The other half of that was watching the storage engine throw away its own speedups. Every time a faster kernel crept past the memory ceiling or tripped a GC check, the engine reverted it and logged why.

I know plenty of tired engineers (myself included at 11 PM) who would be tempted to keep a 44% speedup and tell themselves they'll clean up memory usage next week. The machine just obeyed the gate and moved on.

## Watching for the bloat I burned down last week

After throwing away a 27,000-line harness a week ago, my biggest worry all week was that the replacement would quietly bloat right back into a ball of mud I couldn't hold in my head.

So every couple of days I checked two things, whether real capabilities were actually adding up across the repos and whether the engine itself was staying small enough to read.

<figure>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="/images/posts/the-engine-runs-now-what/capabilities-and-guardrail-dark.webp">
    <img src="/images/posts/the-engine-runs-now-what/capabilities-and-guardrail-light.webp" alt="Seven-day capability progression across the work engine, streaming library, and storage engine alongside codebase size bars showing the work engine at 13,804 lines across 68 files with its largest file pinned at 450 lines" width="100%" loading="lazy">
  </picture>
</figure>

Even after a full week of self-hosting, the engine is still half the size of the harness I threw away a week ago, still down to one runtime dependency, and its biggest source file sits right at 450 lines because the lint gate refuses anything longer. One night a dashboard file crept up against that cap and the engine split it into smaller modules on its own before landing the feature.

## Turning my own guide loose on maxxing

The frustrating thing about everything I just talked through is that it all lives in private work repos. At some point "trust me, the private repos are doing cool stuff" only goes so far.

So over the weekend I spun up [`jonmagic/maxxing`](https://github.com/jonmagic/maxxing) as an open-source sibling I could actually point people to, and to find out if the [Build a Continuous Software Engine](https://thisistheway.to/engine) guide I published last Monday and updated over the weekend was good enough for an agent to build one from scratch. I handed an agent [`thisistheway.to/engine/llms-full.txt`](https://thisistheway.to/engine/llms-full.txt) and gave it a multilingual ambition, starting in C# with OpenAI within an allowance and GitHub Copilot for overflow and independent review, then having each language bootstrap the next once it could build itself and hand off.

<figure>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="/images/posts/the-engine-runs-now-what/closed-loop-maxxing-dark.webp">
    <img src="/images/posts/the-engine-runs-now-what/closed-loop-maxxing-light.webp" alt="Closed feedback loop diagram from the work engine to thisistheway.to/engine to jonmagic/maxxing bootstrapping five languages, through an honest gap audit and guide upgrade, back into maxxing upgrading itself" width="100%" loading="lazy">
  </picture>
</figure>

It built a clean C# kernel with isolated verification, independent review, health checks, compare-and-swap branch updates, and Git-trailer replay, then handed off to the next language and kept going. By Sunday afternoon [`jonmagic/maxxing`](https://github.com/jonmagic/maxxing) was at 79 commits across five languages, moving from C# to Swift to Ruby to TypeScript and into Go.

For a few minutes I thought the guide had worked.

Then I compared `maxxing` side by side against the engine I built at work and saw what I had missed. It had moved on to the next language before finishing everything the first engine actually needed, and carried that same gap down the chain. Even with five languages in progress, `maxxing` had only built maybe 25% to 30% of what makes the real engine run overnight. It built a bounded sequential queue that stopped on the first failure and asked models for raw file edits instead of running tool-using coding agents. No continuous loop, no ambition planner, no watchdogs, no retry ladder, and no culprit rollback.

When I looked back at [thisistheway.to/engine](https://thisistheway.to/engine) to see why, almost every missing piece was already mentioned somewhere, but the guide read like a conceptual reference with no build order and no clear definition of when handoff is actually done. So the agent treated "land one self-build" as ready to hand off and moved straight on to the next language.

That gap turned out to be useful. I ran a panel of author and judge agents over both repos to fix the guide in [PR #1](https://github.com/jonmagic/thisistheway.to/pull/1), adding a concrete build order, handoff rules, tool-using worker recipes, and stricter fault proofs while keeping the overview readable for humans first. I couldn't just point `maxxing` at that [guide update](https://github.com/jonmagic/thisistheway.to/compare/jonmagic-engine-guide-author-a) and let it fix itself yet, because without a planner, tool-using workers, or real retry recovery it hadn't crossed the minimum threshold for self-improvement. So on Sunday afternoon I used an agent to turn those missing pieces into explicit goals and started having `maxxing`'s implementations round-robin through them until they could actually take over.

Watching `maxxing` go through that taught me something I hadn't spelled out well enough in the guide. You don't just flip a switch and get an autonomous engine. At the start you use your favorite coding agent, like Copilot, Claude, or Codex, working against the guide to build the first small kernel, wire up the gates, fix whatever wedges, and turn missing pieces into concrete goals. Those agents are the scaffolding that gets things moving, and you stay close enough to intervene while the early bugs shake out.

This reminded me of the story I read about [how they start an SR-71](https://www.thesr71blackbird.com/History/CIA/starting-the-sr-71-blackbirds-j58-engines-ag330-start-cart), rolling out a start cart with two V8 engines to deliver the massive torque needed just to get the jet turbine spinning. Unlike the SR-71, once one of these engines crosses the minimum threshold and stops needing constant interventions, you can unhook the extra support and let it start, steer, and improve itself.

Overnight and through Monday morning, that played out in public on [maxxing PR #1](https://github.com/jonmagic/maxxing/pull/1). By late morning `maxxing`'s TypeScript engine had crossed the threshold, dropping its temporary bootstrap driver and adding its own watch loop, planner, retries, native dashboard, workspace file tools, culprit rollback, process-group watchdogs, verified remote Git sync, and issue intake. It proved native landings on itself and opened real pull requests against two other public sites, [thisistheway.to](https://github.com/jonmagic/thisistheway.to/pull/2) and [agentconfig.org](https://github.com/agentconfig/agentconfig.org/pull/44).

Next I plan to run `maxxing` itself on a follow-up branch and pull request to port what TypeScript proved over to the other four languages, while keeping an eye on smaller remaining edges like multiplayer coordination and sibling rebuilds. Watching the open-source engine unhook its own start cart in public made the whole week feel concrete.

## But why even bother?

I can't actually use a continuous engine like this to ship production software at work yet. Everything headed to production requires human review, and PR reviews and approvals are already the worst bottleneck we have. A couple of colleagues pushed back on that exact point this morning, noting that most day-to-day changes take fifteen minutes to code while coordination, approvals, feature flags, and watching metrics take the rest, so running an engine without better validation just spams teammates with pull requests. Right now an engine earns its keep on multi-day or multi-week work you can verify without a human reading every line, like building a storage engine, running a migration, or auditing provider docs on [agentconfig.org](https://agentconfig.org), while fifteen-minute production tickets still belong in interactive [AI-assisted engineering](https://thisistheway.to/ai).

Further out, once we pair continuous engines with automated production validation, gradual feature-flag rollouts, live telemetry, and automatic rollback, even those fifteen-minute tasks become just another goal lobbed into the top of the funnel. The engine weighs them against everything else in flight, runs experiments, stages safe rollouts behind a flag, and rolls itself back if metrics move the wrong way. Building the engine and building automated validation are two halves of the same machine.

Even before that arrives, I spent a month learning how to build engines because the split of work is already shifting. Agents are getting steadily better at grinding through bounded implementations and checks, while people are much better at deciding which business problem is worth solving, talking to the humans affected by it, weighing risk, and raising what a team can take on. Over the past year and a half I've written about keeping that shift human in [Designing Collaborations, Not Just Automations](/posts/designing-collaborations-not-just-automations/), [The Work Can Look Done Before the Thinking Is Done](/posts/the-work-can-look-done-before-the-thinking-is-done/), and [Surviving the AI Squeeze](/posts/surviving-the-ai-squeeze/), moving human energy toward judgment and harder problems instead of stressful cleanup behind fast tools.

Next at work, I want to figure out what we should actually measure so everyone from decision makers to individual contributors has the breathing room to build real verification and trust before bringing engines into the loop. I'm not doing that in a vacuum either, since people much smarter than me at work are building similar engines right now, and I want to keep learning from them while sharing back the scars from my own month. There is still plenty of boring systems work ahead too, like stronger sandboxing and better ambitions, and if you want to follow along the guide is at [thisistheway.to/engine](https://thisistheway.to/engine) and the open-source engine is at [`jonmagic/maxxing`](https://github.com/jonmagic/maxxing).
