---
date: 2026-12-14
layout: post
title: "Building a Software Factory — Part I: Designing for Auditability"
subtitle: "December Project of the Month"
description: "Before I put more coding agents to work, I need to make their pull requests easier to review. Here's where my style guide and project knowledge base come in."
category: project
image: assets/coverart_software_factory.png
tags:
  - project-of-the-month
  - software-factory
  - coding-agents
  - code-review
---

Last week, I wrote about [my experience at AWS re:Invent](https://shep4.com/blog/2026/12/aws-reinvent/) and how everyone is talking about "software factories". I was already building my own software factory before I even knew what the term meant. Now that the concept is gaining traction, I figured it would be a good time to share what I've been working on.

So the Project of the Month for December is Project Simple Software Factory! I'll be building a software factory from the ground up, walking through the obstacles I encountered and how I addressed them. By the end of this series, I'll share a working implementation of my Simple Software Factory.

## What is a Software Factory?

In short, a Software Factory is a framework for automating the software development process, ideally while minimizing the need for human intervention. The goal is to create a system where a Software Factory can take a project from idea to completion with minimal human oversight.

It sounds simple in concept. And it's actually extremely easy to automate coding agents. The difficulty isn't getting agents to generate code, but getting them to consistently generate high-quality code that can be easily audited by human overseers.

So now that we know what we're trying to build, let's dive into how we build it. This week we will focus on ensuring code quality.

## Step One: From Babysitting to Supervising

"Writing code is now cheap, the new budget is human attention" - refrain I heard at AWS re:Invent.

At this point, most of us are comfortable coding with agents. The problem is that coding with a coding agent can feel like babysitting. Coding agents can write code remarkably quickly, but sometimes they make duct tape solutions, or leave ugly comments that require careful review and cleanup.

As we scale up code generation, human attention increasingly becomes the bottleneck. So before we put more coding agents to work, we need to make sure the code they produce is consistently high-quality and easy to audit. We can accomplish this with two relatively simple components that are both time-consuming to set up correctly, but essential: a style guide and a knowledge base.

## The Style Guide

Over the past few months, I've been publishing a series of articles outlining various principles of software engineering. TBH nobody has been reading them (I get literally 0 likes on LinkedIn), but that's ok because I wasn't writing them for humans; I was writing them for my coding agents!

Through experimentation, I've developed a fairly strict style guide that emphasizes consistency, readability, and, above all, auditability. While there are a number of guidelines I put into the code, the most important are comment structure and docstrings. It took an enormous amount of effort to set up my style guide, but the end result is totally worth it!

I can now tell agents to do tasks and the code produced by these agents is extremely easy for me to read! Every relevant block of code has a clear, concise comment above it that I can quickly scan. Every function has clear documentation that I can read quickly. And on the converse of this, I pretty much eliminated the comment bloat where agents write long irrelevant explanations that don't add value. And lastly, the codebase organization is clean and consistent, separating generic code from specific code. So that I can look at a file tree and understand what is happening.

I call my style guide the Soup Coder style guide, which originates from a joke, that I might explain in a future post. You can check it out here: [Soup Coder Style Guide](https://github.com/jsbryaniv/soupcoder)

## The Knowledge Base

In a similar spirit, now for each of my projects, I set up a detailed knowledge base up front that the agents use for additional context regarding the projects or their specific role. I no longer have to explain the project each time I open a session. And the agent can always go into the documentation to figure out what it may need. I can also explicitly define the scope of each agent's responsibilities, what information it has access to, and what skills are available to it. This makes the behavior of my agents much more predictable and repeatable.

BTW, for those people who are unfamiliar with the term "knowledge base", it's much simpler than it sounds. A knowledge base for me is basically a set of Markdown files that link to each other in an organized way. I don't know why we have to use a buzzword to describe something as simple as context documentation. But it sounds cool, so I'll use the term knowledge base too.

## From Consistency to Automation

As simple as these two components may seem, they form the foundation of a software factory. Before we can meaningfully automate software production, we need confidence that our agents can consistently produce code that meets our expectations and that we can efficiently audit their work.

Once we've established that foundation, we can begin automating the dispatch of coding tasks themselves.

And that will be the subject of next week's post.
