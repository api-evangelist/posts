---
published: true
layout: post
title: 'Machines Beside Us, Not Between Us'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/machines-beside-us-not-between-us.png
date: '2026-12-12 15:00:00 +0000'
author: Kin Lane
tags:
  - apidays
  - Artificial Intelligence
  - AI Agents
  - API Governance
  - Collaboration
---
[Mike Amundsen](https://amundsen.com/) gave a talk at apidays Paris this month called "Thinking With Machines." Mike has been one of the people I learn the most from in the API space for well over a decade, and this talk was less about APIs than about how we think, which turned out to be exactly what I needed to hear in a week where every other conversation was about agents doing the work for us.

## Replacement has a cost we keep paying

Mike opened with customer service, the place where a lot of companies first swapped a person for an AI. His point was that it went badly for reasons that are social and human, not technical. Apply the 80/20 rule: most support calls are easy (reset my password, resend my package), and a small share are hard (you took my money, I want it back). When we automated support, we automated the easy 80%. That left the humans with 100% of the difficult calls, so the work got worse, the quality of the work got worse, and by his account we did not even handle the easy part well. Treating machines as replacements, he argued, has unintended consequences, and they are never good ones.

I see the same pattern in API operations. Teams automate the linting, the docs generation, the easy parts of a review, and then the humans left in the loop only ever see the ugly edge cases, with less context than they had before.

## Licklider, not RUR

From there Mike walked through the history. Vannevar Bush and "As We May Think," a vision of shared knowledge on machines. Karel Čapek's play R.U.R., which gave us the word robot and a century of stories where the machines wipe us out. And J.C.R. Licklider, whose idea of man-computer symbiosis was neither adversarial nor about replacement. In Licklider's framing, computers take on the drudgery, the dangerous work and the heavy calculation, while humans frame problems, propose solutions and think creatively. Mike was clear that the separation is a gradient, not a clean line, but it is the one he wants us to work from.

He sketched a few ways we relate to machines today. There is outsourced work, where we fire off a one-shot prompt and become button pushers, and our skills atrophy the way they would in music or sport without practice. There is the adversarial mode, where we plead and coax the machine and the machine is really leading. There is the hope of using it to learn, which he said tends to be illusory when it all happens on a screen. And there is partnership, where the machine does tasks and the direction, the mission and the creative work stay with people.

## Brainstorm good, refine okay, execute not so good

The part I found most useful was his take on the creative process: brainstorm, refine, execute. AI is good at brainstorming because it finds connections we would not. It is weaker at refining, because it ranks what shows up most often rather than what matters. And for execution, he argued we are using non-deterministic tools to solve deterministic problems, which is a bad idea. Use machines for small, individual problems, not "build me an app while I get a coffee."

He also named what he called the stopping problem. The machine does not know when you have explored enough, so it keeps producing until you are fried. Machines do not feel the cost of slow, effortful thinking the way we do, so we have to bring our own stopping point and be assertive about our time and energy. "More, faster is not a way to get improvement," as he put it.

## Coaches, not forms

His answer is the coach. Mike showed example coaches from his O'Reilly work on [AI-Driven API Design](https://www.oreilly.com/live-events/ai-driven-api-design/0642572169893/0642572497507/). Rather than asking you to fill out forms, they put decisions and trade-offs in front of you, can be informed by your organization's own practices, let you change your mind, and then reach a deliberate stopping point where they ask whether you are ready before moving on to execution. In his demo that ended in a simple working app, with the ability to go back and revisit decisions. He tied this to senior and junior mentoring, including an example from a legal office, and said it builds culture, communication and collaboration. Machines beside us, not between us.

## Engelbart goals

No apidays Paris talk would be complete without Doug Engelbart, and Mike closed by noting the anniversary of the Mother of All Demos on December 9th, and how long it took for those ideas to become common. He proposed new Engelbart-style goals: goal-directed systems that work in the physical world and not only in code, homeostasis or self-regulating systems that can update safely instead of failing in place, and adaptive systems that actually accumulate experience rather than being, in his words, a kind of big compressor. He passed along the Y Combinator line that code is cheap, so sell the outcome, and he asked the room not to get distracted by replacement pitches or apocalyptic stories.

## Where this lands for me

This maps directly onto what I am trying to do with API governance. Most governance tooling today is a form. Fill in the fields, pass the rules, get a score. A Kin Score on [APIs.io](https://apis.io) is useful for telling a provider where they stand, but on its own it does not teach anyone why the trade-offs matter. Mike's coach pattern, decisions and trade-offs, informed by the organization's own practices, with a clear point where exploration stops and execution starts, is a better shape for how governance should show up for the people designing APIs.

It also sharpens how I think about agents. A lot of what I am measuring with agent readiness is whether an API can be safely handed to a machine. Mike's homeostasis point is the other half of that: our systems are archaeological digs of code layered on code, and we are not good at updating them safely. Deterministic contracts like OpenAPI, clear deprecation, and honest rate limits are how we keep the deterministic parts deterministic, so the non-deterministic tools stay on the small problems where they help.

If you want to go deeper, check out Mike's [AI-Driven API Design](https://www.oreilly.com/live-events/ai-driven-api-design/0642572169893/0642572497507/) with O'Reilly. The talk was a good reminder that the point of all this API and agent plumbing is to keep humans doing the thinking.
