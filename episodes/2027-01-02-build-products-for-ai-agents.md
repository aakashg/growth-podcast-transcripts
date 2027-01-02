---
title: "Masterclass: How to Build Products for AI Agents"
subtitle: "In 2027, more of your users than ever are going to be agents. Here's how to build products for them."
date: "2027-01-02"
host: "Aakash Gupta"
guests: ["Charles Lamanna"]
speaker_names: "inferred"
substack_url: "https://www.news.aakashg.com/p/build-products-for-ai-agents"
youtube_url: "https://www.youtube.com/watch?v=ksWI-Hk9XCg"
duration: "00:27:52"
word_count: 5403
source: "Substack episode transcript (aired audio)"
---

# Masterclass: How to Build Products for AI Agents

*In 2027, more of your users than ever are going to be agents. Here's how to build products for them.*

**Charles Lamanna** (00:00:00)

Once you have agents using your product, what changed? Oftentimes you think you're helping the AI, but agents don't like that. Like the metaphor I use with the team is...

**Aakash Gupta** (00:00:07)

Charles Lamanna runs co-pilot office and team at Microsoft.

**Charles Lamanna** (00:00:11)

You had this really interesting post on thick versus thin apps. Can you explain that to me? If you look at like the world of SaaS apps, there's a whole bunch of thin ones and there's a whole bunch of thick ones. Those probably actually end up on top.

**Aakash Gupta** (00:00:22)

How has a product manager's week on your team changed as a result of all of it?

**Charles Lamanna** (00:00:27)

You can move at just an incredible blistering pace. Like I see teams do in a week where you used to take six months.

**Aakash Gupta** (00:00:33)

In terms of your product strategy, how do you make a product hard to swap out for an agent?

**Charles Lamanna** (00:00:37)

The biggest thing is...

<!-- sponsor -->
**Aakash Gupta** (00:00:43)

I have a favor to ask. Please make sure you're subscribed on YouTube and Spotify. And if you want a year free of my favorite AI tools, including Bolt.new, Airtable, Speechify, Descript, Magic Patterns, Linear, Arise, and Mobbin, be sure to check out my bundle at bundle.akashi.com. Now into today's show.

**Aakash Gupta** (00:01:03)

Your product is about to get a new kind of user,

**Aakash Gupta** (00:01:06)

AI agents. Charles Lamanna runs Copilot Office and Teams at Microsoft. And today he's going to help you as a product manager build for this new type of customer, the agent. So before we get into it, I want to understand what is something you've changed your mind on this year?

**Charles Lamanna** (00:01:22)

A big thing that we've learned is the shape of, say, APIs or platforms needs to be very different in a world where an agent is your consumer as opposed to a person. My favorite example of this is, like, we build a bunch of, like, search APIs on top of Office and Microsoft. 365 data, like think about all your documents, your emails, your files, those types of things. And if you build a search API for like a person, it's supposed to have like 10 results with like blue links and then maybe really small snippets. But that's a terrible API for an agent because an agent doesn't only need 10 links. It can look at 100 links or 1,000 links. And it doesn't need a small snippet. It can get a big snippet to decide whether or not it's worth going and clicking further. So that type of change where instead of thinking about maybe high precision, but instead more volume to cover the data set is one example.

**Charles Lamanna** (00:02:10)

Other big thing I would say is how quickly the idea of these digital colleagues and teammates showed up at the workplace. Like a year ago, it was kind of like a few years in the future. Then we had like OpenClaw earlier this year. You since have had things like Muse or GrokBot show up on the consumer side. And it's pretty clear, like, digital teammates are having a moment. These digital agents, which are personalized, can run for long periods of time, be proactive. And that's something that people expect at work every day. That's why we announced Autopilot earlier this year, for example.

**Aakash Gupta** (00:02:45)

So Autopilot is Microsoft's take on a digital teammate. How did you guys incubate and build this idea inside such a big enterprise?

**Charles Lamanna** (00:02:54)

I mean, it really started with basically, uh, we had some like extreme open claw heads in the company earlier this year, um, who like started to basically run their entire personal life on top of open claw. And I don't know what it was like around March or April or so. Um, we greenlit a project where he said, okay, what, what, what if you did open claw, but it's secure, it's managed and it's built for work. In a company as opposed to necessarily an individual. And that's kind of what we started on. We did the initial set of preview with customers in September of this year. And just this past week at our Ignite conference, we expanded that to anyone that's in our Frontier program that's Tens of thousands of different companies. And basically, it was pretty rapid progression because, I mean, of course, it's built in like the new way of agentic coding and software factories and stuff.

**Charles Lamanna** (00:03:43)

But it's been incredible to see kind of all the unsolved problems we encounter when you went from like an individual single player. Personal assistant to a kind of digital teammate which works with a group of people to advance projects and work streams and has to be able to collaborate multiple people in a chat or a meeting so it's been a pretty amazing and rapid journey

**Aakash Gupta** (00:04:03)

so I've been playing a lot with my instinct and my grok bot I haven't used autopilot yet but one or two things I've noticed with those products one is We're having them simulate humans, essentially. They're using a browser. They're literally using my computer. They're not even telling the app that they're an agent. So sometimes they're even bypassing the agent blockers that those sites have. Like, for instance, Reddit has an agent blocker, but they'll just go around it and they'll act like a human. So that's one thing I've noticed. The second thing I've noticed... is that people are giving them all sorts of information. Like in your instinct onboarding, it's a connect to your Gmail. Your calendar is the very first thing. And then in Muse, people are having it book flights. So as a builder of products, once you have agents using your product, what chains?

**Aakash Gupta** (00:04:50)

You talked a little bit about the API response, but maybe peel back a couple more layers.

**Charles Lamanna** (00:04:54)

A big thing that you have to kind of internalize, this is something like software engineers have gone through, over the last couple of years using these models is oftentimes you think you're helping the AI by adding lots of scaffolding and wrappers and helper tools and writing lots of code. But agents don't like that. Like the... The metaphor I use with the team is agents like atoms, not molecules. They want small, almost like Unix-type commands as opposed to big, complex things which are largely opaque because then the agent can have all kinds of emerging behavior of composing these things. Let the agent get the ingredients and assemble as opposed to try to ship finished product or finished APIs or experiences to them. That sounds really... Um, like not that big of a deal, but in our experience that that's what separates an agent, which has all kinds of like magic moments where it does stuff like not even the builders or the developers thought was possible.

**Charles Lamanna** (00:05:53)

It just does it. It only really happens if you've actually decomposed yourself. Your tools and your skills in a way where the model is what's actually making a decision of how they assemble as opposed to your coders, your engineers. And it's kind of scary oftentimes because you have to let go. The first thing you ever wants to do is let me write code to handle this case. Let me write code to handle this case. That's not the right answer anymore. It's more like, how do I write code to have a tool so the model can handle this case at runtime? So smaller, more discrete, more like specific use case, like tailor-made tools as opposed to these big blocky things. So that's kind of one. And like, that's been a huge difference for us as we think about like office integration with the agents. So that's kind of one.

**Charles Lamanna** (00:06:38)

Second thing is agents have low switching costs and low tolerance for poor reliability or poor performance. But I also say agents are harsh customers. They won't be like, oh, I've used this for 10 years, so I'm going to keep using it. They're just going to go use whatever is the fastest and the best. So it's like this hyper-competitive push on the engineering side to build the those atomic units that are incredibly fast, incredibly reliable, incredibly integrated, incredibly trusted, incredibly secure, because the agents will find whatever's the best and just use it. Unlike people who maybe have like attachment to a brand or switching costs, agents will actually just use whatever's out there. So I think that has all kinds of ramifications to how you build. Like if a feature adds a bunch more scaffolding and hurts your performance as a result, that's probably really bad. Whereas so much of what, say, enterprise software in particular, ISA development is all about adding more scaffolding, more features, more code.

**Charles Lamanna** (00:07:36)

So anyway, those are probably two of the big things that we're seeing. And that's not just true for agents. It's also true for Copilot or ChatGPT or Claude, all the way to things like Instinct or Muse.

<!-- sponsor -->
**Aakash Gupta** (00:07:47)

AI agents fail silently. The trace looks fine, the tool calls don't show any obvious errors, and the user still thinks her agent sucks. You also can't see how many people actually converted or churned. Amplitude built agent analytics exactly for this. Let's say a user asked this company's car concierge for SUVs under $36,000.

<!-- sponsor -->
**Aakash Gupta** (00:08:08)

but it recommends three cars over budget.

<!-- sponsor -->
**Aakash Gupta** (00:08:11)

What you'll see is a user that looks to be engaged, but actually is invisible, not in amplitude. In amplitude, you see the entire conversation, the model, the cost, the out of box quality signals, on every term. Semantic filtering shows how many users hit the same problem. Topic clustering maps the failure patterns across thousands of sessions. And an LLMS judge eval scores every future conversation against your own rule. For example, say budget it here. Then it connects to the numbers you already care about. Without additional engineering work, you can put them in a funnel to see which quality issues are costing you users. Model against model, provider against provider, on production data. So go from y watching your agent to measuring its impact. Try for free at amplitude.com slash agent dash analytics. Imagine learning AI product management, AI product strategy, AI product leadership, advanced PM with cloud code, all from frontier leaders.

<!-- sponsor -->
**Aakash Gupta** (00:09:11)

At OpenAI, Anthropic, and Google for less than $10 a day. Actually, you don't have to imagine it. That's exactly what Product Faculty's AI Builder Fellowship gets you. One yearly membership, six live cohorts. Not recorded videos or another content library you never finish. Real live sessions with frontier AI leaders, hands-on AI build labs, executive insight sessions, capstone projects, unlimited retakes, and continuous access to new programs as the the AI landscape evolves. You'll also get every new certification they add while you're a fellow at no extra cost. The goal is simple, help you master Frontier AI skills to become an AI native product builder and operator, not just someone who talks about AI. Purchased separately, these programs are worth more than $19,245. The lowest price certification alone starts at $2,700. But founding members can join the entire fellowship for less than $3,600 per year. That's less than $10 a day.

**Aakash Gupta** (00:10:18)

Soon, the price increases to $5,000 a year. So if you're serious about becoming the person your company turns to for AI, this is one of the highest ROI decisions you can make this year. Join the AI Builder Fellowship at productfaculty.com. So you touch on at least three things that I'll repeat back that I heard, like making it very atomized.

**Charles Lamanna** (00:10:39)

Yes.

**Aakash Gupta** (00:10:40)

Making it very fast and making it very reliable. Yes. More broadly in terms of your product strategy, how do you make a product hard to swap out for an agent?

**Charles Lamanna** (00:10:49)

The biggest thing is if you start to become part of a workflow that goes between agents or between agents and people. That's what I would say. So like the inner workings of an agent, it could swap it. It wouldn't care. Like, do I use this database to store my state or that database? It doesn't care. No one else cares. But if your agent has to say, go talk to another agent, And those two things have to have some format or information that they use to exchange. Or if that agent has to go interact with a person, they have to have some standardized representation. And if I take Office apps as an example, inside of an agent, as it records its state or its information, it does markdown files, it does text files, it does HTML files. But when an agent wants to talk to another agent to hand off work, or when an agent wants to go talk to a person to represent its work, it's going to go export that and represent it as an office application because it's become a standard.

**Charles Lamanna** (00:11:44)

So I think like figuring out where are the parts of the workflow, where are the parts of the end-to-end experience where you can kind of build something which is super unique and valuable and becomes like the default choice across lots of different agents. Because it's not like there's going to be only one agent to rule them all. And like a good example of that, like maybe on the consumer side is like payments, like Agents aren't going to like roll their own payments, right? They're going to use an existing payment rail. So that's something that's probably pretty durable. But like, how do I generate an image or store my images? That's probably pretty swappable because there's lots of models and lots of storage technologies.

**Aakash Gupta** (00:12:21)

You had this really interesting post on thick versus thin apps. Can you explain that to me?

**Charles Lamanna** (00:12:26)

Yeah, so we talk about this idea of kind of the world of applications and the enterprise or at work are divided into two camps, the thin versus thick. And a thin app is an app where you go in, do a little bit of work, and then leaf. So think of it like... The total time you dwell on the app is very small order of minutes. And in a given month, you may only spend a few hours in the app. Like we all have these things like for some people, they use a CRM, but it's really a thin app for them because they just go in and enter their opportunities and they leave. So their boss can generate a report. Or so we will go to like an approval tool and approve it. Or you go into like a signature tool and you sign it. So you're kind of in and out very quickly.

**Charles Lamanna** (00:13:05)

And then a thick app is an app that someone like does their job in. So that's the app you spend like four hours straight working in, or you spend 30 hours a week working in. And like for an engineer, that used to be like the IDE, right? Like you writing your code there all week, or like, say you work in finance, you're doing modeling that may be, you may be in Excel doing like financial modeling for tens of hours every single week. Or if you say work in mechanical engineering, you may be in like a CAD app, you know, where you're working for hours and hours every day. So like those are thick apps, which basically define a profession or a responsibility or a role. And that really occupies a lot of time. And the distinction is really important. Because if you think about a future of personal agents, all thin apps will just be done by agents.

**Charles Lamanna** (00:13:53)

Because like, am I really going to go learn like the 30th little thin app that I need to do my job? Probably not. I'm just going to ask my agent to do it and we'll just figure out where to go and execute it. And I find myself doing this all the time already with Copilot. Like I used to have probably 20 different like dashboards and reports and like approvals and this, like all these different apps that I have to have open in my browser as tabs. And now I just have, I ask Copilot and uses Cowork and goes and does it for me automatically. But I have like thick, if you're a thick app, you're just not going to be the way It's going to be done because you can have a highly tailored experience for the outcome you're trying to accomplish. Like if you spend 30 hours in a CAD application, a computer-aided design, why would I go to a chat box and ask an agent to like basically do it?

**Charles Lamanna** (00:14:38)

It wouldn't make any sense. Instead, I'll go to a computer-aided design experience, which is AI first. And I'll spend 30 hours a week doing that. And if you look at like the world of SaaS app, There's a whole bunch of thin ones and there's a whole bunch of thick ones. The thin ones probably all end up being headless and kind of just invisible to the end user, intermediated by the, basically the agent, like copilot, judge, or whatever. And then the thick apps, those probably actually end up on top and they end up having some kind of agentic workflow themselves, assuming that companies respond. And if the incumbents don't do it, there'll be some new AI native company that does it. So those are probably like how we think about the shift and how we like even invest. Like we have a bunch of business applications and Microsoft's a pretty big business for us.

**Charles Lamanna** (00:15:24)

And in business applications, some are thin and some are thick. So for thin apps, we're going all in to make them just be plugins and co-pilot or plugins and other AI agents. And then for ones which are thick apps, it's all about how do we make this be the new AI cockpit for the role. So like if you are a product leader or a business owner, you have to know, am I a thin app or a thick app? Because your strategy should be very different depending on which one you are.

**Aakash Gupta** (00:15:45)

This is fascinating. I think you probably have one of the most unique views into how to manage product strategy for a multi-product portfolio. So it sounds like you and the team are going through this exercise. Okay, are we thick or thin? Then based on that, are we going to go more for a headless approach or more of an integrated approach? And is there some risk that you identify as a thick app? Let's take Excel. I feel like it's a thick app for finance teams. You need to have auditability. You need to have all your formulas really clear, all of that sort of thing. But there might also be a thin version. Let's say you and I, we go on a trip and we need to split our business expenses. I could potentially just outsource that to Claude Sheets, which is much simpler than Excel. But then could you as a thick app start to get disrupted from the bottom via Claude Sheets?

**Charles Lamanna** (00:16:36)

I think the way we would look at it is like a given app may have thin and thick workflows. So if you use Excel to break down and charge back expenses after a weekend trip, that's probably a thin experience. That's probably not... That will probably go and end up in an agent. If you use Excel to do financial modeling to make a billion-dollar investment decision... you probably still will want to be able to go into Excel and check the work, even if you generate the first version of the spreadsheet using AI tools. Like if you go to Cloud or you go to Copilot, you generate a spreadsheet. You're not going to go make that decision unless you go in and really understand the assumptions. So like kind of understanding that split over time. And then one of the things like kind of we do at Microsoft is also like you always want to have kind of like a plan A, plan B, plan C.

**Charles Lamanna** (00:17:33)

So like we kind of, if I just take Excel as a great example, there's three things we're doing the first is if you're in copilot it's great at generating spreadsheets without opening excel at all that is like the ai pill version of it right yeah and we have to be unflinching and committed to being the absolute best at that and we will and we think we are based on our evals and stuff we have right now then the second thing even if I generate the spreadsheet I still want to look at it edit it tweak it And so what we've done is we've built what we call the side-by-side, where you're able to open Excel inside of Copilot app. And I don't mean open a poor facsimile of Excel. You can open Excel and Copilot. So you can have the prompt box, you know, the conversation or the task or the long-running dialogue, and Excel open side-by-side.

**Charles Lamanna** (00:18:25)

You can click and edit in Excel just like you would normally write formulas, drag things around, Or you can go to the prompt box and just write whatever prompt you want. And it will update inside of Excel. Again, we have to deliver the absolute best integrated experience there. So that's the second one. Then the third one is if you are in Excel.exe. So you have the Excel app open. We also have Copilot inside of Excel. So if you want to live in Excel, but you still want AI, you don't have to leave Excel. We do all three. And this is one of the things that we love to do at Microsoft is like we have theories and opinions, but we meet customers and users where they are. Our users, if you're in the Copilot app, we're going to have a great experience to manage the artifacts you create.

**Charles Lamanna** (00:19:11)

If you're in the Copilot app, you want to see and edit Excel like you're used to. Or if you're in the Excel app, we're going to make it so Copilot comes to you. We do all three. And like, that's kind of one of the things that like Microsoft always does very well is like, we just build the surface area for 500 million people, the 500 million knowledge workers and office workers around the world. We don't want to go build the surface area, which only works for like the 10 million most AI people in the world. And like, that's been our journey for a very long time. And that's one of the beauties of being a big company like Microsoft is we can do all three.

<!-- sponsor -->
**Aakash Gupta** (00:19:46)

This episode of The Growth Podcast is brought to you by Google Antigravity. Earlier this year, I started making shorts and Google Antigravity is now my preferred harness. I use it for everything from script creation to asset creation and editing. Here's how I create my shorts, including this one that got over 80,000 views. The first step is writing a script. So what I have Google Intergravity do is look at shorts in my niche. The second step is creating all the assets. So I have it pull B-roll, cut up my own recording, and create 3D animations like this one. Finally, I have it do the editor hill climb up a quality bar one catch I would say is that I'm on the google ai alter plan you're not going to be able to make a full editor on the free or cheapest paid plans visit antigravity.google to learn more and try it today terms and rate limits may apply

<!-- sponsor -->
**Aakash Gupta** (00:20:29)

I used to think I had a retention call turns out I had a

<!-- sponsor -->
**Aakash Gupta** (00:20:31)

messaging I was sending the same onboarding emails to every new use, whether they activated on day one or never logged in again. I had no idea who was slipping or why. Customer.io changed that. Every message I send is now based on what users actually do in the product. They get nudged to the next one. Someone goes quiet, they get a different path entirely. Their AI agent makes it fast. I describe the campaign I want and it builds the full journey form. Triggers, timing, copy, even branching logic. And when I want to know how something is performing, I just ask the agent directly and it tells me what to do next. They also have an MCP server, which means AI tools like Claude can see directly what's happening in your customer data workspace. Your segments, your customer data, your attribution, all of it. So instead of explaining your business context every time you need help.

<!-- sponsor -->
**Aakash Gupta** (00:21:19)

Notion used Customer.io to personalize their onboarding and hit nearly 50% open rate, improved conversion by 6-7% with localized campaigns, and pushed open rates up another 20% through A-B testing. The idea is simple. Customer.io helps you deliver more impact from every message you send. If you're a PM or founder and your onboarding is still one-size-fits-all, try Customer.io at Customer.io.

**Aakash Gupta** (00:21:43)

So we covered the product strategy in a lot of depth and I'm glad we peeled back the layer of the onion on

**Aakash Gupta** (00:21:47)

thick versus thin in terms of those three surface areas because I don't think you can really, especially as Microsoft, you can't really let up the fight in any of those three arenas. You have to have a great product in all three. How has a product manager's week on your team changed as a result of all

**Charles Lamanna** (00:22:06)

of The biggest thing that has changed the fastest over the last year is how software engineering is done, like coding. And, you know, first it was like agent decoding and now like the software factory where you set up this environment, which kind of churns out code over time. And because coding has gone from something that maybe took three months for a feature to like three days, we've become much more integrated. And what I mean by that is like, if you've been way back in the day, we had like waterfall three-year releases and maybe one-year releases. And then, you know, you have like agile, you ship every like, you build it, you decide a feature, you work for two weeks, you ship it, you pipeline it. So you're shipping every day. Now it's like a whole other, you're basically continuously shipping all kinds of broad capabilities. And what we see is the product and engineering teams are far more integrated.

**Charles Lamanna** (00:22:56)

And instead of being like deep specialization and separation, it's more like a team of builders who wear many hats. So we have product managers who write a little bit of code. We have product managers who do visual design. We have product managers who fix bugs. And we have engineers who work with product managers and maybe engineers who come up with product design or who do visual design. So kind of the separation and specialization is reducing. And the reason is because if the cycle is so fast, the main bottleneck becomes coordination. So if I'm a product manager and I have to go and explain to three designers what I have in my head, and then the designers have to go build the visual representation, then I have to go to the team of 10 engineers and explain what I have in my head. Everything goes very slow.

**Charles Lamanna** (00:23:45)

But if you can go to a world where instead your product manager is able to do some visual design, do some bug fixing, and maybe works very closely with engineers, you can move at just an incredible blistering pace. Like what I see teams do in a week, well, it used to take six months. Um, And it's because they become these like blended builder teams, which have less specialization. And like, if you think about like a classic Microsoft feature crew, you maybe would have like a visual designer, a user researcher, a content designer, a product manager, a technical program manager, a front end engineer, a a backend engineer, a mobile engineer, and they all have to work together. I mean, there's tons of effort to kind of coordinate. So what we see is we end up getting closer to a world of like, you have like product design oriented people and then engineering oriented people.

**Charles Lamanna** (00:24:37)

With like less specialization. And then they're able to work very closely and very quickly. And it's not through formal specs or like big long PRDs. A lot is like almost like pair programming. Like our best teams are kind of in a one big room like this, just iterating very quickly. And what they're able to do is truly, truly remarkable. Hard.

**Aakash Gupta** (00:24:56)

Part for people who have been experienced pms is okay so now I need to go learn design now I need to go learn technical skills what's the roadmap to upskill yourself to become this new product builder archetype

**Charles Lamanna** (00:25:09)

the biggest thing is we have the tools now like the reason we can do it is because you can like as a product manager you can use these ai tools Like we have product managers who use GitHub Copilot to, instead of say doing a Figma in the past, they just generate code. They just generate a working prototype. And like they can actually just enlist and using something like GitHub Copilot or Cloud Code or Codex, they just fix bugs. Like they know in the product, I don't like the way this looks. I'm just going to fix it. Why go open a bug and then log it with an engineer? I can move a button. I can change the border. I can change the drop behavior. So the big thing is learn the tools and learn the right tools. And I would say the right tools are very oriented around kind of code generation um like github copilot cloud code codex learn those tools and what's great about all of this if you don't know how to do something you can just ask the tool you're like how do I set up a one box how do I debug just ask it's in the code base probably it'll figure it out and help you so um and like the thing I did with my organization I took my product leaders back in january of 26 the first week we came back from the holidays I locked them all in a room And I made them use agent decoding tools.

**Charles Lamanna** (00:26:27)

So I made them use GitHub Copilot. I made them use Lovable. I made them use Cloud Code. They use all three of them and people's minds were blown because of it. Oh my gosh, I can do it. Like I can understand why the world's different now. So like I would say, just use the tools. Don't feel as though the restrictions that existed 12 months ago exist today because they don't. The world has changed that much. So that's what we need to really lean into.

**Aakash Gupta** (00:26:52)

This was super inspiring. Charles, if people want to find you online, where should they go?

**Charles Lamanna** (00:26:56)

LinkedIn or X, but probably LinkedIn is where I do most of my posting.

<!-- sponsor -->
**Aakash Gupta** (00:27:00)

All right, guys, he has a fantastic LinkedIn account. Do check out Microsoft's new autopilot. If you have feedback, send it over to him or comment it on his LinkedIn post and tell him you came from Akash's podcast. Thanks for watching to the end. It really helps if you can leave a comment down below on the video, make sure that you are subscribed on the channel you are listening and rate and review us. If you want access to a year free of my favorite AI tools, including Bolt.New, Airtable, Speechify, Descript, Magic Patterns, Linear, Arise, and Mobbin, then check out my bundle at bundle.akushg.com. It comes with a year long subscription to my newsletter where I write up every single podcast and give you weekly deep dives to advance your career. I'll see you in the next episode. [music]
