---
title: A product designer’s agentic development setup
date: 2026-12-14
description: Taking a look at how I’m using LLMs for coding at the end of 2026
layout: base.njk
---

Like most product designers, I've experimented with a lot of different LLM tools and workflows over the past few years.

I’ve used all of the state-of-the-art models from Anthropic & OpenAI, and as much as I love them I don’t love their pricing models. Even the best models still get things wrong, and failures often cost just as much as things that work. I want to be able to experiment freely without constantly worrying about the bill.

I’ve also been frustrated by the software offerings of the top labs - it feels like the interface choices have hidden rather than revealed the power of LLMs. I don’t want to be locked into a single ecosystem (particularly when capabilities vary so much), and paying for the top models for both of them is exorbitant.

All of this has led to me looking for a more open and stable setup where the models are independent of the interface. This is what I’m using:

## The model router

[Openrouter](https://openrouter.ai/) is the key to this whole setup. It essentially gives me a single API key that can be used for a wide range of different models, all charged based on usage rates. It gives me a clear understanding of what I’m spending, and it makes switching models a breeze.

## The agent

[Cline](https://cline.bot/) is an open-source coding agent that runs almost anywhere - Claude Code minus Claude if you will. I’ve mostly used it via IDE integrations, but they recently released a desktop app that I’d like to experiment with a little more.

I started ‘testing’ Cline a few months ago, but it pretty quickly fell into the background. The Cline team have done a good job of providing a clean & simple UI that just works, allowing me to focus on the task at hand.

## The IDE (sort of)

I’ve been a long time fan of Sublime Text, and I used it for all my projects as well as at work (whenever possible). I don’t think I’ll ever become a fan of [VSCode](https://code.visualstudio.com/), but I've found it's the one IDE that's available in every company and so it's the one I find myself using.

That said, it has all I need from a code editor. It has endless extensions available that allow you to build it onto an IDE, and it's generally easy to live with.

## Version control

Just because I *can* use the terminal doesn't mean I *want* to. I could manage git directly from the terminal in VSCode, but I much prefer having this as a separate process (particularly as a lot of my code is now written by AI).

Using [Github Desktop](https://github.com/apps/desktop) means that when I'm ready to commit, I need to switch programs - breaking my focus in a good way and giving me a single clear view of the changes. This has helped me avoid a few errors in the past when AI gets a little too enthusiastic with the edits. Using a GUI for git might make developers think I'm a luddite, but it meets 95% of my common needs.

## Models

This is still a fast moving landscape, and staying on top of (and validating) what each and every model can do is  a full time job in itself. But having such a wide choice of models at my fingertips I've found some patterns are starting to emerge.

Most of my recent work has been done with Kimi 3.1 Pro, and Kimi K3 before that. I find that it does everything (that I need at least) pretty well, and is still very cheap.

I've used super cheap models - mostly from Deepseek - a lot, particularly for more 'routine' tasks that don't need much intelligence if the prompt is right. Deepseek have just released [V4.1-Flash-1214](https://api-docs.deepseek.com/updates/) which is looking impressive, so I'll test that out for some demanding tasks soon.

I still use cutting-edge models when I need the power. This is usually for planning or fixing things, where it's worth spending the money to get things done well. Creating workflows with expensive models and then running them with cheaper options can be a great way to get maximum bang for your buck.

The process of choosing the right model for a specific task is still a UX nightmare, and it's clearly becoming a business problem too as companies try and manage their AI spend.

## So much for code, what about design?

I still haven't landed on any single workflow for using visual assets with this setup that gives me predictable results. I'll generally create a folder to drop design reference files (screenshots, designs, photos of sketches etc) into, but different models have wildly different takes on how to interpret visual material.

As for building directly from Figma files (or any other 'full' design), it turns out this isn't something I actually need to do very much. I've experimented with Figma MCP in the past, but found it very poor at adhering to design systems.

~

It'll be interesting to see how this evolves next year. Will any of the big players put out software good enough to pull me away from this open setup? Let's see!