---
title: "The Rise of the Full-Stack Builder"
subtitle: "I told a room of CTOs what the full-stack builder really means. Here's the whole talk."
date: "2026-12-16"
host: "Aakash Gupta"
guests: []
speaker_names: "inferred"
substack_url: "https://www.news.aakashg.com/p/product-builder-keynote"
youtube_url: "https://www.youtube.com/watch?v=H0aBWZjypos"
duration: "00:36:03"
word_count: 5830
source: "Substack episode transcript (aired audio)"
---

# The Rise of the Full-Stack Builder

*I told a room of CTOs what the full-stack builder really means. Here's the whole talk.*

<!-- sponsor -->
**Aakash Gupta** (00:00:00)

Originally, when AI came out, we were all kind of worried, like, is AI going to eliminate the product management role? I actually think product management has become the safest role from AI because you need somebody who's going to say no. And so the next generation product needs to be a tastemaker, needs to deeply understand the customer so that they can go to the CS person who has submitted the PR and say, I know this is a wonderful idea. I know 10 customers have asked you for it. Here's why it doesn't make sense for the business. Freshworks has been around Since 2010, they traditionally had a PM to engineer ratio of one PM for 20 engineers. In their AI teams, they are now shifting to a one to one ratio. They used to have a six month release cycle. They have now switched to a two week release cycle, even though they have 75,000 customers.

<!-- sponsor -->
**Aakash Gupta** (00:00:48)

And how do they do that? Well, they're automating everything. Traditionally, PM spent tons of their time writing documents. Now, if a PM isn't writing documents, what are they doing? Judgment.

<!-- sponsor -->
**Aakash Gupta** (00:01:01)

I have a favor to ask. Please make sure you're subscribed on YouTube and Spotify. And if you want a year free of my favorite AI tools, including bolt.new, Airtable, Speechify, Descript, Magic Patterns, Linear, Arise, and Mobbin, be sure to check out my bundle at bundle.akashi.com. into today's show.

<!-- sponsor -->
**Aakash Gupta** (00:01:17)

All right, guys, I flew up from Los Angeles to the heart of Silicon Valley. We are here at Domenico Winery in San Carlos. This is where AI happens. I'm speaking at Apsira's conference. I'm bringing you along with me, guys. Look at this beautiful venue that we have here. This place has been lit up. It's a really intimate environment with CTOs, CXOs, and what you're gonna get to see today is behind the scenes of how I prepare, what I'm doing, what's going on before the talk, what's happening after. We'll show you a little bit of everything. This is like one of those senior audiences, so a lot of the people aren't your normal senior PMs but really senior chief product officers I was just talking to a couple of those and you'll get to see me break down for them what it is that the future of the software development lifecycle will look like so come on let's go this place is super cool we're getting to the end of the event I am actually last here.

<!-- sponsor -->
**Aakash Gupta** (00:02:22)

Supposedly the reason was so that people stick around until the end. We'll see. We'll see. If people stick around. Now Thank you very much.

<!-- sponsor -->
**Aakash Gupta** (00:02:30)

It will be quiet because the CEO is talking.

<!-- sponsor -->
**Narrator** (00:02:36)

So we're down to our final speaker. And you will not regret staying here. So I asked this question earlier. How many of you know the history and background of Aakash Gupta, our final speaker? One, two, three. You spend most of your time on LinkedIn? Facebook? Where are you spending your time? Four. Okay. So Akash has got a phenomenal, fascinating background. And I can't do it justice, so he will. But he's got 331,000 followers on X. And most of these are legitimate. You will see a lot of tech executives that have millions of followers that when they tweet get one and a half likes. Followers can be bought. Not with Akash. Akash, one question for you as you come up. And where are you? Coming. All right. One question. For you is, on average, how many tweets do you write a day?

**Aakash Gupta** (00:03:42)

Oh, boy. I think I'm at, like, 35 a day right now. 35 a day.

<!-- sponsor -->
**Narrator** (00:03:46)

And a lot of those are authentic. And what's unique about what your writing style is is, firstly, it's detail. It's long form. And the topics could not be broader. You can write about Fly Dubai 737 nosedive in one minute, and you're writing about sort of the new frontier models, or you're writing about Chris Dennegan at Cognition. So the breadth is fascinating. I would strongly encourage you, if you're into creative writing and authentic writing, to follow. But your core background is before you were doing this, you were actually a product manager. Yeah. And you had a journey that very similar to a lot of the folks here or in terms. So I'm sure you'll talk about that a little bit, but you're talking about sort of the evolution of that role, the evolution of engineering, the evolution of sort of what full stack means. So I think the audience will be looking forward to this and I'm looking forward to it as well.

<!-- sponsor -->
**Narrator** (00:04:39)

Thank you for everything you do. And thanks for coming here. Thank you.

**Aakash Gupta** (00:04:42)

All right, everybody.

**Aakash Gupta** (00:04:44)

It's post dinner. So can we just stand up for a second? Stand up, stretch out. Maybe you want to stretch out? Awesome. OK. So I have the clicker here. Perfect. You can have a seat now. Thank you. Hopefully you got stretched out. The product manager role, that's where I started. And so we're going to talk a little bit about what is the future of the product manager role? What is the future of the designer role, the engineer role? Is it going to be this full stack builder? And what does the full stack builder really mean? So who am I to talk to you about this? Well, I spent 16 years in the tech industry. Most recently, I was VP of product at Apollo.io, which is a $2.5 billion sales tech SaaS company. I've been director of growth at ThredUP. I was talking to Jeeva and one of our panelists.

**Aakash Gupta** (00:05:40)

He said, The problem with most of these influencers is they haven't built anything big. One of the things I worked on was Fortnite, which was the highest revenue game every single year in the world that I worked on at $5.5 billion revenue each and every year. And I was also director of growth at ThredUp. So I've seen how tech teams work in e-commerce, SaaS, and gaming. And today I want to bring you a little bit of what I see coming for those roles. That's actually what I spend all my time on now, is really studying the intersection of AI and product management. And I run everything in my business in the same way I'm going to describe for you. In fact, in the last talk I gave at Berkeley, I misspelled Berkeley on the title slide. So now I had an agent check that for today's slides.

**Aakash Gupta** (00:06:35)

In studying AI product management, I've realized that nothing really beats deep case studies. And so that's what you're going to get in today's talk. I've gotten to talk to some of the best product builders out there, whether that's Srini Raghavan, CPO at Freshworks, Jayona Zhang, CPO at Laurel AI, or, of course, Marty Kagan, the legend behind product management as a whole. As he said, I write a lot on Twitter. Honestly, if you care about product management, don't follow me on Twitter. But on LinkedIn, on Substack, I write about product management and product builders every day. And today I'm going to give you an open source team operating system that you can go take to your work tomorrow, go install and implement with your product team. So I'm not just going to keep this theoretical, but I'm going to try to give you some resources that you can use in your product work.

**Aakash Gupta** (00:07:29)

So let's get started. I think that the future, one team really grasped this earlier than the rest. This is Tomer Cohen when he announced the Associate Product Builder Program at LinkedIn. So what are they doing when they hire these new grads out of Harvard, Stanford, and Wharton? They're teaching them not just the fundamentals of product management, but the fundamentals of design, the fundamentals of engineering, That's their new pipeline for the top grads. When a grad at Harvard is considering, should I go work at McKinsey, or should I go work at Hedge Fund, or maybe should I go become an associate product builder, they had an eye into the future. And what does it mean to be a product builder? Well, fundamentally, judgment is everything. We heard this from Kumar. We heard this from many of our panelists throughout today.

**Aakash Gupta** (00:08:25)

AI is making it faster than ever build and ship products, but deciding what to build? That's becoming the real bottleneck. And part of the problem is that everything that teams need to make that decision is disconnected. Customer feedback lives in one place. Prioritization happens somewhere else. The roadmap gets rebuilt for leadership, and the work engineering is shipping lives in Jira. So when priorities shift, the roadmap is already out of date. And when someone asks why an idea made the cut, the evidence behind that decision is buried somewhere else. Discovery brings those pieces together, helping teams make better informed decisions, build living roadmaps and connect their plans directly to delivery in Jira. Let me show you what that looks like. This is my discovery project. Every idea has the insights behind it attached Things like customer quotes, support tickets and usage data, along with the fields my team uses to prioritize.

**Aakash Gupta** (00:09:19)

Here's the roadmap. Same ideas laid out on a quarterly timeline. I didn't rebuild anything for this. It's a view on the data I'm already keeping current. To share it with leadership, I publish it. They get a link to the read-only version. They don't need a license to open it. And they only see the fields which I choose to show. And because the link is live, when parties shift or something moves next month, the roadmap they already have updates too. So no more Roadmap underscore V7 underscore Final. So that's the living roadmap. The second piece is connecting discovery to delivery. Say this idea is committed for next quarter. I open it, go to the discovery tab, and create the delivery ticket right from there. It lands in an epic in the engineering team's JIRA project, already linked back to the idea it came from. As engineering moves that work through their sprints, this progress bar fills in.

**Aakash Gupta** (00:10:06)

Add the delivery progress field to the roadmap view, and the link leadership already has has shows where each item actually stands. So nobody has to ping me or set up a status meeting to find out. That closes the loop. The reasoning stays with the idea. The roadmap is a live view of it. And the work engineering ships stays tied to why it was built in the first place. If your team already runs delivery in Jira, try Jira product discovery link in the show notes.

**Aakash Gupta** (00:10:33)

In a world of slop grenades, you need to have that judgment. And so what you do in these product builder roles is you try to automate everything around the judgment. An example of that is Vishnu, the CPO AdOpsera. I was just talking to him before this talk. He's automating everything so that he can spend time listening to every single sales call, actually giving the technical demos, in many cases, to big customers. Product builders are getting closer and closer to the customers via automation. And it's not just LinkedIn. I'm talking about LinkedIn. But here's Rippling, another $10 billion-plus company. So what have they done? Gary Tan was talking about how the engineering role has totally changed in the last five months. And Matt McInnes, their chief product officer, chimed in that so has product management. We don't do our planning in Confluence anymore. They're markdown files in a GitHub repo.

**Aakash Gupta** (00:11:34)

We don't do big PRDs for a little frontend change. PMs ship their own frontend copy changes. And so this is the future. And all of this is pretty hard because everything we built, a lot of you guys are CTOs, CIOs sitting here in the room right now, was built on this fundamental assumption that writing code is hard and engineers are our scarcest resource. And what do I mean by that? Well, engineering managers, technical program managers, scrum masters, specialists, people who manage the specialists, sprint planning, backlog grooming, staging, JIRA, All of this is rent paid to that one belief. And that belief is no longer true, right? We all know this now with things like Cloud Code and the latest coding agents. We just had SpaceX AI come talk to us. If you use the latest Grok models, they are amazing at coding, right? So what does the future look like?

**Aakash Gupta** (00:12:40)

We heard the IDC perspective earlier. Here's their competitor, Gartner. So on the left-hand side, you have the roles of today. Yes, I see some people have their phones out. This is a good one to take a picture of. The roles of today are product manager and software engineer. What comes next is the product engineer. Many of you guys are hiring the product engineer. What is the role of today? Designer in UX and QA tester. That's becoming merged into experienced designer. And eventually, five to 10 years down the line, what's going to happen? We're all notoriously bad at predictions, but Gartner is predicting those product engineers and experienced designers combine into the product engineer or the product builder that we're talking about. Notice what doesn't exist in this org chart from Gartner. The scrum master completely drops out. Our project management roles are falling out. So can you believe that?

**Aakash Gupta** (00:13:38)

That was just the intro. Now I'm going to talk about what replaces the product builder, what survives, and what you can do on Monday. So what replaces the product manager is really this one person who is researching, building, and shipping that we're calling the product builder. I interviewed two CPOs 18 months apart on my podcast. The first was Sheikh Viswanathan, who's this chief product officer at Monaco, an AI startup here in the Bay Area. And he said in February 2025, PM isn't going to exist in five years. I thought, okay, he's really helping me with my podcast. He was my former manager at Apollo. He's giving me a good clickbait headline, as Jeevan might say. Then I interviewed Srini at Freshworks. And if you guys can help me play this video, let's listen from Srini himself.

**Aakash Gupta** (00:14:28)

Which is why I think these three different roles are going to be replaced by what I call as a product builder role.

**Aakash Gupta** (00:14:37)

And he's living it. And so we'll show you today exactly how Freshworks is living this product builder role. The first thing is eliminating the linear handoff. And you probably feel this already when you're just building products and cloud code on your weekend, right? You don't need to first create a PRD and then create a Figma and then all of a sudden engineer it. Now it's this cyclical process. And these roles that we created that we guard so dearly, product manager role, designer role, no, that's my territory, engineer, only I can touch the code. All of that has dissolved. This linear handoff has dissolved. Now one person researches the customer, like Vishnu, listens to every sales call, builds and ships. And so how does this work in reality? You might be saying, hey, this might work in a small startup, maybe series B startup, that's OK. But I work at a big enterprise.

**Aakash Gupta** (00:15:36)

I work at Honeywell. I work at Workday, some of the big customers here. What you ultimately do is you identify which features need a captain. So this is what Jayona Zeng does at Laurel, where actually even CSMs are allowed to ship to production. For big features, a feature that's really architecturally heavy, they'll assign an engineering captain. For features that are very interactive design heavy, they'll assign a design captain. And for features where the customer understanding plus business context are really important, they'll assign a PM captain. And that's why she still has a PM team, although she used to manage PM teams of 40. Now she manages a team of just four PMs. So you might be saying, oh, great. Like Jayona, I can just hire 10% the amount of people. Is that right? That would be the wrong takeaway. Both Gartner and LinkedIn have talked about how important it is to actually build your junior talent pipeline and expect more from the same team instead of having less teams.

**Aakash Gupta** (00:16:46)

The other thing I would say is, OK, so we're not going to cut headcount, and we're not going to add the product builder role to everything. Things like trust and safety, underwriting, compliance, health care decisions, security. These are places where we still need specialists. It's not going to help in security if you can build 12 AI prototypes, right? You actually need to understand the real security decisions to be made. So in some cases, a product builder won't apply. And I want to include that caveat here. But in many cases, it will. And why not? Well, Meter, you guys have probably heard of Meter because Daria made them super famous when he was talking about pacing conversations. They've been looking at how long-running of a task can the frontier models take on. And what they found is that those frontier models have gone from three minutes, three years ago when we had the Chad GPT moment in 2023, to six hours now.

**Aakash Gupta** (00:17:45)

Actually, this morning, I woke up. To several emails from Anthropic and OpenAI saying, here's your receipt for a $15 charge. What happened? My agent overnight blew through my usage and started going into credits, right? These agents are working 12, 18 hours at a time. This was an agent I kicked off at 6 PM that is still burning my credits at 3 AM. And so the labs have adapted. We just heard from SpaceX AI. If you look inside of SpaceX model, Like at Cursor, when they were at 4 billion ARR, they had one product manager for 40 engineers. Codex has over 8 million users now, we learned. They have two PMs for 40 engineers. Anthropic, you guys have heard all about Boris Cherney. How many profiles have we seen of Boris Cherney and Catwoo? Engineers, they're shipped without a PM or designer. Now, I know plenty of your bigger public companies are saying, okay, the labs can do that, but not me.

**Aakash Gupta** (00:18:49)

But remember Srini, right? So Srini actually is at a public company. Freshworks has been around since 2010. They traditionally had a PM to engineer ratio of 1 PM for 20 engineers. In their AI teams, they're now shifting to a one-to-one ratio. On top of that, they used to have a six-month release cycle, a very big marketing event, essentially, every six months. They have now switched to a two-week release cycle, even though they have 75,000 customers. And how do they do that? Well, they're automating everything, right? We started with that Tomer Cohen quote. I try to automate everything. So here, Srini is showing you how they've automated PRD writing. Traditionally, PM spent tons of their time writing documents. Now, if a PM isn't writing documents, what are they doing? Judgment. That is the job now. In fact, that I think is one of my biggest takeaways. I was taking notes during all the talks and panels that we've had today from all of the talks, right?

**Aakash Gupta** (00:19:55)

Judgment is the job now. But there is a case against this talk. There is a case against this product builder, and I want to acknowledge it now. So let's hear from Tyler Folkman. He's the chief AI officer at JobNimbus.

<!-- sponsor -->
**Narrator** (00:20:14)

I'm super pro this builder mentality. Some people take that as like oh he doesn't believe skills matter. I think they matter more than ever.

**Aakash Gupta** (00:20:23)

The skills matter more than ever. If as a product manager you're watching this talk and you're saying, okay, I'm just going to go become a better engineer, that's a huge waste of your time, right? That's not what they're hiring you for. What actually is happening is that the rules are blurring. A traditional PM, they're focused on specs, tickets, Now they're focused on planning documents, maybe even making small front-end changes themselves and monitoring. A traditional designer, the work product was mock-ups and prototypes. Now it's design system changes and coded prototypes. A traditional engineer, they held all the code in their hands. Now they don't. Now that's democratized. Now they focus on architecture, infrastructure, security. So if there's another slide you want to take a picture of, this is the one. Go share this with your teams. This is how you're going to start to actually move towards a builder without all of a sudden just changing how you build your entire software development lifecycle.

**Aakash Gupta** (00:21:25)

That's what we all came here for, right? Learning the AIS DLC, this is it for you in one slide. The boundaries shifted. The roles did not merge. All right We have five more minutes in this talk. I want to give you some very concrete things that you can go implement tomorrow, or maybe you need to watch some of my content over the weekend and implement on Monday. So what I did is I studied what four companies do. DoorDash, obviously a huge public company, really on top of AI if you've seen the recent announcements. Pendo, Google, and a solo builder, Carl Velotti. And they all converged on one setup. I call it the team operating system. And so this is what I encourage you all to go build. I'm going to give you an open source repo that you can copy to build it. This repo has three key elements.

**Aakash Gupta** (00:22:20)

The first is shared context. The second is shared queries. And the third is shared discipline. Let me show you what each of these mean. So this is actually a screenshot of my Cloud.md file in my content operating system that I use to run my $2 million revenue content business. So as you can see, your Cloud.md is a routing table. It routes to these folders where I think our moderator asked, when's the last time Cloud empathized with you? Claude literally empathized with me 10 minutes before this talk when I asked it a question about this talk because I asked it in this repo that has all of my context. It has the various iterations that I've worked on on this talk. It has the various practice recordings, the recording I did yesterday and the transcript of it. All of it lives inside of there. Shared context, that's the first thing.

**Aakash Gupta** (00:23:16)

The second thing, and I think this is perhaps the most powerful that I'm guessing nine out of 10 teams here aren't doing. Shared queries. So Hannah Stahlberg, what she's enabled is that, let's say you're a product analyst at DoorDash. You're working on a team for grocery. You ship a new feature for grocery. What you must do is you must ship exactly how to query the database correctly to analyze that feature. So then an engineer working 24 hours in a different time zone can query it and look at the performance of that feature. And they have discipline around it. So the feature is not even rolled out until the repository is updated. You have that analytics query actually built into your team operating system. You might be saying that's too much. You don't have to do full adoption like DoorDash. Maybe you want to move fast. You can do something hub and spoke like Pendo, where one power user is using the team operating system, and those outputs power everybody else.

**Aakash Gupta** (00:24:25)

Or you can create it as specialized agents like they do at Google, and that's what Gabor Meyer does. This is literally how I build. As I promised, I was going to share you my literal content operating system. So you can see it here, some of the skills, some of the scripts that I have built in. So I just published a newsletter yesterday. 250,000 people are receiving that newsletter. I want to make sure it's good. So what do I do? I go through an ID8 skill that looks at my 611 post archive. I go through a hook skill that writes 13 variants of my hook. Then it builds the first draft of my newsletter against my voice files. It builds my infographics. I actually humanize it and pass the text over to ChadGPT to humanize Claude's output so that I'm mixing the outputs from multiple models. And then I queue it in typefully, all from my content operating system.

**Aakash Gupta** (00:25:21)

It's not just me. It works for coding, too. We have to talk about the labs. And so Ryan LaPopolo brought a four-piece architecture for you if you want to build this as a coding agent yourself. You have an agents MD, you have tests that encode taste, you have review agents, and you build an observability. That's it. It's a four-point harness. If you give your agent a picture of this slide, it can build the harness for you. And then once you build this harness from these examples I gave you, ask what's missing. Because a really good harness that enables these product builder roles, it keeps improving. You never stop improving that harness. Opsera calls this forge. Freshworks calls it the AI PDLC. OpenAI called it a harness. Laurel called it a company OS. Everybody's converging on the exact same thing, which is something that takes your intent, has automations, and it helps you build and deploy.

**Aakash Gupta** (00:26:20)

And one thing I would say, as your velocity increases, let's say your quality rate stays the same, OK? So let's say you have a defect rate of 1%, but you're shipping twice as much. Then your customer actually experiences twice as many defects, twice as many bugs. And so make sure that you are hiring engineers who can review, because review is what is becoming the bottleneck in this world. And so you need to be able to have very senior engineers who embrace this new role, which isn't always the case. And most of you guys I know are CTOs, CIOs, VPs. I've been talking to a lot of you. Here's the four things I would recommend you do. Write all these standards down. Do it yourself, like Vishnu here from Opsera. Actually write some code yourself. Run the demo, do builder days, hackathons, and then build it into your career ladder.

**Aakash Gupta** (00:27:18)

Now, you might be asking, how do I hire these people? I would say in the interviews, literally ask them how they use AI. If you ask people, you'll be able to grep within 30 seconds. Does this person really know how to use Cloud Code? Do they know what a skill is? Anybody can say it in an interview just by watching the video for this talk or reading LinkedIn content. But can they use it on their screen? That is the formula. Everything in your org chart, your engineering managers, your JIRA, it was all paid to the rent of the belief that engineers are your scarcest resource. Now that that's changed, let's embrace the product builder. Go ahead and scan this if you want the team operating system. You can go build that tomorrow with my harness. That's exactly how we use it. Thank you to all the sources that I used here.

**Aakash Gupta** (00:28:15)

And I think I went two minutes over, but I think that leaves me three minutes for questions, if anybody has any. It's the end of the day, so no pressure too. Go ahead.

**Aakash Gupta** (00:28:35)

Very, very good vision. And really excited to see it come alive. Now give me a practical help here. What do you think are the prerequisites, the absolute prerequisites, before an organization goes down the journey of product builder? Yes. People, tech, process. What are the prerequisites?

**Aakash Gupta** (00:28:58)

Yeah. People, tech, process is a perfect framework to actually think about this. People. Can I identify a pilot group within my organization that is particularly AI-billed tech? Can I identify a part of the code base that has already been made AI friendly and that I can isolate in some way from the rest, whether it's through a microservices architecture or something like that? And then process. You build it with one team, one person. And what you ideally want is that another engineering manager looks over and says, wait. They're doing it much better over here. I need what they have. And you want to create that pull from your pilot organization instead of pushing it out and saying, you must do this. So that would be my recommendation.

**Aakash Gupta** (00:29:46)

A great presentation, Akash. So, we are in this era where we can actually build anything and everything, right? But the question is that should we be building it in the first place? Because, like, if you just fast forward, yeah, like, your sales people are coming in and knocking at the door and saying, let's build. Engineers say, yeah, I can build it, right? What happens is it's a spaghetti product, right? So, there is still, like, some work that needs to be done. You can call it taste, judgment, you can call it sequencing, or you can say, like, the ability to say no. I think there's still a human element that comes in. I'm not sure if AI is going to come back and say, no, I'm not going to do it. I've been in so many situations that I've put the foot down. And I think that's a skill that you need to have to actually build great products.

**Aakash Gupta** (00:30:40)

Yeah, that's actually, originally when AI came out, we were all kind of worried, like, is AI going to eliminate the product management role? I actually think product management has become the safest role from because you need somebody who's going to say no. We all have faced AI slop content. Now the worst thing is when you get AI slop product. Before, we could never build the bottom 50% of our roadmap, and that meant we didn't build the bad features. Now, all of a sudden, we're burning through our entire roadmap, and we're building those bad features. And so probably in your 20-year career, you've had to say no throughout. In the last three years, I think saying no has become twice as important because people are building that bottom 50% of the roadmap. And so the next generation product builder needs to be a tastemaker, needs to have domain expertise, needs to deeply understand the customer so that they can go to the CS person who has submitted the PR and say, I know this is a wonderful idea.

**Aakash Gupta** (00:31:43)

I know 10 customers have asked you for it. Here's why it doesn't make sense for the business. That is a person who is worth their weight in gold, and that is the future of the builder.

**Aakash Gupta** (00:31:58)

So one other thing is, for coming to the point of business outcomes, business value, what are the things that people need to look into? Like, yeah, you're building a lot of things, you're building them faster, and so on. As long as there is a business value to it, it's all justified, right? So... Any comments on that?

**Aakash Gupta** (00:32:21)

Yeah, it actually comes back to the fundamentals, right? So before this AI wave, the wave that happened to product management right before that was product manager as general manager, which was this entire idea that product managers need to actually own some key OKRs and metrics around their business. And that's what these product builders need to do as well. You shouldn't give them a roadmap. Like before, we would give them, hey, here's your six-month roadmap. And we could, as executives, we could have a pretty good idea of what that roadmap should be. Now what's more important is to actually give them a metric. You might say, hey, I need you to work on the adoption rate of our new Forge product. Our new Forge product is currently at 20% adoption. We need to double it to 40%. That's your goal for the six months. And then the product builder, they'll work in their squad of four to five people who are obsessed with the customer, who are listening to the sales calls, who are sitting with customer success managers to understand exactly what it is that we need to do to increase adoption.

**Aakash Gupta** (00:33:32)

And they're saying no to everything that's getting in the way of that adoption. And they're saying, okay, these are the four things we need to do. All these other things that you're thinking about, they're not actually going to move adoption significantly. Yes, they're going to be quality of life improvements, but they're not going to move adoption. We care about adoption. That's the strategy the executives gave us. That's the metrics we gave us. That's all we're going to ship. So really the Alpha for the product builders who are really going to get the highest performance reviews is being able to understand this is what moves my metrics. Alrighty, I think I'm over time, but thank you all. So why don't we take away a couple of things.

<!-- sponsor -->
**Narrator** (00:34:17)

We're moving from a world where human beings wrote the code, human beings tested the code, human beings released the code. And human beings consume the end feature. To a world where we think the first three steps are actually done by agents. What did we conclude? Judgment, empathy, context. In a world where you can build anything, the difficult part is deciding what to build. In a world where code is free, it's actually deciding what the second order implications are. Hopefully the panel, the speakers, the keynotes, Akash, has given you something to go back and either hold on to that last ball or to push it faster.

**Aakash Gupta** (00:35:01)

All right, guys. So that was my talk on the AISD LC. This was an amazing event and venue. If you want to see more talks like this, comment down below. Let me know what I should talk about next time. And should I bring you back behind the scenes? Do you want to see more? If you want to see more, like, subscribe, comment, and I'll see you in the next video. Bye-bye.

**Aakash Gupta** (00:35:23)

Thanks for watching to the end. It really helps if you can leave a comment down below on the video, make sure that you are subscribed on the channel you are listening and rate and review us. If you want access to a year free
