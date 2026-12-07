---
layout: post
title: "A Message Delivered Is Not a Message Understood"
description: "Agent protocols make sure messages arrive. Nothing makes sure they land. The first condition of trust, taken apart through one burnt monkey: meaning, intent and standing."
date: 2026-12-07 09:00:00 +0530
author: "Dr. Sanjay K Prasad"
tags: [understanding, agentic-ai]
excerpt_separator: <!--more-->
---

The [last essay]({{ "/articles/2026/12/03/who-let-the-monkey-in/" | relative_url }}) opened with a message about a burnt monkey: *"Sir, the monkey has burnt in the blast furnace!"* It was delivered perfectly. Look closely and it was misunderstood three times over.

The officer heard an animal where the plant meant a piece of equipment. That is a gap in *meaning*. He heard a piece of news, an animal had died, where the messenger wanted to know what to do next. That is a gap in *intent*. And the person being asked was the top man in the company, not a steelmaker. The knowledge to answer sat with the people on the shop floor. That is a gap in *standing*.

All three are failures of understanding, the first of the three conditions trust rests on. This essay stays with the monkey and takes that condition apart, because it is the one AI systems are most likely to assume they already meet.

<!--more-->

## What worked

Start with what went right. The messenger found the officer on the plant floor and reached him, and what he said was a clear, urgent sentence anyone could parse. Connection and structure both worked.

Those are the two things today's agent protocols do well. Linguists call them the technical and syntactic levels: getting the message there, and in a shape the other side can read. When a reliability agent hands a finding to a planning agent, the message arrives intact and well formed, and the protocol reports success.

That report is a delivery receipt. It says nothing about whether the message was understood. The monkey had a perfect delivery receipt.

A [2026 survey of eighteen agent protocols](https://arxiv.org/abs/2604.02369) found them mature at moving and structuring messages, but offering little support for clarification, context alignment or verification. The work of meaning is left to prompts and application code. And as agents move from single assistants to teams of hundreds, the handovers multiply. Every one of them is a place where a monkey can burn.

What has to travel on top of connection and structure for a message to mean the same thing at both ends? Three things, and the monkey failed all three.

## Meaning: which monkey?

To the plant, a *monkey* was a water-cooled part at the slag notch. To the officer, it was an animal. Same word, two things.

Every plant has its monkeys: words with a precise local meaning nobody outside would guess. It has the opposite problem too. The same pump may be `P-101` in the maintenance system, a different tag in the historian, an equipment number in the ERP, and "the north transfer pump" to the operator who has run it for twenty years. All four are correct, and none of the systems knows they mean the same pump.

People in a plant resolve this from common ground built over years: local names, habits, unwritten rules. The engineers around the officer shared that ground; he didn't. An AI system arrives the way the officer did, with none of it. Unless someone gives it the plant's own names for things, and a way to check its words against them, it will hear an animal too.

Get meaning wrong and you get the right analysis on the wrong thing.

## Intent: news, or a call for action?

The messenger wasn't reporting a curiosity. A burnt monkey needs a decision, and he was asking the person in charge what to do. The officer heard news.

Philosophers of language have studied this since the 1960s. J. L. Austin and John Searle showed that every utterance is also an act: an assertion, a request, a promise, a command. You understand a message only when you know which act it is. *"The monkey has burnt"* is grammatically a statement. In that plant, at that moment, it was a request for instructions.

We leave a lot unsaid, and mostly we get away with it. Paul Grice showed why: conversation runs on shared context, and the context fills the gaps. Everyone on the shop floor knew a burnt monkey meant *act now*; nobody needed to say it. Between people who share the context, that is efficient. Between machines, or between a machine and a person, the unsaid has to be said: what kind of act this is, how urgent, and how sure the sender is.

Get intent wrong and two quiet failures follow. A request for a decision gets filed as news, and nothing happens. Or a tentative hypothesis gets passed on as a fact, and something does.

### Commitments: intent you can check

Intent can be made visible. Older work on agent communication tried to define meaning by what each agent believed, and ran into an obvious wall: nobody can inspect another agent's beliefs. The computer scientist Munindar Singh argued in 1998 for a better footing. Tie meaning to commitments that are public and checkable.

Imagine the monkey exchange done that way. The messenger states what happened and what he is asking for: *the monkey at the slag notch has burnt through; I need a decision on replacing it.* The answer, from someone entitled to give it, is a commitment: *replace it before the end of the shift and report back when it's done.* That commitment has an owner, a deliverable and a deadline. Anyone can check whether it was kept.

Plants already run on this. Permits and work orders are commitments with owners and deadlines. A handover between agents can work the same way: record what was asserted, asked and promised, not what each side privately thought.

## Standing: whose call is it?

The officer had the title. The question came to him, probably just because he was the senior person on the tour. The plant manager and the chief engineer were standing beside him. They had both the knowledge and the standing to decide.

Searle described this kind of fact neatly: *X counts as Y in context C*. A signature counts as an approval only when the right person signs, in the right role, for the right kind of work. The same words from someone else are just words. The officer's answer, whatever it had been, would have counted for less than the chief engineer's.

Plant people have always known that rank and standing are different things, and they have fun with it. When I joined a mining company as a Junior Executive Trainee (JET, an acronym we were rather proud of), the first warning from our managers had nothing to do with mining. Operators had a favourite prank for new executives and engineering interns. They would come over, all deference: *"Sir, you are the officer, you are the highly educated engineer. Please guide us."* Then they would hand over a technical problem and watch the newcomer confidently get it wrong. The advice was simple: smile, and move on.

The words were a request for guidance. The act was a test. And the person being asked had the title but not the standing to answer.

This is where understanding meets authority, the subject of a later essay.

<figure style="margin:2.2rem 0;">
<svg viewBox="0 0 760 360" role="img" aria-labelledby="layers-title" style="width:100%;height:auto;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',Helvetica,Arial,sans-serif;">
<title id="layers-title">Five layers a message passes through, illustrated with the burnt monkey. Below the line, what agent protocols handle and what worked: connection (the messenger reached the officer) and structure (a well-formed sentence). Above the line, what agent protocols don't handle and what failed: meaning (equipment, not an animal), intent (asking what to do, not reporting news) and standing (the title, but not the knowledge to decide).</title>
<text x="380" y="14" text-anchor="middle" font-size="10" letter-spacing="1.5" fill="var(--faint,#8b93a1)">WHAT FAILED · WHERE THE INDUSTRIAL RISK SITS</text>
<g>
<rect x="60" y="24" width="640" height="54" rx="6" fill="var(--accent-light,#eef2f7)" stroke="var(--accent,#1e3a5f)" stroke-width="1"/>
<text x="84" y="47" font-size="12.5" font-weight="600" fill="var(--ink,#1a1f2b)">Standing</text>
<text x="84" y="65" font-size="11" font-style="italic" fill="var(--muted,#5b6472)">Whose call is it? The officer had the title, not the knowledge to decide.</text>
</g>
<g>
<rect x="60" y="86" width="640" height="54" rx="6" fill="var(--accent-light,#eef2f7)" stroke="var(--accent,#1e3a5f)" stroke-width="1"/>
<text x="84" y="109" font-size="12.5" font-weight="600" fill="var(--ink,#1a1f2b)">Intent</text>
<text x="84" y="127" font-size="11" font-style="italic" fill="var(--muted,#5b6472)">News or a call for action? The messenger was asking what to do next.</text>
</g>
<g>
<rect x="60" y="148" width="640" height="54" rx="6" fill="var(--accent-light,#eef2f7)" stroke="var(--accent,#1e3a5f)" stroke-width="1"/>
<text x="84" y="171" font-size="12.5" font-weight="600" fill="var(--ink,#1a1f2b)">Meaning</text>
<text x="84" y="189" font-size="11" font-style="italic" fill="var(--muted,#5b6472)">Which monkey? A water-cooled part at the slag notch, not an animal.</text>
</g>
<line x1="60" y1="216" x2="700" y2="216" stroke="var(--border,#e3e6ea)" stroke-width="1.5" stroke-dasharray="5 4"/>
<text x="380" y="234" text-anchor="middle" font-size="10" letter-spacing="1.5" fill="var(--faint,#8b93a1)">WHAT WORKED · WHAT AGENT PROTOCOLS HANDLE</text>
<g>
<rect x="60" y="242" width="640" height="50" rx="6" fill="var(--bg-subtle,#f6f7f9)" stroke="var(--border,#e3e6ea)"/>
<text x="84" y="263" font-size="12.5" font-weight="600" fill="var(--muted,#5b6472)">Structure</text>
<text x="84" y="280" font-size="11" font-style="italic" fill="var(--faint,#8b93a1)">Can we read each other's messages? A well-formed sentence.</text>
</g>
<g>
<rect x="60" y="300" width="640" height="50" rx="6" fill="var(--bg-subtle,#f6f7f9)" stroke="var(--border,#e3e6ea)"/>
<text x="84" y="321" font-size="12.5" font-weight="600" fill="var(--muted,#5b6472)">Connection</text>
<text x="84" y="338" font-size="11" font-style="italic" fill="var(--faint,#8b93a1)">Can we find and reach each other? The messenger reached the officer.</text>
</g>
</svg>
<figcaption style="font-size:0.82rem;color:var(--muted,#5b6472);text-align:center;margin-top:0.6rem;">The monkey passed the bottom two layers and failed the top three. Linguists call these the technical, syntactic, semantic, pragmatic and institutional levels.</figcaption>
</figure>

## Ask, don't guess

Looking back, what strikes me most is that the officer didn't ask. He guessed, and then acted on the guess with a question about gates and permissions.

Three short questions would have closed all three gaps: *"Which monkey?"*, *"What do you need?"* and *"Whose call is it?"* The answers would have fixed the meaning, revealed the intent, and made it obvious who should decide.

The psychologists Herbert Clark and Susan Brennan made this point about human conversation in 1991. People don't treat a message as understood when it arrives, but when there is evidence that it landed: a nod, a read-back, a clarifying question. Plant people do this by instinct; a good shift handover is full of read-backs. Machines don't, unless someone makes them.

That doesn't mean every message must be precise. An engineer working through a problem needs room to wander, and so does an agent. Ambiguity is fine while you explore. It has to be gone before anyone acts.

## What this means for industrial agents

Put agents on both ends of the monkey message, a monitoring agent that spots the burn and a maintenance agent that plans the response, and every gap is still there. The difference is that nobody on the shop floor is around to notice. So the checks people do by instinct have to be done on purpose, at least at the handovers that matter.

**Resolve every reference before it moves.** The sending agent checks each asset, unit and scale against the plant's shared vocabulary before the message leaves. "Monkey" resolves to one specific part at one slag notch on one furnace. Anything that doesn't resolve is flagged, not passed on.

**Detect intent at both ends, and compare.** The sender states what kind of act the message is (information, recommendation, request or order) and how sure it is. The receiver works out, independently, what it thinks it has been sent. If the two disagree, the handover stops. That comparison is what would have caught the officer: the messenger sent a request, he received news.

**Check standing.** May this sender ask for this? May this receiver act on it, or only pass it on? Is this a recommendation, or an approval from someone entitled to give one?

**Measure ambiguity against a tolerance set by the goal.** An agent exploring a hypothesis can live with a lot of ambiguity. An agent about to raise a work order on a blast furnace can live with almost none. When ambiguity exceeds the tolerance, the agent goes back with a clarifying question rather than guessing: first to the shared vocabulary, then to the sender, then to a person. The cost of being wrong sets how far it has to go.

**Read back, and close the loop.** At critical handovers the receiver says back what it understood, and the sender confirms it. Any commitment that comes out of the exchange stays open until someone can show it was kept.

Most AI platforms already add safeguards: limiting an agent's tools, checking its permissions, catching an injected instruction. Those matter, but they miss this failure. Safety rules stop an agent doing the wrong thing. They don't stop two parties doing the right thing to the wrong asset.

None of this needs a smarter model. It needs agents that treat understanding as something to be established and checked, not assumed. A misunderstanding has no villain. Every component works. Every message arrives. The monkey arrived perfectly.

Understanding is the first condition. The next essay takes the second: once a message is understood, is what it says true, and true *here*?

[Subscribe via RSS]({{ "/feed.xml" | relative_url }}) to follow along, or see the whole of [Volume II]({{ "/volume-ii/" | relative_url }}).

---

<small>**Sources.** Austin, J. L. (1962), *How to Do Things with Words*. Searle, J. R. (1969), *Speech Acts*, and (1995), *The Construction of Social Reality*. Grice, H. P. (1975), "Logic and conversation". Clark, H. H. and Brennan, S. E. (1991), "Grounding in communication". Singh, M. P. (1998), "Agent communication languages: rethinking the principles", *IEEE Computer*. Yuan, D. et al. (2026), "Beyond message passing: a semantic view of agent communication protocols", arXiv:2604.02369.</small>
