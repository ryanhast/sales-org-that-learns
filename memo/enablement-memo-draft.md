# Claude-first enablement: where I'd start

Ryan Hastings, December 2026

From 2020 to 2025 I ran the applied-AI program inside Microsoft Sales. Sellers came to us with all kinds of requests, anything that would help them do their jobs better. My team's job was to figure out which of those requests many sellers shared, build for those, and track whether people used what we built. Before that I led the team that shipped Dynamics 365 Guides, which trains frontline workers while they do the task.

This memo covers what I learned about why enablement often doesn't change how people work, and how I'd approach it at Anthropic with Claude. I'd expect to revise it after the first month of talking with sellers.

## Why learning programs often don't change how sellers work

1. The training is separate from the work. Most programs rely on hypothetical scenarios or past deals, scheduled outside of selling time. Sellers have to make time for it and then apply it to their own deals on their own. Guides worked because the instructions showed up during the task, where the work was happening. The sales accelerators worked for a similar reason: a seller could use them with the customer they were working with that week. Practice is still useful, but it works better when it's built around the seller's actual upcoming meeting.

2. Everyone gets the same program. I built a game for sellers to practice answering customers' security questions, and every seller got the same questions regardless of tenure or role. A new seller and an experienced one needed very different things from it. With Claude it's now practical to adapt that kind of tool to each seller's role, tenure and current deals.

3. The same content gets built many times. Microsoft has a very large sales team, and many sellers needed similar assets. Without an easy way to find the best existing version, most built their own. We regularly found dozens, sometimes close to a hundred, versions of essentially the same thing. Sellers couldn't tell which one was best, and the versions went out of date at different rates. The better approach is to find the duplicates, keep the version that performs best based on usage and deal results, merge in anything useful from the others, and retire the rest.

4. Success is measured by completion. Completion rates and satisfaction scores rarely show that something should be cut. We tracked deployments. Across dozens of accelerators we saw 1M views, more than 100K deployments and more than 10K forks. That data drove what we invested in, what we turned down, and which accelerators moved into Azure AI Foundry and Copilot Studio as products.

## What I'd build first

I'm building early versions of these three on Claude to test the ideas. [links once built]

Deal coach. A seller asks Claude to prepare them for a specific customer meeting. Claude uses the seller's role and tenure and the state of the deal to produce a brief written for that seller, so a new seller and an experienced one get different briefs for the same deal. The seller can also rehearse the meeting with Claude playing the buyer they're about to meet.

Knowledge hub. Claude identifies near-duplicate assets, ranks them by usage and win rate, and recommends which to keep. It flags content that no longer matches current product documentation. When sellers ask questions, it answers from approved sources and cites them.

Signal and impact board. Seller questions and call notes are grouped by theme and ranked by frequency and by the pipeline involved, which becomes the enablement backlog. The same board compares sellers who use these tools with those who don't on ramp time and win rate.

## What I'd retire

I can't see Anthropic's current programs from the outside, so these are the criteria I'd use. I'd review usage data before cutting anything.

- Content that hasn't been opened in 90 days
- Assets that duplicate a better-performing version
- Scenario-based courses that aren't connected to live deals
- Courses without a defined behavior they're meant to change
- Tools sellers routinely go around to get answers elsewhere

## How I'd measure it

I'd track three levels: whether sellers use the tools on real deals (briefs used before meetings, rehearsals per deal), whether their behavior changes (stakeholder coverage, objections handled with approved responses), and business outcomes (time to first closed deal, stage conversion, win rate and attainment).

Each pilot would run in one segment for 6 to 8 weeks, compared with a similar group that doesn't have the tools. Before it starts, sales leadership and I would agree on what results would justify scaling it and what would mean stopping.

At Microsoft we measured usage and interviewed sellers after they used the accelerators. Here I'd connect those measures to ramp time and win rate from the beginning.

## Rules for how Claude is used

- Claude has access only to the deal information it needs.
- Answers come from approved sources, with citations.
- New content is reviewed by a person before sellers see it.
- Sellers can see the basis for any recommendation.
- Claude won't generate pricing, make legal commitments, or carry one customer's information into another deal.

## First 90 days

- Days 1 to 30: ride along with and interview sellers across segments and regions; meet with sales leaders, RevOps, Product and Marketing; review existing content and tools.
- Days 31 to 60: run one pilot on live deals in one segment.
- Days 61 to 90: review results, decide whether to scale or stop, publish a roadmap, and define the first hire.

## Working with sales leadership

I'd need RevOps for deal data, sales leaders to choose the pilot segment, and frontline managers to tell me early when something isn't working. When a leader disagrees, I'd bring usage and deal data and hold my position unless the data supports changing it. At Microsoft this included declining one-off requests from senior leaders so the team could focus on what many sellers needed. [one specific example]
