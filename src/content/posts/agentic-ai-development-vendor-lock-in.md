---
title: "AI vendor lock-in: don’t build the factory around the hammer"
date: 2026-12-27T01:20:00+01:00
slug: agentic-ai-development-vendor-lock-in
permalink: /2026/12/27/agentic-ai-development-vendor-lock-in/
description: "In agentic AI development, the way of working is the vendor lock-in. How to keep it with your app and choose freely between cloud, open source and local AI."
categories:
  - director-driven-development
tags:
  - ai-coding-agents
  - data-sovereignty
  - director-driven-development
  - local-ai
  - open-source
  - openclaw
  - vendor-lock-in
author: Vikingur Saemundsson
image: /wp-content/uploads/2026/12/director-driven-development-openclaw.png
imageAlt: "You, the director, talk to one agent in OpenClaw on your computer. It leads a builder, a reviewer and a researcher, uses AI models you choose, and every command is checked by the framework's plugin. The agents work in your app's folder, saved in git, which holds the app, the rules, skills and task list, and the check."
imageCaption: "Director-Driven Development with OpenClaw: the way of working is saved with the app, and the tool and the AI models around it can be replaced."
---

Picture a company that has gone all in on agentic AI development. It took a year. The agents write the code, test it and prepare the releases. The teams have built their own commands, integrations and routines around them, and nobody works the old way any more. It is faster than anything they had before.

Then something changes, and it isn't the company's doing. Perhaps the vendor has a new billing model, and next year's cost is suddenly twice what was budgeted. Perhaps a new regulation says that the code can no longer be sent where it is sent today. Either way, somebody has to ask: what would it take to switch to another vendor?

The room goes quiet.

## Now we are renting the developers too

People talk about changing AI coding agent as if it were a setting. Swap Claude Code for something else, log in, carry on. That is true on the first day. It isn't true after a year.

By then the tool is no longer just a tool. It is how the company works. The instructions, the bespoke commands, the integrations and the approvals were all built to fit one product. So were the habits. And much of the history, why something was built the way it was, sits in conversations inside that product.

The model is the easy part to replace. **The way of working is the real vendor lock-in.** Nobody forced it on you. You built it yourself, one convenient step at a time, on land that belongs to somebody else. If the price doubles or the terms change, what you risk is the ability to change your own systems.

In March I argued that [sovereignty is about control and not about geography](/2026/03/18/what-sovereignty-actually-means-in-the-public-cloud/). Who is in control, who can get in, and what do you depend on to keep running? AI doesn't get an exemption from that discussion. Code is company data, and it has to go through the same data privacy and compliance questions as everything else. Most companies already do this when they decide which AI tools are allowed. But approving a tool answers whether you may use it. It doesn't answer whether you can stop.

If you build a factory to make chairs, you don't design it around the hammer. You design the process, from timber to finished chair, and give the hammer its place in the step where it is needed. When a better hammer comes along, you swap it, and the factory keeps making chairs.

**In AI development, many are building the factory around the hammer.**

The solution? Build the way of working around your application instead of around the tool. That is the idea behind [Director-Driven Development](/2026/10/07/director-driven-development/), my own workflow for building software with AI. The plan, the decisions, the rules and the quality checks are files that live with the app, in your repository. They belong to the app, and they go where the app goes. Even if you stop using my workflow, what remains is plain text that anyone can read.

Until now that idea had a weak spot: the workflow had only been built and tested for Claude Code. That has changed. It now has native support for the open source alternative OpenClaw as well, with cloud models or with models on your own hardware. An app built with Director-Driven Development stays under your control, whichever service you use to build it.

## Vendor lock-in: we have seen this film before

If this sounds like a theoretical risk, look at how often it has already happened.

**Adobe, 2013.** You used to buy a Photoshop licence once and use it for as long as you liked. Then Adobe [stopped making new versions to buy](https://www.theverge.com/2013/5/6/4305640/adobe-moves-exclusively-to-creative-cloud-subscription-model), and from there on the only way forward was a subscription. An entire profession had its files, its skills and its daily work in those programs. Many complained loudly. Then they paid.

**VMware, 2023.** Broadcom bought the company that a large part of the world's data centres run on. It ended the perpetual licences and packed the products into subscription bundles. European cloud providers have [reported price increases of 800 to 1,500 percent](https://www.theregister.com/2025/05/22/euro_cloud_body_ecco_says_broadcom_licensing_unfair). Broadcom disputes the criticism. The customers still had to choose between paying and rebuilding their foundations in a hurry.

**Claude, April 2026.** Many developers ran OpenClaw on their Claude subscriptions, until the subscription [no longer covered it](https://www.computerworld.com/article/4154440/anthropic-cuts-openclaw-access-from-claude-subscriptions-offers-credits-to-ease-transition-2.html). A setup that worked on Friday had a different price on Saturday. The rules have [been revised since](https://support.claude.com/en/articles/15036540-use-the-claude-plan-usage-limits), which rather proves the point.

None of these companies did anything unusual. That is what should worry you. With every subscription and every SaaS product, the vendor sets the price, the terms and the lifetime, and you get an email. **If a vendor can change how your business works by updating its terms, you are not in control of your IT systems. They are not sovereign. You are renting them, and everything you have built on top.**

What decides how much vendor lock-in hurts is one thing only: how hard it is for you to leave.

## Claude Code in the enterprise: good, expensive and closed

"But the big vendors have the best tools." They do. Claude Code is the best I have used, and I as a developer have no immediate plan to stop using it. Two things still make it a hard sell in a boardroom.

**The first is the bill.** AI agents are paid for by consumption, and consumption is hard to predict. I [measured three of my own projects](/2026/10/19/what-directing-ai-agents-costs/) to find out what they really cost. Uber's technology chief said this spring that the company's AI budget for the whole year was [gone in four months](https://www.itpro.com/technology/artificial-intelligence/ubers-eye-watering-ai-bill-shows-enterprises-are-still-measuring-ai-success-through-consumption-rather-than-outcomes-and-its-warping-our-perception-of-roi-and-productivity). In a survey by Cloudera, 89 percent of organisations had [scaled back or redesigned their AI plans](https://www.itpro.com/uk/technology/artificial-intelligence/ais-price-tag-is-starting-to-shape-its-path-through-the-enterprise-89-percent-of-enterprises-have-scaled-back-ai-deployments-over-token-costs-and-theyre-still-struggling-to-track-spending) because of what the tokens cost. Businesses can live with expensive. What they can't live with is expensive and unpredictable.

**The second is trust.** You send your code to an API and get an answer back. What happens in between is a black box, and what you have to go on is a contract. For many companies that is enough. In defence, healthcare, finance and the public sector it often isn't, and it shouldn't have to be. These industries have trusted large corporations before, and some of them are still cleaning up after that misplaced trust.

## What DORA, NIS2 and the Data Act say about your suppliers

For many organisations, a way out is not optional. European regulation now covers how you depend on your suppliers, what it takes to leave them, and what you must have in place before you need to.

- **DORA** requires financial companies to have [exit strategies](https://www.springlex.eu/packages/dora/dora-regulation/article-28/) for ICT services behind critical or important functions. The plans must be documented, tested, and possible to carry out without disrupting the business.
- **NIS2** makes [the security of the supply chain](https://www.nis-2-directive.com/NIS_2_Directive_Article_21.html) your responsibility, down to your direct suppliers and how they develop their software.
- **The Data Act** bans [charges for switching cloud provider](https://digital-strategy.ec.europa.eu/en/factpages/data-act-explained) from 12 January 2027.
- **The European Commission** has [proposed a common framework](https://digital-strategy.ec.europa.eu/en/news/commission-proposes-tech-sovereignty-package-strengthen-europes-digital-autonomy-and-resilience) for judging how sovereign a cloud or AI service is.

Which of these apply to you depends on your business. The last one is still a proposal, while the others are already law. The direction is the same in all of them, and AI development tools are suppliers like any other. If you need an exit plan for your data centre, you should have one for the service that writes your code.

## I built the tool I needed, and it runs on local AI

Everyone depends on something, and I am no exception. The point is to choose what.

I evaluated the [industry standards for agentic development](/2026/10/21/ddd-among-ai-coding-workflows/) and found them all lacking. That is why I built Director-Driven Development. I decide what gets built, AI agents build it, and nothing is done until it has passed a check.

I started on Claude Code. But I also wanted to run the same way of working on my own hardware, because not all work is the same. Some of it is urgent, and then the cloud is worth every penny. A lot of it isn't.

Take my vacation. I have a powerful computer at home that is normally used for gaming, and when I'm away nobody is playing on it. It just stands there. It might as well build a few tasks a day. I still have my phone with me, so I can see what got done, answer a question and approve the next step, and then get on with my vacation. The same goes for an ordinary Tuesday when my allowance is about to run out, and for the long list of tasks that are worth doing but in no hurry.

If you have a gaming computer, you may already own the capacity for local agentic development, and it is idle most of the day. Why not put it to work?

That is what the support for [OpenClaw](https://github.com/openclaw/openclaw), an open source AI assistant, makes possible. **OpenClaw is built for teams as well as individuals: one person can run it on a laptop, and a whole team can share it, with roles, from the chat they already use.** It belongs to an independent foundation, it has no paid tier, and it lets you swap the model underneath without changing anything else.

I have tested the whole chain on my own physical hardware, with an open model that anyone can download. The model, the agents and the code all ran locally, and no third-party cloud service did any of the AI work. And because everything that matters lives with the app, the same project can be worked on from both sides: Claude Code on Monday, a local model over the weekend, one task list.

I have learned a lot from tools that other people chose to share, so I share mine. Director-Driven Development is open source, and so is what I learn along the way: the documentation, the mistakes and the measurements. There is [a guide](https://freakling.github.io/Director-Driven-Development/how-to/start-openclaw/) that takes you through the setup step by step. Use it with a large cloud model, with a European provider if your requirements call for one, or with a model of your own, so that nothing you tell it has to leave the building.

## "OpenClaw is not as good as Claude Code"

I've heard it, you've probably heard it too, and it's true. Out of the box, OpenClaw is not as good as Claude Code at building software. A better model helps less than you would think. People who run it with the best cloud models tell the same story: it is too eager. Ask for one thing and it starts on three. It loses focus, and you are left wondering what it changed, and why.

I have seen it myself. When I set up my own project, OpenClaw's standard agent twice committed changes to the code base without asking me first.

The reason is simple. OpenClaw is made to be a personal assistant that helps with anything. Claude Code is made for one job. So we stopped asking the assistant to behave like a developer, and took it apart instead.

- **We stripped out what makes it an assistant.** For these agents, its own personality, its own instructions and its own memory are switched off. The project's rules, plans and decisions take their place.
- **We split it up.** One agent became four with different jobs. The one that builds sees one task at a time, so there is nothing else to be eager about. The one that reviews has no tool for changing files.
- **We put a guard in front of it.** Every command and every file change is checked before it happens. Some are refused. Pushing to the main branch or publishing a release waits until a person says yes.
- **We made it prove its work.** Code has to pass the project's check before it is saved. A new model has to pass a test of its own before it may change any files, unless you decide otherwise.

What is left is the same controlled way of working that Director-Driven Development gives you in Claude Code: the same rules, the same task list, the same approvals and the same check. The model decides how fast and how clever it is. It no longer decides how the work is done.

So yes, OpenClaw is not as good as Claude Code. **OpenClaw with Director-Driven Development is a different matter, and that is the comparison you should make.**

## "So now you're independent?"

No, and be careful with anyone who promises you that. The model was trained by somebody else. The graphics cards come from a handful of companies. When you run it yourself, there is nobody else to call when it stops.

But there is a difference between a dependency you have chosen and can replace, and one you discover when the email arrives. Sovereignty was never about having no suppliers. It is about being able to say no to one of them. How far you need to go is up to you, all the way to [running fully disconnected](/2026/04/22/sovereign-cloud-part-3-disconnected-operations/).

## My challenge to you

> **Take one small task this month, and let a team build it without your usual AI vendor. Use another tool and another model.**

Either it works, and you have an alternative you didn't know about.

Or it doesn't, and you have found out who is really in control of your development, while it is still only an exercise.
