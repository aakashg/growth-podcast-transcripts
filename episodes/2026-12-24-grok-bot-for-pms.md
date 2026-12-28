---
title: "The Ultimate Guide to Managing a Team of Agents"
subtitle: "Which agents to hire first, when to let them run alone, and what we found when we tested them."
date: "2026-12-24"
host: "Aakash Gupta"
guests: ["Rachel Dowling"]
speaker_names: "hand-checked"
substack_url: "https://www.news.aakashg.com/p/grok-bot-for-pms"
youtube_url: "https://www.youtube.com/watch?v=uMOfeyN6_rc"
duration: "00:51:09"
word_count: 6987
source: "Transcript of the aired YouTube episode"
---

# The Ultimate Guide to Managing a Team of Agents

*Which agents to hire first, when to let them run alone, and what we found when we tested them.*

**Aakash Gupta** (00:01:19)

Most PMs I talk to are just using Claude or Claude Code. But as you know, with Muse, Instinct, Dots, Duet, and Grok Bot, proactive, always-on AI agents are the future. They're not just the future of the products you should be building as a PM. They're actually a future of what tools you should be using as a PM. And so today I have brought somebody who has gotten super deep into Grok Bot. And she is going to show you how you can get the most out of Grok Bot as a product manager. Rachel, welcome to the podcast.

**Rachel Dowling** (00:02:02)

Yeah, great to be here, Aakash. Thanks for having me.

**Aakash Gupta** (00:02:04)

Why should PMs actually care about a tool like Grok Bot? Because most people have been hearing that this is a tool for personal AI agents, for saving money, for ending subscriptions. What is in it for PMs to use Grok Bot?

**Rachel Dowling** (00:02:17)

So, well, just to give you a little bit of context. So I have been coaching PMs over the last several years. And what I've seen is that now with the rise of AI, there's such a high expectation for productivity. And PMs, I mean, you need to be using some kind of AI agents to accelerate your throughput. And so that takes the form of being on top of your meetings coming up, of course, being on top of your PRDs, being on top of your prototype building. And what I've found to be really successful is having a whole team of Grok Bots to work together to help you achieve those. So for myself, I have like a developer Grok Bot. And then I also have several additional Grok Bots that help me with go-to-market activities, user research activities, analytics activities. And really a lot of the things that PMs need to be doing on a daily basis.

**Rachel Dowling** (00:03:20)

So not only do I use this in my own coaching practice, but also PMs are adopting that, like my clients who are PMs themselves and who are at the top of their game. So, yeah, I find that the Grok Bot ecosystem works super, super well and delivers value a lot faster. Like you're kind of going to see value, you'll achieve value faster than you would in some other ecosystems that I've played around with. So in the Claude ecosystem and Hermes and OpenClaw. But yeah, basically I can walk you through a few examples if that would be helpful. And yeah, and sort of show you how Grok Bot really works and how it can accelerate your PM work.

**Aakash Gupta** (00:04:07)

All right. So where should we start?

**Rachel Dowling** (00:04:09)

So what I would say, I just want to show you kind of my workflow on a daily basis, which I think would be really helpful to take a look at. So basically, well, let me show you something that I find to be really helpful. So within Grok Bot, what you're going to see is on the side here, these are several Grok Bots that I have set up. Each Grok Bot can have a variety of routines. So those are scheduled tasks that are running every day. I have my Grok Bots set up so that they are each responsible for a different part of my workflow. And then you can manage their routines and have them edit them themselves, like proactively edit them sort of here on the side. One thing I guess that I can start off with and show you is my developer. I named them cute names.

**Rachel Dowling** (00:05:10)

This is developer Daisy. And that's basically it's the one that is connected to Cursor and Vercel. And so when I need to build a prototype of something, this is where I go. I go to my developer Daisy Grok Bot and I give it an idea. And it is connected to all my accounts, like basically my Cursor, my Vercel, my GitHub. And it will show it will. It can start like basically from an idea. It can help me flesh out a PRD. I go through back and forth a few times. My workflow is that I have it go and check that PRD. I have a review step that I right now I have Opus 5.5 doing that review. And then it's going to send that finished PRD to Cursor to start doing the ticket to do the build. And then I have an open AI model review those tickets after they have been built and then deploy it to Vercel.

**Rachel Dowling** (00:06:17)

So that's kind of like a complete system. So basically it's a really quick way if you need to prototype an idea and you need to move very quickly from like idea to PRD to tickets to build to have those tickets reviewed and actually shipped. So that's basically like one very tangible flow, I guess, that I think PMs especially benefit from. Yeah. And basically that's one of my workflows.

**Aakash Gupta** (00:06:54)

Can you show us this in action? Like what does it look like to work with developer Daisy?

**Rachel Dowling** (00:08:59)

Yeah, for sure. Okay. So this is an example. I just started this prototype. Basically, I wanted to build something for my clients. So I coach women product managers and I have a cohort program and I wanted to build something for them. So one of the challenges is that a lot of the PMs coming in need help to refine their candidate narrative. So they're interviewing for new positions and they have maybe a disjointed career or they've worked in different industries or they took a career break. And so they are crafting their narrative. They're sort of tell me about yourself. And that's something that I work with clients very often on. So I wanted to kind of build a tool for them to take their LinkedIn and then their target role and then help them to craft a narrative that is more finessed and will help them kind of land a role more easily.

**Rachel Dowling** (00:10:01)

And so what I'm doing here in Developer Daisy, basically, I have a PRD written. I've already done that. It's been reviewed by Opus 5.5. It's gone back to Grok Bot and it has already connected to Vercel. It's connected to Cursor. So we have a V1 already. I will show you guys in a second here. But I was not really happy with the landing page. So the actual like entry point that a user sees when they come to the app. So I'll show you. So basically, so right now I've said I wasn't really happy with it. Now it has crafted some new ones. I'm going to say it's asked me a question like how I want to refine the landing page. So now I've said, okay, I've given it some feedback. It is now going through Cursor, making updates here. And then it will be pushing things to my project that is in Vercel.

**Rachel Dowling** (00:11:11)

So that's where it's hosted. Let me go back here. So it's being built now. It's going to send me some screenshots when it's live. Usually it also sends me a link to look at on Vercel. So I can actually check it and accept it. And it's going to test for me with a real person's profile to see if it's actually working in the desired way. So that is what it's working on right now. So this is the V1 of the prototype that it's building. Let me go back and see if the edits have been made. Yeah, I think... Let me know if it's connected. Let's see. Okay. So it's asking me for my database connections. I think it should be connected already. It's checking the settings in Vercel now. But yeah, basically, this is... It's sort of a way to interact with your prototyping builds directly from your productivity tools.

**Rachel Dowling** (00:12:36)

Okay. So it says... Okay, it's not installed. So there's some setup that's necessary. So the project has no database URL. So I would need to go in and do some edits here.

**Aakash Gupta** (00:12:49)

So there are going to be some steps where humans are required, whether it's getting your environment variables or things set up. But basically, you're talking to it like you talk to a developer, except one that's going to immediately go work on the thing.

**Rachel Dowling** (00:13:02)

Yep, that's right. Yeah, it's kind of like once you have your project set up, you are interacting with it as if it were an engineer that you're sending a Slack message to. And not just a single developer, but kind of a whole team. So it's really able to use other models as editors or as reviewers for basically improving itself. So what I have found is that the quality of the output, whether it's quality of the PRD or quality of the development, goes up exponentially when you have additional models do reviews. So different models doing the reviews. So that would be if I had one takeaway recommendation, would be absolutely ensure you have in your prototyping setup, have additional models to do checks on tickets that have been developed, also on PRDs that have been done. So you have just an extra sets of eyes and don't let models operate without that review step.

**Rachel Dowling** (00:14:09)

So one of the other things that I teach PMs and that I think is really important, especially now more than ever, is building your personal brand. So improving your presence on LinkedIn is an important part of finding a new job these days, I think, and just having your voice be heard. So what I do currently is I have several routines in my LinkedIn Lucy Grok Bot that use my Granola nodes to suggest new LinkedIn posts to be written every day. I don't take them verbatim. It's still a work in progress. But I do appreciate that every day I wake up in the morning and I have a LinkedIn post that has been drafted for me. And it's pulling, it goes into my Granola. I've asked it to look at certain specific types of calls. And then it pulls out what it thinks are the juiciest tidbits and uses my voice file and drafts a LinkedIn post.

**Rachel Dowling** (00:15:17)

I've also set up some additional routines so that, for example, it's also every week it goes in and looks at my LinkedIn performance. So for a review, for posts, it tries to learn. So every week it's like looking at what has performed well, what hasn't performed well, and it is improving its LinkedIn skill based on what has gotten engagement, what's gotten comments, what's gotten saves. And yeah, just improving that LinkedIn drafting. I also have an automated connection auto-reply. So basically I've given it rules around who I would accept as connection requests and who to pass over. Typically people who are reaching out who I'm not really interested in connecting with who are trying to sell me something. So it saves me some time doing that triage. And then I've also recently developed something so that it's like, it helps me scan through related top voice, like people who are in my niche, who are posting and getting a lot of engagement.

**Rachel Dowling** (00:16:25)

And so then it will suggest posts for me to comment or engage with. And so those are ways that I'm developing my personal brand and keeping it really grounded in my own conversations and in my own expertise. So anyway, that's something that I coach and teach about, but I think it does make a big difference. The other thing, if you have a newsletter or a Substack that you're sending, I use LinkedIn as basically like an experimentation ground. So for posts that perform well, then I turn those into ideas to write a longer newsletter on. So yeah, for things that seem like they are catchy or are capturing something in the moment, that's where I take inspiration for longer form newsletter.

**Aakash Gupta** (00:17:13)

And it looks like our developer Daisy is back. Shall we take a look at what she did?

**Rachel Dowling** (00:17:17)

Yeah, let's do it. All right, so we have a new update to the landing page. Let's take a look. So these are some screenshots it created. And we can actually go and look at the live project. Let's go over here. There we go. So yeah, this is a little bit more engaging. And this is a way that, let's see. Yeah, this is, I think, so it took my feedback and it has leveraged this into a little bit more of a useful landing page. Okay, nice. Yeah, I'm happy with that. The design looks crisper. Yeah, cool. So I asked for it to use some of the results from my work in the landing page. So that's a little example of how you can use Grok Bot with Cursor and with your Vercel hosting.

**Aakash Gupta** (00:18:19)

So how do you set up your Grok Bot well? What agents should a PM be developing? What connections? What are all the setup steps to go and just accelerate their learning curve into what you've learned in your time using it?

**Rachel Dowling** (00:18:31)

Okay, so my overarching advice for setting up your Grok Bot well is to not think of it as a single Grok Bot, but actually to set up a whole team. So for every job that you do routinely, and I would batch them. So let's say if you have a PRD, like if you're writing PRDs quite a bit, if you're doing user research quite a bit, I would go over here. You can create a new bot. So let's say this is a PRD Paula. And then you're going to start, you can create a routine manually, or you can say, kind of tell her what you want her to be doing. So, okay, she already intuited PRDs. So writing PRDs for your own products. So let's say that is what I want help with. And then you can just talk to her, like you're onboarding someone onto your team.

**Rachel Dowling** (00:19:36)

So you would say, describe, so she's asking, what's the first product or tool you want a PRD for? And where should you get context for it? So if I were setting up this Grok Bot, I would say, I want, or I would say, I am not building a PRD right now, but I want you to get up to speed on my workspace. Please use my Notion to understand the context of my user research and market conditions. we will be building a PRD soon for a resume builder. Let's just say, for example. So it's going to get up to speed. If it is missing any context, so let's say if I haven't connected my Notion yet, then it'll ask me and then give you a little card that you can click connect and help you connect there. If you want to start setting up a routine, the other thing is you can use natural language to do that.

**Rachel Dowling** (00:21:07)

So you don't need to manually do that on the side here. Although that's an option. You can also say something like, I would like you to every morning suggest to me the highest value PRDs. to create for my workplace. I would like to use, and then suggest like some format, maybe that your manager or that your team typically uses for PRDs. business case format or whatever type of example that you like best. So I'm going to say, please send this to me at 7 a.m. every Monday to Friday. And then it should create a routine for you and give you a short business case for it. So then every day you're going to be getting, you'll wake up in the morning as you're drinking your coffee and you'll get some ideas for PRDs. That's just a quick, like, you know, maybe that'll give you some inspiration, um, for high value things that you need to be doing in your workplace, um, that you haven't thought of before.

**Rachel Dowling** (00:22:36)

The more context you give it, obviously the better. Um, but I find the most helpful piece of this is that I wake up in the morning and I have all these things that I check in with. I check in with what's happening on my LinkedIn, happening in my CRM, happening in my development environment, um, in my market research. So that's stuff that you can do, uh, just sort of set up and quickly kind of get ahead. Um, and, um, yeah, not have everything fall on your own shoulders.

**Aakash Gupta** (00:23:05)

So persistent and proactive is kind of the name of the game here. That's why Grok Bot is different from everything else. And so that's why you're constantly thinking about what's the routine? How am I going to wake up to it? How is it going to proactively look after a thing? And then in terms of connections, it seems like you've connected it to absolutely everything. And in terms of context, you mentioned the more context, the better. How do you set up the context for your Grok Bot correctly?

**Rachel Dowling** (00:23:30)

I think it's, it's relatively proactive. So I don't, it doesn't take a lot of effort. You just want to make sure it has all the tools that's necessary. So if you're using, um, whatever transcription tool you use for your meetings, highly suggest you connect that. So I use Granola. Um, so connect that. Um, or if you use your notion meeting, notetaker or whatever, make sure that it has all that context. Um, anything that you use for, um, for documentation. So if that's your Google docs, um, or your Notion or Coda or whatever you use, definitely make sure it has that context. Um, and then I guess anything that you want it to know from a business standpoint, I actually don't have mine set up to Stripe. Um, but you could. So if you wanted it to be checking, uh, like your revenue coming in or changes that have happened, um, then that's, that's, you know, you're welcome to do that.

**Rachel Dowling** (00:24:30)

Um, anything around, um, usage and analytics. Um, so if you have a Mixpanel or if you use Google analytics, whatever you're using to track the success of your products, I would suggest connecting those as well. Um, that will help it. So let's say for our PRD Paula, that, that context on like how your product is performing will help it make better suggestions for PRDs that you should be working on. Um,

**Rachel Dowling** (00:28:00)

Yeah. And then in terms of market context, like maybe just like manually let it know what your top competitors are in your space. And then it might suggest to you, it's pretty proactive. It might suggest to you, oh, like maybe I'll check, maybe I should have a routine once a week to check for new press releases from those competitors. So yeah, like let it, let it know what your main competitor space is. And yeah, the, I guess the last thing too, from a practice strategy standpoint, if you have that saved in a Notion doc or in your Google doc, share that. So maybe that's something, if you're working at a larger organization, if you have strategy documents that have been given to you from your boss or from your organization, give it that context so that it knows how, like what the plan is to succeed.

**Rachel Dowling** (00:28:55)

And then it can try to work within that.

**Aakash Gupta** (00:28:57)

So it sounds really easy. You're not talking about like building a very curated context library and dictating these and these fields. It's more or less plug and play once you connect it to the right things. Am I understanding that right?

**Rachel Dowling** (00:29:10)

I would say, yeah, that's kind of the delightful piece of this is that it is very plug and play. So connected to the right sources of data, trust it with that data. So I guess that's one thing you might need to get approval for if you're at, um, at an employer. Um, but once it has access to that data, then it's able to be really proactive about making suggestions for, um, for ideas of what to do. Um, yeah, it doesn't take a lot of setup. That's kind of what I like about Grok Bot the most is that when I, like, as soon as I have an idea for a new task that I wanted to take on, it's very fast to get that set up. I don't have to do a lot of dictation. I don't have to go on a walk and talk for 15 minutes into Wispr Flow to get it, um, all the context.

**Rachel Dowling** (00:29:57)

I just like connect the right tools to it. And then it's proactively pulling that and it's suggesting things. And I mean, I guess the one thing that I always tell my Grok Bot agents is, um, maybe this is a more advanced tip, but I, I encourage it to once a week reflect on what has worked and what hasn't worked and improve its own performance. So usually that's like an additional routine that it creates for itself. Then it's sort of a learning loop routine. Um, and then it knows how it should act. So it's kind of like a, um, personality trait where it is now trying to get better. And so it's looking at performance.

**Aakash Gupta** (00:30:37)

Um, so it's showing us the Lyra 1.0 model picker, but I'm not really seeing any other model pickers here. Do you ever play around with what model it's using in the backend?

**Rachel Dowling** (00:30:47)

So this is a difference from most other agent harnesses is that you don't pick the model. Um, you can, you can pick a voice. So this will be like how it's talking to you. Um, and the speed, but you don't actually pick the model. So I find it is a little bit limiting. Like if you want to be really specific, so it's not going to give you like fable five fable, like level results. Um, but it will be very, very solid. And if you want it, if you want other models, it, you can ask it to talk to Claude or talk to an open AI model. So you don't have to build that into your Grok Bot. I guess the Grok Bot itself, uh, manages what model it's using. So you, you don't do that actually as a user.

**Aakash Gupta** (00:31:44)

As a heavy user yourself, what plan are you on? Like what is covering your amount of usage?

**Rachel Dowling** (00:31:50)

I actually, I mean, I spend about $30 a month. Um, and then on months that I exceed that, which there have been, then you can, you can add additional usage, but I haven't really gone over, I would say $60 a month. So it's been, it's relatively affordable. Like I think that, and I think that that's because they manage their own models. So maybe for like lighter tasks behind the scenes, I'm inferring, um, it's actually selecting, uh, a quicker model for how to handle things. And then for more advanced tasks, it's selecting a larger model. So cost wise, I have found it to be great. Um, when I have been building in Claude, um, I typically run out of my, uh, monthly subscription pretty fast. And I'm like already dipping into the extra usage credits pretty quickly. Um, also when I compare to just building directly in Vercel or lovable, I mean, I burn through tokens there like incredibly fast.

**Rachel Dowling** (00:32:55)

So I have found it to be much more affordable, um, and a lot more gets done without like before I've exceeded my like monthly subscription.

**Aakash Gupta** (00:33:05)

You've just touched on it. There are one element of it, the cost we've touched on some of the other elements like persistence, but maybe you can get really concrete with us. Grok Bot versus Claude versus Hermes. What are the pros and cons of each of these options? 4 PMs.

**Rachel Dowling** (00:33:21)

My view on that is I think, so Grok Bot is really, it shines in being amazing out of the box. So if you do not want to worry about, um, hosting your own or like customizing a S like super, super specific setup, I think Grok Bot is amazing. Um, and it's terrific for all PM productivity stuff as well as, um, like light build needs. So for PMs, I think, you know, for prototyping your ideas for demonstrating, um, possibilities and use cases, I think it's really, really fantastic. Um, what I've seen. So Hermes I find is great for people who come from a developer background who want to get really into the weeds, who want to customize absolutely everything with their setup, who want to select models. You want to, um, select warmth and tone and, um, want to also manage all the headaches that come with it.

**Rachel Dowling** (00:34:22)

So all the updates, um, all the management, you're going to be hosting it yourself on your own, um, laptop or in a VPN. Um, and so things tend to break, um, in a situation, in a setup like Hermes or OpenClaw, um, not break, but like need, need maintenance. And so if you want to do that and you want to spend your time doing that, then go, go for it. Um, I personally have other things that I want to spend my time on that are more business critical, um, or more strategic. So I just personally don't want to spend the time doing that. That's why I've gone more in this direction. I think for Claude, I mean, now they have, you know, within cowork, you can do, um, uh, tasks, tasks will run while your laptop is closed for a long time that wasn't there. So you couldn't actually, um, walk away from your computer and have your tasks continue to run.

**Rachel Dowling** (00:35:12)

That's been built in from the very beginning with Grok Bot. So that's, you know, initially when I started using Grok Bot, that was a, that was a huge reason why was because I could text either on my phone or, um, on my laptop and have a task run. So I like text, close my laptop, walk away, go make a coffee, come back. And the task is done. Um, or I go, you know, pick up my son from daycare, um, and come back and it's done. So I don't need to have my laptop running. It also runs overnight. So I have a lot of things running like at midnight or 1am or 2am when I'm not awake, but those are like weekly or daily things that kind of keep my business and my product building running, even when I'm not there.

**Aakash Gupta** (00:35:58)

So after putting in all these hours and months into Grok Bot, what are the advanced tips and tricks?

**Rachel Dowling** (00:36:04)

So in turn, like I would say the, the things I've alluded to this a little bit before, but the learning loops, um, I highly recommend that. So basically what that just means is that you want to ask it to reflect on its performance, um, and to be critical of itself. Um, and so usually I set those up to be like a weekly, um, cadence. Um, so for example, for my, uh, for LinkedIn, it reviews things every week. It looks at engagement, um, and it decides, um, it, it tries to determine what were the causal factors for better performance. Um, for, for some things it's on a time-based. So when I send a, when I send a newsletter, it's sending, um, it does a, a learning loop two days after the newsletter has sent. So you can also do that. So T plus two. Yeah. So learning loops, that's huge.

**Rachel Dowling** (00:37:06)

Um, other advanced things. Um, I would say the taking this to the next level, like using it, not only as a productivity tool, but actually using it to build, um, I would encourage that. So I don't know if that's an advanced tip, but basically like you can build with it is sort of the, the highlight. Um, so, you know, you can connect it to Cursor. I mean, now SpaceX, um, or like Elon Musk's, uh, conglomerate, like large company includes all of these things. So you can have Cursor do, um, all the build, um, for, for building products, um, or building prototypes. Um, and you can connect it to your GitHub and connect it to your Vercel. So that's something that I think a lot of people don't think about. Um, but it's very relatively easy to do. And even non-technical PMs can do very smoothly. Um, so I would recommend experimenting with it if you haven't, or if you feel intimidated in other systems, this is a pretty, um, easy onboarding way to start doing development.

**Aakash Gupta** (00:38:16)

All right. So we've gone through the setup, the use cases. What is the single most mind blowing thing Grok Bot has done for you?

**Rachel Dowling** (00:38:24)

So since I've adopted Grok Bot and all of the various agents that I have running, I've seen a more than 2x improvement in my close rate. So I've gone from 13% to 30% close rate for my, for my sales calls. And I really attribute that to a lot of the automations that I have set up within my CRM, uh, within my follow-ups, within my sales process, within my go-to-market strategy. So, yeah, I mean, we can take a look. I can sort of say, um, can you reflect back on my sales close rate from the summer cohort to the fall cohort and share the rates? Why do you think it changed?

**Aakash Gupta** (00:39:19)

So you're basically, you're going to your CRM agent. This is your go-to-market agent, which has been driving this huge update. And it can also be your analytics agent. You can even prompt it for that.

**Rachel Dowling** (00:39:28)

Yeah, exactly. Yeah. So I use, um, a Notion database as my CRM because it's kind of like lightweight and very, super easy for me to customize. Um, and then it is able to connect and make additions and even add fields. Um, and yeah, so it will do all the analytics as well here. So basically I have, this is my CRM. I have them quite a few, um, automations running both daily and weekly. Um, but it will, it can also run analytics for you as well. So, um, yeah, just basically you can communicate with it like you would with a human. Um, so if this was someone on my team that I wanted to ask them to run some numbers for me, I could send them a quick test text message or Slack, and you can talk to your Grok Bot agents in sort of a similar way.

**Aakash Gupta** (00:40:21)

So while we're waiting for that, we've been hyping it up this episode. What are the limitations? Where does Grok Bot maybe not live up to the bar? Or you might need other AI tools in your toolkit.

**Rachel Dowling** (00:40:32)

So the one big one is image generation. Um, it's not very good. So I think a lot of that is because you can't select which model you're using. It just like picks it in the background. So I'm a big fan of the Google, uh, ecosystem for image generation. I love, uh, Nano Banana. So that's where I typically go for image generation. The other things would be, um, yeah, if you are, if you are someone that wants to be very hands-on and, um, make a lot of suggestions, like be just very controlling around your environment, then maybe a solution like Hermes would be better. Um, I have, because I don't work at a larger organization, I can make my own decisions around, um, what tools I use. I can connect it to all the tools that I want to use. So if you, if you're in a situation where you have to ask IT for permission to connect, um, or give it access to data, or you don't have carte blanche ability to use any connectors that you want, or if you just prefer not to, um, or if you're a little bit more cautious with your data privacy, maybe this isn't the best solution.

**Rachel Dowling** (00:41:46)

It works best if you just trust it and, uh, give it access to data. Um, I have it connected also to my Gmail and my Google calendar. I know some people aren't comfortable with that and they wouldn't want it to be, but I find that really helpful. So it's a trade-off maybe. And if you're comfortable with it, I would suggest going with it. But yeah, that might be a drawback is like the permissioning and the privacy settings are a bit broader. So you can't customize them maybe as specifically as you could, if you had a self-managed, um, agent setup.

**Aakash Gupta** (00:42:21)

If you were a VP of product today, you've already gotten your team access to Claude Code. Would you be the internal person, the internal champion to ask for getting Grok Bot licenses for your PMs and going through the process that your PMs can use connectors to all of your internal data?

**Rachel Dowling** (00:42:38)

Personally, I would, um, I think it's so fast. It just gets out of the way. Um, if you're a PM and you have a lot of things that you're juggling and you don't want to deal with Lakey systems that ask for permission to have access, um, or get stuck or hung up, um, on issues, I think it's a really good solution because it just delivers results. Um, one thing like when I compare to Claude, for example, I find that Claude often will run into roadblocks. Like it's like, Oh, I can't, I don't have access to this Google docs. Therefore I can't complete the task. Let me know when you have a moment to like give me access. On the other hand, Grok Bot will say like, Oh, I don't have access to this Google doc, but I do have access to an email that you sent, um, where you attached some output or something.

**Rachel Dowling** (00:43:28)

Um, so I can get the information in a different way and then continue. So it, it just like unblocks itself really nicely and proactively. Um, anyway, but long story short, yes, I think if I were leading a product organization and looking for an amazing productivity tool, amazing prototyping tool for my PMs, um, I would advocate for, for them to get access to it. Yeah.

**Aakash Gupta** (00:43:52)

What are the personal evals or vibe checks that you have for your Grok Bot setup?

**Rachel Dowling** (00:43:57)

So for evals, I, I don't think about it in a traditional way that I would, if I were shipping production grade products. The reason being is that I'm really the main user. Um, of course I do prototype and I build products a little bit, um, but mainly I'm building for myself in, in my Grok Bot setup. Um, I would say that evals, I think about those as my learning loops. So every week when it's doing a check, um, on what has worked well, what, what hasn't worked well, um, those that's kind of like where I, that's what I consider to be kind of like an eval. Oh, one additional kind of eval esque thing that I do is for whenever it drafts an email, I, I have a daily check. So at nighttime, I think it's like 11 PM every day or something. It checks all the emails that I have sent out of my Gmail and compares them, those like actual sent emails to what it had drafted.

**Rachel Dowling** (00:45:00)

And then the Delta there, it extracts that as like lessons learned. And then it improves the voice based on that. So I just told it to do that once. And now every time that I manually edit a draft, I, I feel good about it because I know that like later that night it's going to learn from it. And then I won't have to do that again. Like hopefully it will like learn. And my voice has gotten the, the voice that it uses has gotten a lot better. So I have to do a lot fewer edits over time.

**Aakash Gupta** (00:45:29)

So you have maybe some of the most perspective in the world around how PMs come back from a career break. Many people, maybe they have maternity leave. Maybe they take a couple more years off. That's becoming normal, but it can get really stigmatized. How does one actually properly position themselves to come back from a career break, not require a down level, but maybe at the same level or even higher after?

**Rachel Dowling** (00:45:56)

What I think is really important is, is crafting your narrative in a really strong way. So that's kind of something I talked about at the beginning of this podcast, but the, if you're, if you've experienced a career break or you have been affected by a layoff or you have just a disjointed career, let's say you've been in industry A and went to B and then C. And so you, it's a little bit harder for you to draw a clean arc. I think it's really important to tell a compelling story there. So for, for anyone who's looking for a new job or, you know, PMs who are looking for a level up. Um, I think it's really helpful to articulate what you're amazing at. So, um, what do you do better than most other PMs out there? And usually you can find a, an arc that connects several parts of your history.

**Rachel Dowling** (00:46:51)

If you have to leave out one or two chapters, I always say that's fine. You don't have to include absolutely everything in your resume, but telling a consistent story is really important, um, to help you recover from, um, a career break or a layoff or some time out of the workforce. Um, yeah. So think about what you're, what you're really great at. What do you do better than any other PM? And, um, how have you exhibited that and shown that in two or three previous jobs? And then how are you going to apply that? Um, and what problems are you going to solve in your next position?

**Aakash Gupta** (00:47:26)

And it looks like CRM Callie is back. Can we see what she's come to us with?

**Rachel Dowling** (00:47:30)

Yeah. So it's taken a look through my CRM. It's pulled out how many sales calls it thinks that I had, um, in that timeframe and then how many were one. Um, it's kind of giving a recap about why it thinks it happened, um, regarding timing. I mean, maybe these are, uh, projections. Um, but I think a lot of it, so it identifies this and this is what I would have said basically follow-up was faster and more structured. So a lot of the CRM, um, automations that I have set up are around follow-ups because I used to, um, unfortunately I was doing a lot of stuff manually. So I wasn't, I let a lot of people fall through the cracks, um, accidentally. And so I think like a lot of those automated follow-ups, personalized follow-ups really helped, helped folks to like not forget about something. Um, so anyway, that's just one example, but I think that it has sort of identified a few of the reasons.

**Rachel Dowling** (00:48:32)

Also you screened out poor fits better. Yeah, there you go. Um, I had set up some, an application process and then I have another, I haven't actually a whole Grok Bot, which is applicant, applicant Amanda, which goes through applications, um, and triages them based on their experience level. If they're a fit, um, for my cohort or they're not. Yeah. So this is, so now it's saying it's counting all seats that were sold. Um, so it's 22% versus 9% for summer.

**Aakash Gupta** (00:49:04)

There we go. So there's that jump that we were talking about. And I think that's the proof that you guys needed that this really does work. And as you can see, she's basically created like an amazing one person company, but as a PM, I think you can apply this in order to scale your impact to become a little one person company as a PM for your team that is even more productive than ever. So thanks for this masterclass, Rachel. If people want to find you online, where should they go?

**Rachel Dowling** (00:49:35)

Yeah. Um, check out women's product leadership.com. So basically I'm enrolling a holiday cohort. So if you're interested in finding a new position, if you're a woman in product and you feel stuck or overlooked, um, consider applying, um, women's product leadership.com is the website and the application link you can find there. And otherwise find me on LinkedIn, Rachel Dowling. Um, I am present there and I love to help people. So if you have questions, feel free to reach out to me there.

**Aakash Gupta** (00:50:03)

And she also has a great newsletter, which I recommend you subscribe to and tell her that you came from this podcast. So she knows that all of the preparation that she did for this, including the tech setup, you wouldn't believe was worthwhile. Let me know in the comments, who else you want me to bring onto the show? What other topics you want me to cover? Should I go deeper on Grok Bot? Are you finding value out of it? What tool do you want to see next? And I'll see you in the next episode.
