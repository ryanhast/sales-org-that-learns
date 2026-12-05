# Building a sales organization that learns

Ryan Hastings, December 2026

## What I've learned

When we built Dynamics 365 Guides at Microsoft, we wanted frontline workers to learn how to do something while doing it. Rather than sending someone away to learn how to repair a piece of equipment, we put holographic instructions directly on the equipment. With Remote Assist, an experienced worker could also guide someone remotely, seeing what they saw.

I carried some of that thinking into the applied-AI program I started inside Microsoft Sales. Sellers came to us with requests for anything that would help them do their jobs better. We figured out which problems many sellers shared, built solutions for those, and tracked what people actually used. We kept investing where usage was high and retired what didn't stick. The most useful accelerators eventually became part of Azure AI Foundry and Copilot Studio.

We tracked this in a few ways. Intake requests showed what sellers kept asking for. GitHub views, deployments and forks showed which accelerators people actually stood up and adapted. We weighted deployments and forks over views because they meant someone had put the work to use. And we interviewed sellers after they used an accelerator to learn what helped in their deals and what didn't.

We regularly found 30 to 100 versions of essentially the same sales asset. Sellers couldn't easily find the best version, so they built their own. Each version aged independently, creating a growing body of content that nobody could reasonably maintain.

I also built a video game where sellers practiced answering customers' security questions. Looking back, one of its biggest limitations was that everyone got the same questions. An experienced technical seller and someone in their second week needed very different experiences. Building and maintaining those variations would have been expensive at the time.

## What Claude makes possible

If I were building an enablement organization today, I'd spend less of its time producing and distributing content and more of it understanding where sellers need help, designing experiences around those moments, and evaluating whether they're becoming more effective.

I'd want each interaction with Claude to help us understand how to better support the sales organization. The questions sellers ask, the objections they encounter and the information they can't find could, with appropriate permissions, inform what we build next.

If sellers repeatedly struggle to explain a capability, we should investigate why. It might require better coaching, clearer product positioning or a change to the product itself. Those findings should regularly make their way back to Product and Marketing.

Over time, the organization should get better at recognizing where its sellers need help, and sellers should get better at doing the work themselves.

I'd expect the enablement team to own that feedback loop, the quality of the experiences and the evidence behind investment decisions.

## The first experiment: a deal coach

I'd start with customer meeting preparation because it happens frequently, has a clear purpose and gives us something tangible to measure.

I'm building an early version of this experience with Claude. [Prototype link]

Before a meeting. Claude looks at the upcoming meeting, the state of the deal, unresolved customer questions and the seller's experience. It prepares a brief specific to that seller and offers a rehearsal with Claude playing the customer. A new seller might practice explaining foundational concepts. An experienced seller might work through a particularly difficult technical objection.

After a meeting. Using authorized meeting notes, Claude identifies questions that went unanswered, suggests follow-up material and helps the seller prepare for the next conversation.

Over time. Claude remembers the areas the seller has been working on, with their permission, and adapts subsequent coaching. I'd want to see whether sellers eventually need less assistance in areas they've practiced.

I'd integrate this into the tools sellers already use. Where possible, Claude should anticipate a useful moment to offer help rather than require sellers to remember to ask for it.

I'd also keep individual rehearsals and coaching histories private and separate from performance evaluations. Sellers need somewhere they can ask basic questions, make mistakes and admit what they don't know.

## How I'd know it's working

Before starting a pilot, I'd agree with sales leadership on what would justify further investment and what would cause us to stop.

In the first four to eight weeks, I'd look at:

- Whether sellers voluntarily return to the experience and use it on live deals.
- Time spent preparing for customer meetings.
- Accuracy of Claude's guidance against an established test set.
- Whether sellers retain and can apply what they've practiced without assistance.
- Whether the experience introduces interruptions, incorrect guidance or unnecessary dependence on Claude.

Over two sales cycles, I'd also examine ramp time, stage conversion, win rate and attainment.

Where practical, I'd randomly assign teams to pilot and comparison groups. Comparing voluntary users with non-users would tell us relatively little, since the sellers most inclined to try a new tool may already be among the strongest performers.

My hypothesis is that contextual coaching will reduce preparation time and improve a seller's ability to handle customer conversations. If sellers prepare faster but give less accurate answers, or repeatedly need Claude to answer questions they've already practiced, I'd consider that evidence against the current approach.

I would also interview sellers throughout the pilot. At Microsoft, usage data told us what was happening, but conversations with sellers told us why.

## What I wouldn't build

- A new enablement portal, unless discovery revealed a problem that couldn't be solved within existing tools.
- A library of AI-generated training content that creates another maintenance problem.
- A system that ranks content by popularity alone. Accuracy, freshness, source authority and demonstrated usefulness matter more.
- Coaching experiences that allow managers to inspect individual rehearsals.

I'd have people review and maintain authoritative source material and evaluate Claude's responses systematically, rather than require someone to approve every personalized brief.

## The first 90 days

Days 1 to 30. Spend time with sellers across roles, segments and regions. Sit in on customer calls, observe how sellers prepare, understand the existing enablement programs and meet with Sales, RevOps, Product, Marketing and Security. Find out what sellers already do with Claude on their own.

Days 31 to 60. Choose one recurring problem with sales leadership, establish a baseline, build the experience and begin a pilot around day 45. Work directly with sellers and make changes based on what happens in the field.

Days 61 to 90. Review the early evidence, decide whether to expand, revise or stop the pilot, and establish a roadmap. Define the first hire based on what we've learned and which capabilities we need most. Continue measuring commercial outcomes beyond the first 90 days.

One thing I'd establish early with sales leadership is how we decide what to build. At Microsoft, we received requests from across the organization, including senior leaders. I generally tried to understand whether a request represented an isolated need or something we hadn't yet recognized across the broader organization. When we disagreed, I looked for an inexpensive way to test it.

One example: a senior leader wanted a new repository to bring all of our accelerators and sales materials together. We already had several, and each had its own established audience. I had tried building one repository to replace the others before, under a different leader, and it didn't work. So I pushed back. I proposed shipping the most-used accelerators into actual products, and building AI tools that could reference everything where it already lived: the existing repositories, tools, apps and sales materials. It took convincing across a group of GTM leaders, and I did most of that with storytelling and videos that showed what sellers would be able to do. That became the seller chat system that pulled the most-used accelerators, winning pitches and customer feedback into one place, and the top accelerators shipped in Azure AI Foundry and Copilot Studio.

I expect the first month with sellers to change parts of this plan.

I wrote this memo and used Claude to edit it. The prototype was built with Claude Code.
