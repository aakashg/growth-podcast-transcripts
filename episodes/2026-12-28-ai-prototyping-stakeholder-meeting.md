---
title: "You should be AI prototyping live in meetings."
subtitle: "AI prototyping has come so far that you can actually do it live with stakeholders and execs."
date: "2026-12-28"
host: "Aakash Gupta"
guests: ["Dejan Krstic"]
speaker_names: "hand-checked"
substack_url: "https://www.news.aakashg.com/p/ai-prototyping-stakeholder-meeting"
youtube_url: "https://www.youtube.com/watch?v=QDdA4g4_cK8"
duration: "00:30:29"
word_count: 3530
source: "Transcript of the aired YouTube episode"
---

# You should be AI prototyping live in meetings.

*AI prototyping has come so far that you can actually do it live with stakeholders and execs.*

**Aakash Gupta** (00:01:13)

You've been taught to AI prototype, but have you been taught how to use them more effectively with stakeholders? You should be building prototypes of solutions live with your customers and with your stakeholders. Today, we're going to show you just what the 2027 skillset for PMs is going to be. It's going to be a totally new way to engage with stakeholders. The way we used to engage with them in the past, we'd ask them to fill out the requirements, to truly validate what their thing is. Maybe we even tried giving them a Lovable seat ourselves. Neither of those options actually works very well. What's much better is when you meet with a customer or a stakeholder, you live build the prototype. And so today we'll show you how to do that. Dejan, thanks for being on the podcast.

**Dejan Krstic** (00:01:57)

Lucky to be here. Thank you for having me.

**Aakash Gupta** (00:01:59)

So, Dejan, where should we begin?

**Dejan Krstic** (00:02:01)

All right, let's play a role. I'm a PM at YouTube and you're my stakeholder. And I'm trying to figure out what you want and need and build a prototype for it.

**Aakash Gupta** (00:02:15)

I think that we are seeing a huge rise in competition from streamers. And I am in the competitive intelligence committee and I'm seeing that Kick and Twitch are really growing. And so my recommendation is that we need to do much better for streamers and people who have live content on YouTube. And what I think we can do is we can get really huge advertising dollars, like billions of dollars to show more ads in live. Now, what happens is a lot of people who are on Twitch, they'll go live on YouTube itself. And so what I think we should do is maybe we shouldn't allow people to go live on multiple platforms. But what we should do is we should increase the amount that we pay our streamers. And we should fund that by having a specific page on our homepage and in our information architecture that talks about live creators.

**Dejan Krstic** (00:03:16)

Okay, let's try to build this rather than writing a PRD. So build this hypothesis. We believe that if we enable streamers to exclusively stream on YouTube, advertising revenue will go up. We should try to convince and highlight the importance of YouTube streaming, live streaming on home so that that is the only home and place for streamers to start that streaming community.

**Aakash Gupta** (00:03:51)

So you did take my suggestion at face value. How did you think about sculpting this prompt to land the right way?

**Dejan Krstic** (00:03:57)

Yeah, I think we as humans, we like to explain problems and opportunities with solutions. And our goal as product people is to translate that solution into a hypothesis in order to identify what the real job to be done is. And then use this job to be done and that open-ended hypothesis prompt in order to evaluate potential solutions which come into play and really help guide the conversations with our stakeholders towards that desired outcome and the job to be done rather than that specific solutions they have in mind.

**Aakash Gupta** (00:04:43)

Okay. Can you show us the definitions of how you build these agents? What does it look like

**Dejan Krstic** (00:04:48)

Inside of GitHub? Yes, of course. Let's take a look. So I created a separate repo for my Grok Bots and they're categorized in two things. One, the skills and the bots itself. In the bots, you will see all the different bots I have. Alfred is my chief of staff. Ari Gold handles my social media. And as you can see, Arnold the builder is doing all of the code. So you can see what kind of routines Arnold runs. It's in the routines.md. So checking how to do certain work. There are daily check-ins. As I said, I like to work as a team. Arnold has daily check-ins with Morpheus, really making sure that they're always aligned. Arnold understands what the most important things are to work on. And then you can see here some of the artifacts manifest, how he likes to work, how they're converting specific markdowns to a converter, but also how they're managing handoffs.

**Dejan Krstic** (00:06:07)

In addition, we have the knowledge space, and here is all of his working memory. The working style, the DACI, the proposals, everything they knew, how I do it, I review, I enable certain changes where needed, and really making sure that everything working as expected. And then you can see here in the skill files all the additional information, what kind of skills Arnold is using, avoiding AI slop, doing some tests, some video reviews, and then how he handles code changes, slides, everything is in this skill file. Let's see how they're doing. Have they built it? Chipping away. So how do we handle this in a live meeting if we're just sitting around with our stakeholder? The biggest element is then going deeper into understanding. So once the solution is there and we have built a hypothesis, we can already use the time in order to do proper interviews. So I would sit in and say, okay, Aakash, tell me a little bit more. Why do you think there is a specific need for these streamers?

**Dejan Krstic** (00:07:25)

What have you seen on those other platforms, which is working so well? And how could we try to adopt and understand how we can incorporate that on YouTube?

**Aakash Gupta** (00:07:35)

So I think that the biggest growth area in online video right now is streaming. And I think that, For example, I'll give a very specific example of Kick. So it has two streamers on there who don't stream onto YouTube, Adin Ross and Neon. Both of them actually put clips of their streams onto YouTube. So they see the value of the YouTube platform, but they stream on Kick because Kick gives them exclusive deals, access to more money that they can monetize. And these guys are the biggest investors in Clippers. and I know we have a mixed view on clippers but these guys their stream might have 10,000 viewers but they might have hundreds of millions of views on their clips and so I think bringing them to our platform we can get all that clipping view we can also take away the steam from Kick and these other platforms that are growing so that the growth of video happens on YouTube.

**Dejan Krstic** (00:08:29)

That's great.

**Dejan Krstic** (00:10:54)

And in regards to the persona of the streamers what do you think is the most attractive one for our platform

**Aakash Gupta** (00:11:04)

So we obviously already have like a giant streaming footprint and I do think that Neon and Adin Ross are maybe bad examples because a lot of their content doesn't really meet the brand guidelines that we want to have on YouTube? So I think that's a good question. I feel like maybe the first niches we should think about are like gaming streamers because usually their content is a little more family-friendly for our brand.

**Dejan Krstic** (00:11:34)

Nice. And as you can see, right, I would guide the conversation towards that, trying to understand the persona, trying to understand the needs. Can we somehow limit the scope so that we can better evaluate an MVP? So this is how I would then overcome the situation of waiting for the model. And as soon as it's ready, it will be much faster to then evaluate.

**Aakash Gupta** (00:12:01)

So this is taking a little bit of time here. Why do you think that is and how can we optimize that?

**Dejan Krstic** (00:12:06)

Yeah, as you know, I never have worked at YouTube, nor have I any components or a design library of the app. So I think if you want to optimize your prototyping, you should definitely build your design and component library so that whenever you instruct the bot to develop a prototype, they already know the components, they have everything in place, the fonts and everything. and then they can easily pull all the information for you without first trying to assess, collect the information from external sources and then in addition building this new capability for it.

**Aakash Gupta** (00:12:52)

Yeah, okay.

**Dejan Krstic** (00:12:53)

It looks like it's done. Oh, stream our YouTube studio. This is the new one. This is quite a bit better, right? So it's much better understood our hypothesis and I think that goes to the point that AI sometimes needs a couple prompts to really understand.

**Aakash Gupta** (00:13:07)

Exactly, exactly.

**Dejan Krstic** (00:13:08)

Now we have for the streamers a good way to understand how we provide a better service, how potentially we can help with providing additional revenue, how we can help with recognition to post on the dashboard, on the feed, really making sure they have a full understanding of what we as YouTube offer to our streamers. So Aakash, do you think it's going into the right direction?

**Aakash Gupta** (00:13:41)

I love this. Nobody has really shown me this live meeting prototyping before. And I think that this is definitely going to be a really important skill for PMs in 2027. If you were to kind of give your parting advice on how to run these live prototyping meetings well, what are the things PMs need to remember?

**Dejan Krstic** (00:14:00)

The most important is to have empathy with your stakeholders and try to learn as much as possible about their needs, their problems. The more you understand where they're coming from and what they need, the better you can build these prototypes.

**Aakash Gupta** (00:14:16)

So how would you compare Grok Bot versus Cursor? Like one thing I'm noticing here is you're not able to choose your model.

**Dejan Krstic** (00:14:22)

Correct. So the model is chosen by Grok. And the promise here is that based on the prompt you use, the model automatically understands what the job to be done is and would select the model based on that. So if it's an operational task, it will select a cheaper model. If it's more creative thinking, a more expensive model. That's the benefit and the problem with, I would say, Grok, depending on the persona. So a very technical engineer or skilled person wants to have that full control of understanding what model to use. But then somebody who is really new into AI and understanding the models, that could be quite handy because the heavy lifting and the thinking about frontier versus cheap model is handled by Grok.

**Aakash Gupta** (00:15:23)

If you were a product leader today and you were thinking about, okay, I've already got, let's say, a Claude Code seat or a Codex seat, would you go make the case to IT and your CFO that, hey, I need to get all my PMs a Grok Bot license too?

**Dejan Krstic** (00:15:36)

I do. I have both. I also have Claude Code, but I have Grok. And I think for me, Grok I use in a different way. I really see them as a team which I orchestrate. So I could hand tasks over and then go back and understand how they have communicated with each other and really review and continuously optimize, where with Claude Code, I will go in for something, you know, blue sky opportunity and get my hands dirty myself. Let me show you some other Grok Bots I'm using and hopefully they can be high value to you as well. So Mr. Miyagi is my bot I use for my colleagues in order to get their information and my instructors to inform them about all the challenges we've been doing on our course material. So I keep tracking on the feedback they provide as well as providing feedback to them.

**Dejan Krstic** (00:16:45)

Gordon Gekko is my CFO. So here what I'm doing is I'm trying to analyze my token spend and the consumption on the platform, really making sure I fully understand the usage. Am I using the bots the right way? Am I over-engineering some of those elements so Gordon Gekko keeps me on track? MacGyver is the person who is bringing everything together. I don't know, Aakash, if you know MacGyver. It was a TV show in the 90s, so I'm already dating my age. But MacGyver was a person who could build a bomb with anything he could find. But MacGyver here is basically looking for all of the elements I built, I provide, and is updating any tool of choice. So it's updating my Linear, my Jira tickets, is creating an artifact, the status update, and creates all of that for me. And then Miranda is my illustrator. So she is the best person when it comes to design and best practices.

**Dejan Krstic** (00:18:00)

So I use her really to give me the best design choices I have to make for my products.

**Aakash Gupta** (00:18:09)

If you had to define the top use cases of Grok Bot for PMs outside of live AI prototyping, which we're demoing now, what would be the other important one?

**Dejan Krstic** (00:18:17)

I would say really trying to optimize your development lifecycle in general. It's helping you understand, define, evaluate the metrics you have. You can connect it to any tool of choice your company is using to measure metrics, KPIs, outcomes. And based on that, you're able to pull all of the relevant information in order to fully understand how you can address some of those objectives. And then once you have addressed these objectives, you then start to define those experiments you can run and really optimizing it.

**Aakash Gupta** (00:18:57)

So Arnold is the only one building, right?

**Dejan Krstic** (00:18:59)

But all the other bots help. They all are part of this development lifecycle in order to completely optimize and make it more effective and efficient.

**Aakash Gupta** (00:19:11)

So today we've shown people how they can live create prototypes with customers. Are you saying that the PRD is really dead as the first PM artifact?

**Dejan Krstic** (00:19:20)

Yes, for me, the prototypes comes first now. The PRD still exists, but you export from what you build and learned. It becomes an audit trail you can pull from your GitHub repo. And Aakash, we have been trained to write documents before we prototype. Today, I can go from a blank chat to something people use in the time it takes to draft the PRD. So when people use it, I get the evidence and the documents, I think, get more opinions. I still use PRDs, but they have become a record of what I have learned and not a starting point.

**Aakash Gupta** (00:19:59)

That's fascinating. And how important does a PM GitHub repo really become then?

**Dejan Krstic** (00:20:03)

Yeah, I think for me, the GitHub repo is something what Google Docs or Word used to be. It's where all the living, breathing information is about your product. Before discovery lived in Confluence, in Notion, in Google Docs, in Figma, and the code lived in the repo. The moment we touched the code, every discovery document started going out of date. Now picture the whole development lifecycle in one place. The needs, the problems, the opportunities, the hypothesis we validated. And the code will come out of them. So with having the GitHub repo means everybody has the context, engineers, designers, leadership, the AI itself know why we build what we built. And then from the repo, you can export what you need, a PRD, an engineering handoff, a pitch to your executives. All can be pulled as an audit of where things stands at any point, whenever you want.

**Aakash Gupta** (00:21:12)

True. I think a lot of people understate that component of it, the auditability component of it. And why does auditability matter? How would that practically help you in the future when some problem comes up?

**Dejan Krstic** (00:21:25)

Yeah, because you basically have the entire audit history. What has happened a year ago? Why did we decide to move with this feature, but not with that one? You exactly know, right? And we used to create an addition decision log, right? Who was there? What was decided? And you need to look for all of those answers. You don't need to do this anymore. You know, everything is there in the GitHub. Who has approved it? Who has pushed to production? What was the decision? Everything is documented with a full audit trail. I think that is the beauty of really working with the GitHub repo from the beginning of the discovery towards shipping code and maintaining the production-ready system.

**Aakash Gupta** (00:22:08)

So you were a product manager at SoundCloud, at Spotify for years. What Spotify and SoundCloud era PM skills don't matter anymore?

**Dejan Krstic** (00:22:18)

I think spending a long time on specs and documentation before testing anything. At Spotify, Gustav Söderström used to say, talk is cheap, so we should do a lot of it. And I think he was right, right? Talking was much cheaper than building the wrong thing. So spending time on documentation, on specs, was the smart move. That has changed now. You don't have to wait for design or engineering capacity to test an idea anymore. Now you can build a rough version, in a few hours and put it in front of users. So the discussion is still valuable, but it should happen around something real. And as you remember, what I was talking about previously, we also changed that at Spotify. The way we work with our stakeholders, we prototype this, what we do right now, prototyping upfront and then really partnering with users and stakeholders before committing to a bet.

**Aakash Gupta** (00:23:23)

So is this PM builder thing hype? Like should PMs stick to the prototype use case that we talked about here and focus on what are the right problems to solve? Do we have the right prototypes? Or should they really become full stack builders where they're also shipping to production?

**Dejan Krstic** (00:23:39)

I think every PM and especially also product leader has to build now. Now it really depends. Is it the prototype or production ready code? But I think remember that sentence, what got you here won't get you there. I don't think that doesn't hold the way it used to because the bar itself went up. So we used to say crossing the chasm, becoming a leader, you stop working on the product and start managing the people. If I can't build, I can't judge what my team builds with AI. And I can't tell a real prototype from a nice demo. Now, I think building is how I test my own ideas before I ask anybody to spend the sprint on them. And again, I'm not saying every PM should build production code. However, every PM should be able to get an idea in front of real users without waiting on anybody.

**Aakash Gupta** (00:24:36)

That's a really interesting point.

**Aakash Gupta** (00:26:53)

Do we need to have designers or product leaders look at the prototype that we as PMs are creating before we put it in front of the customer?

**Dejan Krstic** (00:27:03)

I think there is also a lot of discussions around the AI builder and will everybody become a generalist. I think if we build the right architecture in place and we have experts really defining what good looks like, a designer designing the best practices, a design library, all of the components, a product manager defining how to process and go through the development lifecycle, staff engineers building the architecture around how our systems need to operate. I think then it is possible that there is a builder who is really responsible for the end-to-end journey, but that person cannot be really deep in specific domains. So I would say, no, there will always be a need for those experts, but those experts will create the guardrails and the foundations to enable those builders to execute. And I think this is nothing new. If you think about the Team Topologies work, right, we have stream aligned teams, we have expert teams, and we have platform teams.

**Dejan Krstic** (00:28:22)

And the platform teams build the capabilities and enable those stream aligned teams to act and move fast. I think it's just another way to think about it.

**Aakash Gupta** (00:28:34)

Dejan, if people enjoyed today's episode, where can they find you online?

**Dejan Krstic** (00:28:38)

You can always reach out to me on LinkedIn. It's Dejan Krstic and more than happy to answer any questions you have.

**Aakash Gupta** (00:28:46)

And you are obviously the CPO at Product School. How can Product School help people learn skills like this?

**Dejan Krstic** (00:28:52)

Yeah, so our goal is to really help you at any stage of your life cycle as an AI builder. If you are very new into product management or AI, we have courses like product foundations, AI product management, and vibe coding. and then we help you upskill and become even more professional with courses like agentic workflows and orchestration, AI evals, and then becoming a true expert with your AI product strategy. So really meet you where you are and help you upskill step by step towards becoming an AI builder.

**Aakash Gupta** (00:29:33)

All right, guys, if you enjoyed what you saw today, I think you'll enjoy their courses. Be sure to tell them that you came from Aakash's podcast and let me know down in the comments below. Should I have more guests like Dejan? What content should I have in the upcoming episodes? And we'll see you then.
