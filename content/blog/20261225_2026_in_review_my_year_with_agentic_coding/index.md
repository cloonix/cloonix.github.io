---
categories:
- personal
date: '2026-12-25T15:46:29Z'
draft: false
tags:
- ai
- personal
- opinion
- devops
- development
- software
- blog
title: '2026 in Review: My Year with Agentic Coding'
type: blog
---
My blog has been quiet since May 2026 because AI kept me busy at work, with my hobby projects, and in general. Looking back on 2026, one conclusion stands out: agentic coding has completely changed how I build software. What used to take days of design and setup can now become a working prototype in a single afternoon. At first, shipping so many ideas so quickly felt exciting. Over time, though, it became clear that writing code is no longer the hard part. Most of the work and challenges have simply shifted elsewhere.

## Fast Wins and Surprising Business Impact

The biggest change was pure speed. Turning an idea into a working prototype takes almost no effort, so I was able to experiment with far more solutions than in previous years. That was true for both software development and DevOps-related topics.

And this wasn't just true for prototypes. I also put two fairly complex software solutions into full production use across the company. Both are designed to support administrative procurement and customs processes, which take a lot of time. When we ran the business case afterward, the return on investment looked so good that I barely believed my own spreadsheet.

## Context Engineering Still Rules the Game

AI agents generate software blazingly fast, and the code quality holds up surprisingly well most of the time. Fast code generation never replaces context engineering, though. That remains the heart of the work.

Good context depends on good data, and good data takes real time and deep domain knowledge to gather from the people who own the processes. AI does not magically fix a broken workflow. It accelerates and amplifies whatever messy process is already underneath. As long as agents are not running business processes end to end, stepping back to see the bigger picture remains as critical as ever.

My last work-related project in 2026, a customs tariff classification system based on official regulations, made this concrete. I spent most of my time writing the user story, making architectural decisions, and testing manually afterward. Context-aware RAG (contextual retrieval) was especially important here: it let me run the whole process on a small, on-premises LLM, which mattered for data protection. The results were surprisingly good.

## The Return of the Generalist

My enthusiasm for software has never been only about writing code. What drives me is finding solutions: the whole chain from the user story and the customer's needs, through testing, to final approval.

Day to day, architecture and DevOps remain at the core of my work. What has changed is the mix of skills these projects now require. Agentic coding rewards generalists who can wear several hats more than it rewards narrow specialists. I often act as a consultant translating between end users and technical options, as an architect keeping the whole system coherent, and as an advocate for both sides.

Late in 2026, when I was applying for a new job, I saw this shift from the other side. My broad experience across different business and IT domains had always been hard to sell: companies typically wanted *the* specialist for one specific task, even though what they needed was an in-house consultant. A few companies had figured that out and recognized that the tide is turning.

## The Real Work Starts After Deployment

Oddly enough, agentic coding often creates more overall complexity, not less. Pressing deploy no longer marks the finish line, because plenty of operational questions remain wide open once a system reaches production. The most painful bugs and surprises surface while the software is running day to day. And a working tool still has to be woven into a real process, not just left sitting on a server, marked as done. That was true before agentic coding too, but AI produced more software in a short time, and testing did not keep up.

That makes everything after deployment more important than ever, starting with testing. Automated end-to-end tests covering UI and UX flows have become much more important to me. Even with solid automation, though, the bottleneck keeps drifting toward the customer, who has to try the tool and approve it. At the end of the day, a real human still has to step into the user's shoes and ask whether the experience makes sense.

Understanding the codebase deserves the same care. Generated code fades from memory shockingly fast, so skipping documentation only sets you up for a headache a few months later. Documenting how and why a solution works is still completely non-negotiable.

## Agentic Coding in a Team

Over the past months, I also noticed that agentic coding made us loners. We were a small team with a lot of work to do. The easiest (laziest) way of organizing ourselves was to work alone. And agentic coding supports that. Agentic coding tools are not meant for teamwork, apart from the usual coordination through Git issues. Ethan Mollick wrote about something similar in *The Organizational AI Gap*: a few tiny teams are getting hugely more productive with AI, but companies can't turn that into organization-wide gains because AI is still "single-player." [3]

I'm switching to a different employer at the beginning of 2027, and I will try to change that single-player mentality for myself and my new team.

## Fighting Prompt Laziness

I also caught an uncomfortable habit creeping into my own workflow this year. AI encourages a kind of laziness. Instead of tracing an issue, looking up a concept myself, or debugging a problem, I find myself tossing a quick line into a prompt and letting the agent figure it out. But it also led to situations where I often felt I didn't understand the code or even the solution. With every prompt and new code addition, it got worse. So I already have a New Year's resolution for 2027: I will at least try to get back into the code.

But as I mentioned before, maybe in 2027 writing code will no longer be the focus. Good user stories and perfectly engineered test automation will remove the need to understand the code anyway.

Seeing that makes me worry for newcomers trying to break into software development and DevOps. The foundational work now happens behind a chat window, which makes entry harder. Building deliberate manual loops into learning, especially around analyzing problems and debugging by hand, matters more than ever if a developer wants to build real intuition.

I also noticed that this laziness leads to some kind of stupidity. Writing code manually got more difficult. Thinking about solutions has become more of an asking game than a research task. That realization hit harder when I heard IT security law scholar Prof. Dr. Dennis-Kenji Kipker comment on his experience in higher education during a ZDF livestream: "[...] what I also see in my own teaching, especially when working with students, is that a generation of questioners is increasingly being trained." [1]

Asking questions is not a bad idea, but not if it means unlearning the ability to answer them.

## My Homelab Got a Second Job

This is a different kind of complexity, but my homelab needs more administrative work than before. In just one year, the number of self-built tools and services running on my home infrastructure exploded. Along with that came the effort needed to keep everything stable and patched! Using Arcane as a Portainer replacement [2], I have like 70+ containers running on different machines right now. ROFL 😂. Not to mention the number of Python data-ingest pipelines. Nearly every day something stopped working, a data pipeline failed, or a new solution came to mind.

I have to shut things down and simplify the stack to bring the maintenance burden back to something enjoyable instead of a second job. Another resolution for the New Year.

## Closing Thoughts

2026 convinced me that agentic coding is more than hype: two production systems with a standout ROI are proof enough for me. But faster code did not make the job easier. It moved the hard part to understanding the problem, gathering good context, testing, operating what I built, and getting real people to use it.

It also showed me what I don't want to lose along the way: my understanding of my own code, my ability to answer questions rather than only ask them, and working with people instead of next to them. So my goals for 2027 are less about building more and more about building deliberately: get back into the code, slim down the homelab, and turn single-player AI into a team sport.

Writing code has become cheap. Judgment, curiosity, and collaboration have not.

## References

[1] ZDF livestream clip with Prof. Dr. Dennis-Kenji Kipker: <https://www.youtube.com/watch?v=r38bVrO3l10>  
[2] https://github.com/getarcaneapp/arcane  
[3] https://www.oneusefulthing.org/p/the-organizational-ai-gap
