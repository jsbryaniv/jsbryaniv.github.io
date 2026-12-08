---
date: 2026-12-08 12:00:01
layout: post
title: "AWS re:Invent 2026"
subtitle: A fun and informative event!
description: My experience attending AWS re:Invent 2026, including key sessions and takeaways.
category: project
image: assets/coverart_aws_reinvent.png
tags:
  - aws
  - reinvent
  - conference
---

Last week, I got to go to AWS re:Invent 2026 in Las Vegas. Re:Invent is a massive annual conference hosted by Amazon Web Services, where tens of thousands of AI and cloud enthusiasts come together to learn about the latest and greatest technologies and trends in the industry. Here I give a recap of my experience and what I learned.


## First Impressions

First off, I have to say, coming from academia where I attended a lot of scientific conferences, re:Invent was a completely different experience. I was blown away by the scale and spectacle of the event. I used to think it was impressive to get a free pen from a vendor, but at re:Invent, the giveaways and experiences were on an entirely different level. They even had rented out Allegiant Stadium, the NFL stadium, for a performance by Calvin Harris!

Anyway, as much as I'd love to tell you about all the fun things I did at re:Invent, let's dive into what I would consider the buzzword of the year: **Software Factories.** It genuinely seemed like every session and conversation somehow circled back to this concept.


## What is a **software factory**?

Anyone who codes with AI agents knows firsthand how powerful they can be for making software. AI agents are better at coding than even the best humans at this point. However, writing code with AI agents can feel a lot like babysitting because you have to constantly tell them what to do and guide their actions.

The goal of a *software factory* is to reduce the amount of babysitting a human has to do while developing software, allowing AI agents to operate more autonomously and efficiently. Ideally a software factory can continuously monitor the code for issues, immediately fix problems when they arise, generate and review pull requests, and maintain high standards of code quality with minimal human intervention. That's all great in theory, but in practice it's a bit challenging to implement effectively.


## Tips for software factories

Here are my five key takeaways from re:Invent on building a software factory.

### 1. Be outcome-driven

Don't get caught up in the excitement of automation for the sake of automation. Define clear objectives, establish measurable outcomes, and continuously evaluate whether what you're building is actually moving the needle. The goal is to generate value, not simply to generate code.

### 2. Automate dispatch

Rather than manually initiating agent sessions, dispatch agents automatically through scheduled tasks, events, outstanding GitHub issues, or Kanban cards.

Once dispatched, agents should have access to deterministic tools and a knowledge base containing coding standards, documentation, instructions, and common pitfalls. A knowledge base can be as simple as a folder of interconnected Markdown files. A good knowledge base is a massive upfront human time investment but it pays off significantly over time.

### 3. Human attention is the new budget

Agents can scale much more easily than human reviewers. But there is little benefit in generating hundreds of pull requests if you don't have the capacity to review them properly. Throttle agent activity to match the availability of human attention, which has the added benefit of reducing token spend.

Also for simple tasks, a human review might not be necessary at all. If certain agent tasks have a proven track record of success without human oversight, you can start to bypass manual review. I'm not saying that you should do YOLO vibe coding, but you can safely let agents handle routine work while reserving human attention for more complex or high-stakes decisions.

### 4. Quantify trust through quality gates

Set up quality gates for the software development process. Determine what code needs a review or not. For code that doesn't need a human review, try to quantify the level of trust you have in the automated checks and establish metrics to monitor their effectiveness.

One of the coolest ideas I learned about for "quantifying trust" was adversarial testing of code review agents. Many teams would intentionally create agents that make bad code changes or introduce subtle bugs, and then evaluate how well the review agents catch these issues. This approach provides a concrete way to measure the reliability and effectiveness of automated checks. In the end you get a quantitative measure of how much you can trust your automated processes.

### 5. Preserve the human element

The goal should not be to remove humans from the loop entirely. Humans communicate with stakeholders, understand broader business context, and are ultimately accountable for consequential decisions.

There is also tremendous value in having a human provide the final polish, particularly when it comes to design, aesthetics, and user experience.

## What's next?

Overall my experience at AWS re:Invent was amazing! I am extremely motivated and excited to start implementing the ideas and strategies I learned about so that I can ~~impress my bosses and convince them to send me back next year~~ make a meaningful impact in my projects and contribute to the success of my team!

Now regarding software factories, I think that this is actually a really cool concept with a lot of potential. Actually before re:Invent, and before I ever heard the term "software factory", I was already building automated pipelines and tools to streamline the software development process in my own projects. This post was a high-level overview of the tips I learned from re:Invent, but I want to spend the next month showing the full picture, explaining every step of the way.

So my Project of the Month for December will be building a software factory from scratch and documenting each step of the process.

Stay tuned!
