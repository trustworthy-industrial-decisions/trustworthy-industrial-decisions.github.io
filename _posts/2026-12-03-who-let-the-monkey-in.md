---
layout: post
title: "Who Let the Monkey In?"
description: "A blast-furnace story about a burnt monkey, and what it says about trusting AI. Trust is not something you check first. It comes last, once understanding, grounding and authority all hold."
date: 2026-12-03 18:00:00 +0530
author: "Dr. Sanjay K Prasad"
tags: [understanding, grounding, grounded-reasoning, authority, trust, who-signs, governed-decision-layer, agentic-ai, accountability]
excerpt_separator: <!--more-->
---

My first job after engineering was in the steel industry. That is where I first heard this story, during my induction as a management trainee.

In an earlier era, some large public-sector steel plants in India were headed by senior government officers. They brought considerable administrative and managerial experience, though not specialist metallurgical training.

One such officer was on a plant tour when someone rushed up to him with an urgent message:

*"Sir, the monkey has burnt in the blast furnace!"*

The officer was understandably alarmed. He immediately asked: *"Who allowed the monkey inside the plant?"*

What he did not know was that, in blast-furnace language, the *monkey* is a water-cooled part at the slag notch, the opening through which slag is tapped from the furnace. It was the equipment that had burnt through, not an animal.

<!--more-->

The engineers and operators knew exactly what had happened. The officer, the person in charge, had heard the same words through an entirely different frame of reference.

Plant folks enjoyed this story, and told it as a case for putting technocrats in charge. But there is a more serious point in it, and this volume is built on that point.

## Three conditions, one outcome

Two things went wrong in that exchange, and neither had anything to do with accuracy. The message was true.

**The first was understanding.** The same words meant very different things to people with different knowledge and mental models. Nobody lied, and nobody was careless. The message was delivered accurately and understood wrongly. It was misunderstood twice, in fact: once in what the words meant, and once in what the message was for. The officer heard a report. The messenger was asking for an instruction.

The officer's question gave it away. Whatever he had in mind, whether finding out who left the gates open or treating it as a nuisance, like a stray animal dying in the garden, *who allowed the monkey inside?* was a question about a different event. Anyone who understood the message would have asked something else entirely: what does this mean for the furnace, and what do we do now? When you misunderstand, you don't only get the wrong answer. You ask the wrong question.

<figure style="margin:2.2rem 0;">
<svg viewBox="0 0 760 246" role="img" aria-labelledby="monkey-title" style="width:100%;height:auto;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',Helvetica,Arial,sans-serif;">
<title id="monkey-title">One message, delivered intact and misunderstood twice. "Sir, the monkey has burnt!" To the messenger, the word meant a water-cooled part at the slag notch; to the officer, an animal. The messenger was asking for an instruction; the officer heard a piece of news. The messenger's next question was what this means for the furnace; the officer's was who let the monkey in.</title>
<defs>
<marker id="monkey-arrow" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L8,4 L0,8 z" fill="var(--faint,#8b93a1)"/></marker>
</defs>
<rect x="230" y="6" width="300" height="34" rx="17" fill="var(--bg-subtle,#f6f7f9)" stroke="var(--border,#e3e6ea)"/>
<text x="380" y="28" text-anchor="middle" font-size="13" font-style="italic" fill="var(--ink,#1a1f2b)">“Sir, the monkey has burnt!”</text>
<line x1="320" y1="40" x2="214" y2="64" stroke="var(--faint,#8b93a1)" stroke-width="1.5" marker-end="url(#monkey-arrow)"/>
<line x1="440" y1="40" x2="546" y2="64" stroke="var(--faint,#8b93a1)" stroke-width="1.5" marker-end="url(#monkey-arrow)"/>
<text x="200" y="82" text-anchor="middle" font-size="10" letter-spacing="1.5" fill="var(--faint,#8b93a1)">WHAT THE MESSENGER MEANT</text>
<text x="560" y="82" text-anchor="middle" font-size="10" letter-spacing="1.5" fill="var(--faint,#8b93a1)">WHAT THE OFFICER HEARD</text>
<g>
<rect x="40" y="96" width="320" height="42" rx="6" fill="var(--accent-light,#eef2f7)" stroke="var(--accent,#1e3a5f)" stroke-width="1"/>
<text x="52" y="111" font-size="9" letter-spacing="1.5" fill="var(--faint,#8b93a1)">THE WORD</text>
<text x="52" y="128" font-size="12.5" fill="var(--ink,#1a1f2b)">a water-cooled part at the slag notch</text>
<rect x="400" y="96" width="320" height="42" rx="6" fill="var(--amber-bg,#fdf6e8)" stroke="var(--border,#e3e6ea)"/>
<text x="412" y="111" font-size="9" letter-spacing="1.5" fill="var(--faint,#8b93a1)">THE WORD</text>
<text x="412" y="128" font-size="12.5" fill="var(--amber-text,#8a5a00)">an animal</text>
</g>
<g>
<rect x="40" y="146" width="320" height="42" rx="6" fill="var(--accent-light,#eef2f7)" stroke="var(--accent,#1e3a5f)" stroke-width="1"/>
<text x="52" y="161" font-size="9" letter-spacing="1.5" fill="var(--faint,#8b93a1)">THE PURPOSE</text>
<text x="52" y="178" font-size="12.5" fill="var(--ink,#1a1f2b)">asking for an instruction</text>
<rect x="400" y="146" width="320" height="42" rx="6" fill="var(--amber-bg,#fdf6e8)" stroke="var(--border,#e3e6ea)"/>
<text x="412" y="161" font-size="9" letter-spacing="1.5" fill="var(--faint,#8b93a1)">THE PURPOSE</text>
<text x="412" y="178" font-size="12.5" fill="var(--amber-text,#8a5a00)">passing on a piece of news</text>
</g>
<g>
<rect x="40" y="196" width="320" height="42" rx="6" fill="var(--accent-light,#eef2f7)" stroke="var(--accent,#1e3a5f)" stroke-width="1"/>
<text x="52" y="211" font-size="9" letter-spacing="1.5" fill="var(--faint,#8b93a1)">THE NEXT QUESTION</text>
<text x="52" y="228" font-size="12.5" font-style="italic" fill="var(--ink,#1a1f2b)">What does this mean for the furnace?</text>
<rect x="400" y="196" width="320" height="42" rx="6" fill="var(--amber-bg,#fdf6e8)" stroke="var(--border,#e3e6ea)"/>
<text x="412" y="211" font-size="9" letter-spacing="1.5" fill="var(--faint,#8b93a1)">THE NEXT QUESTION</text>
<text x="412" y="228" font-size="12.5" font-style="italic" fill="var(--amber-text,#8a5a00)">Who let the monkey in?</text>
</g>
</svg>
<figcaption style="font-size:0.82rem;color:var(--muted,#5b6472);text-align:center;margin-top:0.6rem;">Delivered once, misunderstood twice: in what the word meant, and in what the message was for.</figcaption>
</figure>

**The second was authority, and it is a different matter altogether.** Being in charge did not mean the officer understood what was happening under his responsibility. And the operators who understood it perfectly did not, by understanding it, gain the authority to decide what happened next. Authority is more than position: it means being competent for the decision, entitled to make it, and answerable for it.

**The third condition is one the story got right: grounding.** Something had burnt, and it was the monkey. The facts were sound. Grounding is also where most of the talk about trustworthy industrial AI goes: is the output accurate, backed by evidence, reasoned from how the plant works? That matters a great deal. But it is one condition out of three.

Trust isn't a fourth box to tick. It's what you get when all three hold. And we trust decisions, not models: this output, on this asset, acted on by this person. The model is one input. Ask *should we act on this?* before the other three are settled, and the conversation goes round in circles, because trust is being asked to carry weight that belongs elsewhere.

## Understanding: do we mean the same thing?

A message delivered is not a message understood.

Every plant has its monkeys: words that carry a precise local meaning nobody outside would guess. And ordinary words carry more weight than they seem to. Which asset, exactly? *Critical* on which scale? Is the message news, a request, or an order? How sure is the sender? Is the sender even allowed to ask?

In a plant, most of this gets sorted out by context people have built up over years: local names, habits, unwritten rules. Much of it lives in the heads of the people who have been there longest. An AI system has none of that unless someone builds it in.

Now put agents on both ends of a handover: one finding a problem, another planning the work. The message arrives intact and well formed, and the protocol reports success. Modern agent protocols can carry a great deal of structure: schemas, task descriptions, context. But encoding meaning is not the same as sharing it. Two agents can exchange perfectly valid messages and still read a different asset, a different risk scale or a different intent into them.

Ambiguity isn't always bad. During an investigation it helps; you want room to wander. It becomes dangerous once it reaches action. So keep ambiguity while exploring, and resolve it before acting. And when a system doesn't understand, it should ask rather than guess, the way a good operator would.

## Grounding: is it true, and true here?

Grounding is the condition Volume I spent most of its time on, so a short reminder will do.

A grounded output rests on real, sourced facts, not on what sounds right. Its reasoning runs from mechanism, not just from pattern: correlation runs the dashboard, causation runs the plant. And it holds *here*. This is the step industrial AI most often skips. A model built on other plants, other equipment and other operating conditions still has to show that its evidence applies to this site, this asset and this regime. Engineers rarely trust a model built somewhere else, and they are right not to until it has shown that.

## Authority: who may act, and who answers for it?

Industry worked out authority long before AI arrived. An inspector is certified for particular techniques. A permit holder signs for particular work. A delegation-of-authority matrix says who may approve what, up to what limit. Competence is proven before authority is granted, and authority is narrowed or withdrawn after a change or a failure. There is separation of duties too. When I was a safety officer, I could not sign production reports. When I was the production manager, I could not certify safety.

AI systems mostly sit outside that system. They act through service accounts, with permissions set once at configuration and rarely revisited. That is access, not authority. Access says what a system *can* reach. Authority says what it *may* commit, who granted that, within what limits, and who answers when it goes wrong.

Consider a system that reviews a relief valve's test history and recommends deferring the next test by six months. The deferral goes in through a system account and is approved by a planner working through a queue of forty similar items. Then an audit asks who authorised deferring a safety-critical test, and the answer is a service account and a planner who was never entitled to approve it. Nothing untoward happened, and the deferral may even have been the right call. But a good outcome does not make the commitment legitimate. And the same path will carry the next decision, including the one that is wrong.

We don't need a separate regime for agents. They should work inside the authority framework that already exists, though not under the same accountability model: an agent cannot answer for a decision the way an engineer can. So what an agent may do is delegated explicitly, one kind of action at a time, bounded by demonstrated capability and by risk, and always traceable to the people who granted it. Authority belongs to the delegation, not to the agent. The same separation of duties should hold too: the system that proposes an action should not be the one that approves it. A good track record can justify widening it; it never makes the agent the one who answers. Nothing grants itself authority. And some authority is never delegated at all. Whatever creates, changes or bypasses a safety barrier is signed by a person.

## Trust: what the three add up to

Trust, in an engineering sense, is **the willingness to commit under residual uncertainty that cannot reasonably be eliminated**. Uncertainty never reaches zero in a plant: sensors drift, models generalise, conditions change between shifts. Engineering trust does not mean removing that uncertainty. It means making the willingness to commit *warranted*: people act on an output without re-deriving it, and they are right to.

Understanding, grounding and authority are what warrant it, and each is a different kind of work. Understanding needs shared context and explicit meaning. Grounding needs evidence that holds in this situation. Authority needs a governed link between capability, permission and accountability. No single model answers all three, and passing one does not pass the others. An agent can understand a request perfectly, hold legitimate authority to act on it, and still be wrong.

<figure style="margin:2.2rem 0;">
<svg viewBox="0 0 760 236" role="img" aria-labelledby="pillars-title" style="width:100%;height:auto;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',Helvetica,Arial,sans-serif;">
<title id="pillars-title">Trust, a warranted willingness to commit, rests on three conditions. Understanding: do we mean the same thing? (meaning, intent, shared context). Grounding: is it true, and true here? (evidence, reasoning, applies here). Authority: who may act, and who answers for it? (competence, delegation, accountability). All three, or there is nothing to trust.</title>
<rect x="30" y="8" width="700" height="52" rx="6" fill="var(--accent,#1e3a5f)"/>
<text x="380" y="31" text-anchor="middle" font-size="14" font-weight="600" fill="#ffffff">Trust</text>
<text x="380" y="49" text-anchor="middle" font-size="10.5" fill="#ffffff" opacity="0.85">a warranted willingness to commit</text>
<g>
<rect x="50" y="68" width="200" height="124" rx="6" fill="var(--accent-light,#eef2f7)" stroke="var(--accent,#1e3a5f)" stroke-width="1"/>
<text x="150" y="94" text-anchor="middle" font-size="12.5" font-weight="600" fill="var(--ink,#1a1f2b)">Understanding</text>
<text x="150" y="118" text-anchor="middle" font-size="11" font-style="italic" fill="var(--muted,#5b6472)">Do we mean</text>
<text x="150" y="133" text-anchor="middle" font-size="11" font-style="italic" fill="var(--muted,#5b6472)">the same thing?</text>
<text x="150" y="163" text-anchor="middle" font-size="10" fill="var(--faint,#8b93a1)">meaning · intent</text>
<text x="150" y="177" text-anchor="middle" font-size="10" fill="var(--faint,#8b93a1)">shared context</text>
</g>
<g>
<rect x="280" y="68" width="200" height="124" rx="6" fill="var(--accent-light,#eef2f7)" stroke="var(--accent,#1e3a5f)" stroke-width="1"/>
<text x="380" y="94" text-anchor="middle" font-size="12.5" font-weight="600" fill="var(--ink,#1a1f2b)">Grounding</text>
<text x="380" y="118" text-anchor="middle" font-size="11" font-style="italic" fill="var(--muted,#5b6472)">Is it true,</text>
<text x="380" y="133" text-anchor="middle" font-size="11" font-style="italic" fill="var(--muted,#5b6472)">and true here?</text>
<text x="380" y="163" text-anchor="middle" font-size="10" fill="var(--faint,#8b93a1)">evidence · reasoning</text>
<text x="380" y="177" text-anchor="middle" font-size="10" fill="var(--faint,#8b93a1)">applies here</text>
</g>
<g>
<rect x="510" y="68" width="200" height="124" rx="6" fill="var(--accent-light,#eef2f7)" stroke="var(--accent,#1e3a5f)" stroke-width="1"/>
<text x="610" y="94" text-anchor="middle" font-size="12.5" font-weight="600" fill="var(--ink,#1a1f2b)">Authority</text>
<text x="610" y="118" text-anchor="middle" font-size="11" font-style="italic" fill="var(--muted,#5b6472)">Who may act, and</text>
<text x="610" y="133" text-anchor="middle" font-size="11" font-style="italic" fill="var(--muted,#5b6472)">who answers for it?</text>
<text x="610" y="163" text-anchor="middle" font-size="10" fill="var(--faint,#8b93a1)">competence · delegation</text>
<text x="610" y="177" text-anchor="middle" font-size="10" fill="var(--faint,#8b93a1)">accountability</text>
</g>
<rect x="30" y="200" width="700" height="8" rx="2" fill="var(--bg-subtle,#f6f7f9)" stroke="var(--border,#e3e6ea)"/>
<text x="380" y="228" text-anchor="middle" font-size="11" font-style="italic" fill="var(--muted,#5b6472)">All three, or there is nothing to trust.</text>
</svg>
<figcaption style="font-size:0.82rem;color:var(--muted,#5b6472);text-align:center;margin-top:0.6rem;">Trust is not a fourth check. It is what understanding, grounding and authority add up to.</figcaption>
</figure>

The goal is not high trust. It is **calibrated** trust, where reliance matches reliability. Over-trust is as dangerous as under-trust. Volume I opened on exactly this point: a confident wrong answer costs more than an honest refusal. And how much each condition must establish depends on what it costs to be wrong.

## How each one gets skipped

Each condition has its own way of being faked or quietly skipped.

**Assuming understanding.** Because messages arrive, we assume they land. The monkey arrived perfectly.

**Mistaking fluency for grounding.** A confident, well-written answer is just that. Language models are very good at sounding grounded. Sounding grounded and being grounded are different properties, and only one of them belongs in a decision record.

**Mistaking authority for trust.** A fully authorised action can still be wrong. Sign-off says someone was entitled to commit; it says nothing about whether the content was right. A system that merges the two will eventually approve a confident error through a perfectly valid chain. The officer had organisational authority, and still misread the monkey.

## Who signs, revisited

Volume I ended with a test: *who signs?* When a decision matters, can an engineer put their name on it?

The three conditions sharpen that test. A signature only counts when the signer understood what they were signing, had grounds to sign it, and was entitled to. Without understanding, a signature is a guess with a name attached. Without grounds, it is an opinion with a name attached. Without authority, it is a liability with a name attached.

Volume I went deep on grounding: the engineering knowledge a decision rests on, and the reasoning that connects evidence to conclusion. This volume adds the two conditions around it. The next three essays take all three conditions one at a time: understanding, grounding, and authority.

## The monkey, today

Imagine an AI agent in that plant today.

It might correctly detect that the monkey has burnt. But does it know what a monkey is in this plant? Does it understand what a burnt monkey means for the furnace, the cast, the people standing near the slag notch? When someone rushes up with that message, does it recognise that it is being asked for a decision, not handed a piece of news? And what is it allowed to do about it: initiate a shutdown, recommend a replacement, or simply alert an operator?

The officer had authority without understanding. The operators had understanding without the authority to decide. An agent can easily end up with neither, while sounding as if it has both.

So ask what it understood. Ask what its answer rests on. Ask who may act on it. Only then ask whether to trust it.

Trust comes last.

If you build, operate or sign for industrial AI systems, I would like to hear where this breaks, and I would like to hear your monkeys.

[Subscribe via RSS]({{ "/feed.xml" | relative_url }}) to follow along, or start with [Volume I]({{ "/volume-i/" | relative_url }}).
