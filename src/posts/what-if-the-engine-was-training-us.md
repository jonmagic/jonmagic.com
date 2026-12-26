---
title: What If the Engine Was Training Us?
date: 2026-12-25
tags: [post]
description: Over tea in Tokyo, a friend and I got to wondering how much we'd miss if our agents took all the wrong turns for us.
accent: violet
featured: 1
new: true
---

I just returned from nine days in Japan celebrating my 45th birthday, experiencing the country for the first time, and exploring the sights, sounds, and food with one of my closest friends Harrison who happened to be there visiting at the same time. Harrison and I used to work together at GitHub, and even though we're at different companies now, we still make time every few months to get lost in conversations like these. He can follow me down a weird train of thought, push back when I'm full of it, and throw out an idea I never would have thought of.

Between meals and long walks, we spent most of our time dreaming up things we'd like to build.

<figure>
  <img src="/images/posts/what-if-the-engine-was-training-us/blue-lights.webp" width="1600" height="1143" alt="Trees wrapped in blue lights frame a walkway and an illuminated sign reading 青の洞窟" loading="eager">
  <figcaption>青の洞窟 (Blue Cave) in Shibuya, Tokyo</figcaption>
</figure>

Before leaving for Japan, I'd been teaching [Maxxing](https://github.com/jonmagic/maxxing), an open-source [continuous software engine](/posts/the-engine-runs-now-what/) I'd bootstrapped to work on itself, how to switch between my AI subscriptions as I ran out of usage on each one. On my birthday in Tokyo, I sat down to see how it had done. It had made nearly thirty changes to its own code, passed all of its tests and independent reviews, and then sat idle for two days.

And I couldn't tell you if it had changed a single routing decision to better use my ChatGPT, Claude, and Gemini subscriptions.

I was trying to figure out how to get Maxxing to ask that question without me. Then Harrison started reading my notes over tea, and we ended up somewhere completely different.

## Over tea in Tokyo

The day after my birthday, we went for afternoon tea at the Park Hyatt Tokyo, the hotel where they filmed *Lost in Translation*, sitting high up in The Peak Lounge just below the famous bar. Over tea, I pulled up my notes on the engine problem, complete with diagrams, flowcharts, and even a little simulator. Harrison leaned back and laughed, telling me only I would immediately tie this to industry research and stick simulators in my notes.

He was still on the first bullet point when he stopped me.

He pointed out that normal software development is already a learning loop, and every time I steer one of these engines I'm telling it something I probably didn't know enough to say when I started. You build something, see how it behaves, realize you asked for the wrong thing, and go again. Since agents can explore branches in parallel, he wondered how much of what we normally learn on the twelfth pass we could learn on the first.

I'd spent the previous few weeks trying to figure out how to keep my engines from interrupting me, but this time I was really happy Harrison interrupted me.

Then, right at the same table, we started poking holes in our own idea.

Suppose an engine runs through every wrong turn behind the scenes and hands you the winning answer. You skip weeks of dead ends. What happens six months later when the next hard problem shows up? If the machine jumped straight to the finish line, did you miss the experience that helps you see what comes next?

<figure class="prose-float prose-float--photo">
  <img src="/images/posts/what-if-the-engine-was-training-us/tokyo-skyline.webp" width="1024" height="1435" alt="The Tokyo skyline with mountains in the distance beneath a partly cloudy sunset" loading="lazy">
  <figcaption>The view from The Peak Lounge in Tokyo</figcaption>
</figure>

Drinking our tea, we tried to find a word for what time does to learning. Brewing. Steeping. Even if an agent pulls those old dead ends back up later, looking up an answer and knowing enough to argue with it aren't the same thing.

Later that afternoon, looking out over Tokyo, I told Harrison about the fear I felt getting off the plane and realizing I couldn't read any of the signs. It's one of the reasons I like to spend my first day someplace new figuring things out on my own. I've found the best way for me to get over that initial fear is to tackle it head on.

Harrison pointed out that you also lose some of the magic if you have a guide right out of the gate.

## The dinner that flipped the question

Two nights later, we were at dinner, still kicking around these ideas when the whole question flipped around.

Until then we were treating the software engine as the thing to improve and the human as the driver. Then we started talking about how differently people's brains work. I know how to run my engine because I built it around my own habits, which might be completely wrong for someone else.

What if the same engine, using the same telemetry it already collects to improve software, pointed that loop at the human side instead? What if it could learn how a particular person or pair works and figure out how to help them learn?

We didn't have an architecture for it, and we had no idea how you'd even measure whether a human was learning. We just sat there across the table stuck on that idea.

## Walking right past the post office

The next morning we walked out to mail a stack of postcards, and we hadn't made it a block before we were right back in the previous night's conversation.

One of us finally said out loud what we kept circling around. What if the engine was training the human? If you already have a system that can learn and improve itself, maybe it can help teach people how to work with it too.

Forty seconds later, mid-sentence, we stopped paying attention and walked right past our turn.

We doubled back, followed the map into a shopping center hunting for a post office on the seventh floor, and walked out staring at a money exchange and a tax-free counter.

"This does not look like a post office."

We eventually found it tucked away inside the building once we actually followed all the signs closely, and got the postcards mailed.

## Whose pace is this running at?

<figure class="prose-float prose-float--photo prose-float--left">
  <img src="/images/posts/what-if-the-engine-was-training-us/bamboo-path.webp" width="1024" height="1365" alt="People carrying umbrellas along a path through a towering bamboo grove in Japan" loading="lazy">
  <figcaption>A day earlier in Arashiyama, Kyoto</figcaption>
</figure>

As we kept walking, we got back to Harrison's question over tea. I love letting my software engines work overnight, but if I go to bed on the first pass and wake up on the twelfth, how much did I learn?

Maybe an engine trying to teach me needs to know when to slow down and get me involved.

I'd been measuring how often my engines interrupt me. If I'm having to fix something to keep them running, I'd love to get that number down to zero. But if an engine wants to talk through a few interesting things it discovered overnight, I could spend all afternoon doing that.

I'd been counting both as interruptions.

Somewhere between that walk and lunch, we started calling what we were dreaming up a continuous learning engine.

## Before I headed home

Later that afternoon, we realized we didn't want all of this to fade out once we got back to our regular lives. We wanted to build it together.

We live in different cities and use different tools, and trading ideas over text messages felt like a black hole. We joked that what we really wanted was the agent version of "have my people talk to your people." Let my agents talk to yours, trade notes on what we're exploring, and interrupt us only when one person's discovery might change what the other does next.

After breakfast the next morning, right before heading our separate ways, we pulled up an AI in conversation mode to poke holes in the idea with us.

It threw a question right back at us.

Six months from now, suppose your agents are making substantially better decisions, but neither of you can explain what they've learned. Did your continuous learning engine succeed?

I think we'd both be pretty disappointed if the only thing that learned anything was the engine.

## What I'd like to try next

One of the things I'd love to try is having Maxxing pick an interesting decision it made overnight and walk me through everything it knew at the time, without telling me what it decided or how things turned out.

I'd like to take a crack at it myself first. I'd also love to see what Harrison would do with the same information.

I'm curious how often the three of us would come up with completely different answers, and what we'd learn from each other in the process.

We've spent the last couple of years figuring out how to accelerate software development. I left Japan wondering if we could do the same for human development.
