---
title: "Where AI agent research is heading: 855 papers from NeurIPS 2026"
description: Agents now fill nearly a quarter of the NeurIPS benchmark track. A survey of what the papers are about and what moved since last year.
---

Nearly one in four papers in this year's NeurIPS datasets and evaluations track is about AI agents. Last year it was one in eleven.

The rest of the conference moved the same way. Agent papers went from 216 to 855, while NeurIPS as a whole grew by 56%. Among the orals, they went from 1 of 93 to 18 of 133.

I missed NeurIPS this year, so I surveyed those papers to see what they're about and what has moved since 2025. The short version: memory took off, benchmarks multiplied and got more demanding, and "harness" entered the vocabulary. I ran the same survey on ICML to see which shifts show up there too.

{% include neurips-themes.html %}

## Benchmarks are aiming at real work

Agent benchmarks went from 53 papers to 241. They're after longer tasks with results that can be checked: 19% mention long-horizon work, up from 9%, and 23% use some form of the word "verify", also up from 9%. Both rises show up at ICML.

Here are three that also report how people did:

| Benchmark | What it tests | Best agent | People |
|---|---|---|---|
| [SaaS-Bench](https://openreview.net/forum?id=ry9igOb4j3) | Professional work in 23 SaaS products | 8.5% | 70.8% |
| [Workspace-Bench](https://openreview.net/forum?id=j6N0WCi7o1) | Tasks across thousands of linked files | 68.7% | 80.7% |
| [OS-Omni](https://openreview.net/forum?id=UlijzWpwGW) | Computer use on six platforms | 69.1% | 77.3% |

These are the authors' own scores, and each benchmark measures something different, so compare across a row and not down a column. (The Workspace-Bench figure is for people working with tools.) On OS-Omni, frontier models already beat people on Linux and trail them by more than 25 points on iOS and macOS.

Other papers test the benchmarks themselves:

- [Computer Use at the Edge of the Statistical Precipice](https://openreview.net/forum?id=We2oXEmu4W), an oral, built a 1 MB script that replays recorded actions without ever looking at the screen. It beat frontier models on prominent static benchmarks.
- [A Matter of TASTE](https://openreview.net/forum?id=i267XddnJt) generated harder tasks for τ²-Bench, which some models had nearly maxed out. Gemini 3 Flash fell from 0.82–0.94 to 0.28–0.61.

## Memory grew the most

Memory went from 4 papers to 58. At ICML it went from none to 31. It's the only theme whose share clearly grew across both conferences.

Two of this year's benchmarks point at the same hard part: keeping what's stored up to date.

- [MemContract](https://openreview.net/forum?id=BT1m6pIA81) tested what happens when a stored fact is later corrected or deleted. The ten structured memory systems it compared were within 4 points of each other on storing and retrieving facts, but 33 points apart on tracking where a fact came from. On tasks with a corrected policy, plain RAG still used the old one 41% of the time.
- [MEME](https://openreview.net/forum?id=x8PWJGhSCu) tested changes that should carry over to other facts. The six memory systems averaged 3% in their default setup.

## Reliability grew at NeurIPS, but not at ICML

Papers on reliability and evaluation methods went from 4 to 54 at NeurIPS. At ICML their share slipped, so I wouldn't call it a trend yet. The questions are good ones, though:

- **Does the agent know when not to act?** [AgentAbstain](https://openreview.net/forum?id=Iee7eL6QV0), an oral, paired tasks an agent should do with near-identical ones it should decline. The best of 17 models got both right 59.5% of the time, and how well a model solved tasks said little about how well it knew when not to act.
- **What happens when its tools break?** [One study](https://openreview.net/forum?id=ZfMdoPBhn0) injected faults modeled on real MCP incidents. Task scores fell by 60%, and the larger of the two models it tested held up no better than the smaller one.

## Less "multi-agent", more "harness"

I had a feeling the field was stepping away from the word "multi-agent". The data half agrees. At NeurIPS, the share of agent papers with it in the title fell from 18% to 11%. At ICML it barely moved, from 13% to 14%. And the number of NeurIPS titles using it still rose, from 38 to 90. Other agent papers just grew faster.

The word I see arriving is "harness": the code around the model that manages its tools, files, memory and permissions. It appears in 61 NeurIPS agent papers, up from 2, although some of those mean a test harness. One position paper, [Long-Horizon Agency Belongs in the Harness](https://openreview.net/forum?id=xSWlOTsbou), argues that the state of a long task should live there, in files, plans and checkpoints, and not only in a longer context window.

The two ideas overlap, since a harness can run several agents. And some multi-agent papers now measure when extra agents help:

- [The Ringelmann Effect in Multi-Agent LLM Systems](https://openreview.net/forum?id=AQT3dCAg0a) found that on one hard question set, thirty agents in dense communication had an effective team size of 1.12.
- [When Parallelism Pays Off](https://openreview.net/forum?id=wYda526jWp) split coding work along the structure of the codebase and ran up to 3.1 times faster than a single sequence of steps, at up to 42% lower cost.

## What lost share

Embodied agents, games and video fell from 15.7% to 9.2% of agent papers, with a similar drop at ICML. Web and computer use fell from 9.7% to 4.4%. Neither is shrinking in absolute terms: both have more papers than last year. The rest of the field grew faster.

## How far to trust this

- **The labels come from Claude, not from me reading 1,703 agent papers.** I used keywords to narrow nearly 25,000 papers from the two years of NeurIPS and ICML to 2,260 candidates. Claude then read their titles and abstracts, dropped the ones that weren't about LLM agents, and gave each of the rest a main theme. A paper that never uses the usual words could be missing.
- **The labels are fairly consistent.** On 40 papers given to six separate labelers, pairs agreed 98% of the time on whether it was an agent paper and 93% on the main theme. Most other papers were labeled once, and nobody has checked the labels by hand.
- **The 16 themes are a judgment call.** Each paper counts once, under its main theme. A different list would give different shares.
- **Two theme shifts hold up under a strict test.** Correcting for 16 comparisons across both conferences, those are the rise of memory and the fall of embodied agents. Treat the other theme shifts, and the word counts, as hints.

The [code, codebook and every label](https://github.com/imakaremi/agent-paper-survey) are on GitHub, so you can look up a paper and disagree with how it was labeled.

If you were at NeurIPS and saw something this misses, [tell me](https://www.linkedin.com/in/imakaremi). I'd like to compare notes.
