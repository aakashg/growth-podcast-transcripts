---
title: "How Hims & Hers Uses Evals to Let AI Talk to Patients"
subtitle: "The PM playbook Hims & Hers used to put an AI agent in front of patients. "
date: "2026-12-02"
host: "Aakash Gupta"
guests: ["Dheerja Kaur"]
speaker_names: "substack"
substack_url: "https://www.news.aakashg.com/p/evals-llm-judge"
youtube_url: "https://www.youtube.com/watch?v=OSnO198v4HA"
duration: "01:02:46"
word_count: 12592
source: "Substack episode transcript (aired audio)"
---

# How Hims & Hers Uses Evals to Let AI Talk to Patients

*The PM playbook Hims & Hers used to put an AI agent in front of patients. *

**Aakash Gupta** (00:00:00)

So the topic everybody keeps talking about is evals. It's pretty much the new PM skill that everybody needs to master. How do evals work in this context?

**Dheerja Kaur** (00:00:09)

You know, we go through kind of like the classic loop of eval-driven development where you're testing, you're releasing. We also have an LLM judge that's live in production that's scoring an answer before it even gets sent to a customer.

**Aakash Gupta** (00:00:20)

So you still have a role that is AI PM. Why is that a different role? Why isn't every PM just an AI PM role?

**Dheerja Kaur** (00:00:26)

You have to understand the technology at a deeper level and how to work with those engineers. And it just looks very different than like historically product development looked like. So that's the difference really is like, are you actually building an AI product or are you a PM who uses AI?

<!-- sponsor -->
**Aakash Gupta** (00:00:39)

How could I become a successful AI PM in a regulated industry? I have a favor to ask. Please make sure you're subscribed on YouTube and Spotify. And if you want a year free of my favorite AI tools, including Bolt.new, Airtable, Speechify, Descript, Magic Patterns, Linear, Arise, and Mobbin, be sure to check out my bundle at bundle.akashgupta.com. Now into today's show. Theirda Kaur is the CPO at HIMS & HERS. Before that, she was CPO at the SCIM. She was the first engineer PM at Grantland. And she's one of the few consumer leaders that has shipped in finance, media, and healthcare. Theirda, welcome to the podcast. Thank you. I'm excited to be here. So those three categories that you've shipped in, they seem to be adopting AI pretty quickly. Yeah. What's your take on that and AI adoption in these regulated industries?

**Dheerja Kaur** (00:01:46)

Yeah. So first, I'd just like to say my joke about my career is that I've worked on the vegetables because these are things that people don't naturally like to engage with. Like you'd probably rather be on like TikTok than engage in your finance app or your health app. Right. So it's a hard consumer problem. Right. It's like, how do you build. Delightful, engaging consumer experience in a category that people are inherently have like a negative relationship with sometimes. I don't have like the perfect secret sauce, but it's been like a kind of common theme across my career in terms of the AI piece. So I do think that finance and health care have a lot of overlap because if you think about it. One is these are systems that are super archaic traditionally, very inaccessible. Like you think about the markets, you know, when Robinhood first launched, it was the first time that it didn't cost $10 to place a trade.

**Dheerja Kaur** (00:02:33)

Every single trade used to cost $10 before Robinhood. Commission free trading, massive democratization, right? I probably don't need to tell you like how bad the healthcare system is and like how archaic that is and how hard it is to navigate. And so I think what's happened with AI and LLMs, like no surprise to everybody, is that This technology has suddenly enabled you to break down these massive barriers and enable what really rich people get in these industries, like financial advisors or concierge doctors at scale, right? The quality of that experience at scale in a way that's super accessible. I think everybody has their own experience with AI and health especially, but I think health is like the number one topic in OpenAI, Anthropic. It's the number one use case for AI because it is so broken and suddenly you finally have a thing, a technology that can actually dot connect across a very archaic and broken system.

**Aakash Gupta** (00:03:29)

Why is it though that it's almost showing up in these regulated places before the fun stuff?

**Dheerja Kaur** (00:03:34)

Yeah. I mean, I will say, I think from that perspective, finance and healthcare are a little bit different because finance, I think, I don't think we've yet seen like the killer AI product in finance. Like I think everybody's dabbling in it, but in health, I think it's just this like acute problem that everybody feels every single day. Right. And so suddenly you have this product where I'm sure we're all doing this. You can talk to it about how you're feeling every single day, your symptoms, the different components of what you're experiencing across your health. And it is truly and sadly the only thing you can interact with that can actually help you across that journey, right? Because our healthcare system is extremely siloed. Doctors and specialties who don't think beyond their specialty. You have systems where you have to go to different offices, different urgent care specialists, and there isn't a single thing, a single entity, a single body that is looking at you holistically.

**Dheerja Kaur** (00:04:28)

And finally, you have that. So I just think it's the acuteness of the problem. It just is. I think that that is the number one problem in America today.

**Aakash Gupta** (00:04:37)

The same reason it's regulated is the same reason people are turning to AI.

**Dheerja Kaur** (00:04:41)

Yeah, I think it's regulation. I also think in healthcare, it's the incentive system. You've got insurance. You've got the entire system crafted around incentivizing efficiency and siloing. And again, LLMs can completely break that model.

**Aakash Gupta** (00:04:56)

So HIMSS and HERS has undergone a pretty big transition from kind of point solutions for very specific healthcare needs, maybe AI, Want to solve this particular problem that I have to more of an AI native full solution. Why that shift? Why you guys? What's the mode around that? Why have you taken this direction?

**Dheerja Kaur** (00:05:19)

Yeah, for sure. Okay. So when I first, you know, talked to HIMSS about joining, I didn't fully understand what the company was going after. And I had this magic moment. That made it so obvious to me that if anybody is going to actually solve this problem in healthcare, it's at this company. And that's not just a pitch. Like I really do believe that. So the way I would think about it is that we believe there are three components to solving the proactive longitudinal healthcare problem for your average consumer. The first is diagnostics, right? Like we need to get a picture of your full body, right? And that's across blood testing and biomarkers. It's across wearables data. It's across like your medical history. Even more advanced testing, like genetic sequencing, right? There should be this living, breathing picture of your health. And unfortunately, it's really hard to get that today, right?

**Dheerja Kaur** (00:06:06)

I'm sure pre-AI, I think everybody had Google Drive folders with their different documentation and fragmented data everywhere, your wearables, your history in different places. And so being able to create a single living, breathing home for all your health data is really powerful. And for us, our big investment has actually been in verticalizing lab testing. So we are able to ship you an at-home blood testing device, send it back to our own lab processing facilities, and own the full data loop there so that we can actually get this ongoing picture of your health. So that's the first. The second piece is the actual medications. How do we actually improve your health? And this is actually where the company has put the most investment historically. So we are Fully verticalize in that as well. So we offer treatments across all these different conditions like mental health, weight loss, hair loss, sexual health, et cetera, hormonal therapy.

**Dheerja Kaur** (00:06:58)

And we do have the ability for us to actually personalize those treatments. So we can say, hey, based on your blood test, Here's the exact dosage of cholesterol medication that we're going to prescribe for you. And then as your levels improve over time, we can actually change that dosage over time too. Or we can combine what you need, cholesterol, supplements, weight loss drugs. These are all things that we're able to provide a full stack solution for and be extremely personalized. I think of it as almost like precision medicine. And so that full loop is incredibly hard to build and find, right? Having the health data, including the The full stack and the verticalization of blood testing, in addition to the verticalization of treatments and being able to actually offer the thing that helps people improve, takes years and years of capital investment to build that capability.

**Dheerja Kaur** (00:07:50)

HIMSS has that today. And then the third piece is what you're getting at, which is the actual care doctor experience, right? And we have over 1,000 providers on our platform today who prescribe and diagnose for these different treatments and medications. And we're building the AI layer on top of that, which is basically like, hey, can we take the best of both worlds where you have what LLMs can do in terms of dot connecting, providing proactive support, looking at that closed loop of data and saying, hey, what does that mean for what your treatment should be? And then you have The real humans in the loop for the actual diagnosis and prescribing and that kind of like human support. Again, we have all of those components. And so the consumer experience that we're building is, you know, imagine a world where you're a HIMSS or HERS member.

**Dheerja Kaur** (00:08:34)

And on an ongoing basis, you have ongoing like lab testing and diagnostics. You have your hyper-personalized treatment plan. And then you have this what feels like a concierge doctor in your pocket with AI and real doctors in the loop. And again, I think we're one of the only companies who actually has the capabilities to build all of that. And a lot of that we've already built today, which is super exciting.

**Aakash Gupta** (00:08:54)

AI is making it faster than ever build and ship products, but deciding what to build, that's becoming the real bottleneck. And part of the problem is that everything that teams need to make that decision is disconnected. Customer feedback lives in one place. Prioritization happens somewhere else. The roadmap gets rebuilt for leadership and the work engineering is shipping lives in Jira. So when priorities shift, the roadmap is already out of date. And when someone asks why an idea made the cut, the evidence behind that decision is buried somewhere else. Jira product discovery It brings those pieces together, helping teams make better informed decisions, build living roadmaps and connect their plans directly to delivery in JIRA. Let me show you what that looks like. This is my discovery project. Every idea has the insights behind it Things like customer quotes, support tickets and usage data, along with the fields my team uses to prioritize.

**Aakash Gupta** (00:09:48)

Here's the roadmap. Same ideas laid out on a quarterly timeline. I didn't rebuild anything for this. It's a view on current. To share it with leadership, I publish it. And because the link is live, when priorities shift or something moves next month, the roadmap they already have updates to. So that's the living roadmap. The second piece is connecting discovery to delivery. Say this idea is committed for next quarter. I open it, go to the discovery tab, and create the delivery ticket right from there. It lands in an epic in the engineering team's JIRA project, already linked back to the idea I came from. As engineering moves that work through their sprints, this progress bar fills in. Add the delivery progress field to the roadmap view, and the link leadership already has shows where each item actually stands. So nobody has to ping me or set up a status meeting to find out.

**Aakash Gupta** (00:10:46)

That closes the loop. The reasoning stays with the idea, the roadmap is a live view of it, and the work engineering ships stays

**Dheerja Kaur** (00:10:52)

tied to why it was built in the first place.

**Aakash Gupta** (00:10:55)

If your team already runs delivery in Jira, try Jira Product Discovery, link in the show notes. Walk us through it. What does the provider experience look like? What does the patient experience look like? How does that come together in the app?

**Dheerja Kaur** (00:11:07)

Yeah. So one piece to contextualize is we're very early in that new consumer experience journey. So a couple of months ago, we launched Greenfield, new app. And I can talk about some of that, too, which is super fun. How often do you get to build like a Greenfield zero to one app at scale? You know, we launched a whole new app and we started with hers and weight loss since that's actually the most complicated journey that we see today. Side effects, plateauing. It's a tough journey that people are on. And it's just the very beginning, right? So we started with this single-use case. And then, obviously, we're expanding from there into that full picture that I described. And so the experience that we built was basically, hey, super simple consumer product. This is a two-tab app. Your home screen is what we call a group chat with your agent and your doctors, where it feels like a single-threaded conversation.

**Dheerja Kaur** (00:11:59)

And it is a single-threaded conversation, where You're getting proactive support from the agent. You're getting responses to your questions. And then any time it requires like a real doctor's guidance, they just are part of that conversation. There's no switching, right, where I think today sometimes people are in chat GPT or Claude and then they have to like copy paste that and bring it to their doctor. This is just like one seamless consumer experience. And it's pretty magical. And then the other part of it is, like I mentioned, this sort of like living, breathing picture of your health. And so for HERS weight loss customers, we actually ship you a free Bluetooth scale as part of your membership. And that auto syncs to your AI companion and your app. And so, you know, you step on the scale, you know, if it notices that, hey, you might be plateauing, it reaches out to you.

**Dheerja Kaur** (00:12:45)

Hey, maybe we should consider talking to your doctor and changing your dose. Let's bring your doctor into the conversation. Or, hey, how are you feeling? Like, how are those side effects doing? You know, it's just a very like kind of high touch, proactive experience that's connecting your data. This agent that feels like that companion. And again, doctors right there in the conversation. So you're not like bouncing between all these different places. And again, it's very magical. I am using that word a lot because like I can't express enough how amazing it is to have agents and doctors like in one conversation, no passing between, no context switching for you as a customer. And it's pretty awesome. So that's the consumer experience. And then on the provider side, so for those of you not familiar with health care, There's a term called EMR, which is kind of like an industry term for essentially like how doctors look at a patient chart, right?

**Dheerja Kaur** (00:13:33)

When you go to the doctor, you probably see they have like your chart up and they're looking at your history and all of that. And so we have that tool for our doctors. It's a big part of what we build.

**Aakash Gupta** (00:13:40)

So electronic medical records? Exactly. Yes.

**Dheerja Kaur** (00:13:43)

And so we've always had that. But now what's happening is that we've integrated AI into that product for doctors. So there's a super streamlined summary of the patient's medical history. Their current treatment plan, you know, anything to know about side effects that they've experienced or things like that. And then it also tees up what's happened in the conversation so far. So in that exact moment, the doctor is able to say, okay, got it, understood. Let me respond in a way that makes it clear that I actually have the right context. And then the best part is, you know, when that goes into the conversation, and again, you'll hopefully see this in the demo. The agent actually then like takes the handoff back from there. It's like, okay, do you have any follow-up questions? Things like that. It's really cool. And it's just, I'm really proud of it.

**Dheerja Kaur** (00:14:24)

And again, like I said, it's just the very beginning.

**Aakash Gupta** (00:14:28)

So obviously there was a team of PM, engineer, designer, and I guess this other key team member, doctor.

**Dheerja Kaur** (00:14:35)

Doctors, yes.

**Aakash Gupta** (00:14:36)

Building this agentic product, which I imagine you had a lot of... I would as a product leader have a lot of nervousness around making sure that it's built correctly. So walk us through how that collaboration works and how you actually build this type of a product.

**Dheerja Kaur** (00:14:53)

Many layers to this. So I think first it's important to understand that, you know, this company has been around for years and that's massive, right? Because we're at scale. We're serving millions of customers. And so, you know, you're not starting from scratch, which is massive in the LLM space, obviously. And then big part of the way we build products in general, but especially this product, is that we have a clinical team. So we have medical leads in each of our specialties. Weight loss, hormonal therapy, et cetera. And they're just like experts in their field. They're incredible. It's actually really fun for PMs and engineers, right? Because you get to sit side by side with them and you take what we call or what they call clinical protocols, right? Which is like documented guidelines for Each different category, the treatments, you get really detailed on this stuff, right?

**Dheerja Kaur** (00:15:39)

Like think about things that are a doctor's training codified into writing, right? And then you get to like then turn those into essentially code. Right. And so, you know, Mo likes to say this a lot. He's our CTO that, you know, essentially we treat clinical protocols as code. They get checked in. They're ever changed to make, you know, that becomes checked in as well. And so like even our clinical team gets sort of trained on like how to write, how to kind of be an engineer. And obviously a lot of the PM and engineers job is to like actually translate that right in the right ways. But they're sitting side by side like every day, every week. And then once this thing, you know, is getting into dogfooding, you know, there's like a daily clinical standup to triage what's going on, what we're seeing. There's a whole set of protocols around that.

**Dheerja Kaur** (00:16:24)

And they're truly like embedded on the team and part of the cross-functional team.

**Aakash Gupta** (00:16:27)

So the topic everybody keeps talking about is evals. Yes. Pretty much the new PM skill that everybody needs to master. How do evals work in this context?

**Dheerja Kaur** (00:16:38)

Yeah. So we, I mean, very common in this space, like, you know, we follow eval-driven development, right? And I think, you know, that's definitely a key part of the PM job. We also have an entire evals team on the Applied AI team as part of that. We, you know, we go through kind of like the classic loop of eval-driven development where you're, you know, You're testing, you're releasing. We also have an LLM judge that's live in production that's scoring an answer before it even gets sent to a customer. And so we have a couple different components of that. I would say it's also more than evals, to be honest. So one of my favorite examples for our AI PM team is that when we first started playing around internally with the V0 of this AI companion, we all felt like it was just really... Cold and very clinical because it was basically built off of just these clinical protocols.

**Dheerja Kaur** (00:17:27)

We hadn't yet kind of built the actual human layer of that and the consumer experience that we wanted to create. And so one of our PMs, just as one example of many, put together a personalization rubric. How do we actually define what feels like the type of personal conversation we want to have with our customers? And so that's anything from – and that's across like nine different dimensions. So anything from does it know you? Is it aware of your context? Does it know your treatment plan? Does it know your journey? Does it know your goals? The emotional context that you're on? The second is kind of mapping that to the clinical protocols and the guidelines and synthesizing the information in the right way. And then the third is like voice and tone. What type of warmth are we looking for? And that actually varies between our two brands even.

**Dheerja Kaur** (00:18:10)

And so those are the types of things that I see our PMs also doing, not just evals, you know. It's such a key part to me of how do you become a consumer PM that's AI, right?

**Aakash Gupta** (00:18:20)

The two brands being hims. Hims and hers. Exactly. Two different experiences. Yeah.

**Dheerja Kaur** (00:18:24)

And even between the different treatment journeys, you might have different approaches, different tones. I mean, that can get a little bit complicated and there are tradeoffs to that. But, you know, the reality is somebody who's on a weight loss journey might look different from somebody who's on like a peptides product who's different from somebody who's on like hormonal therapy. So how do you work that in and codify that?

**Aakash Gupta** (00:18:42)

So it's a lot more than evals, but let's go deep on evals for a second. What does the evals team focus on and how do the PMs collaborate with them? Let's make it more concrete. So like 100 responses, like these are good responses, the tone here is good. Exactly, yeah.

**Dheerja Kaur** (00:18:58)

So basically you're writing your evals based off of like the clinical protocols, for example, right? Like how do I define what is accurate from a clinical perspective? And then you're laying around these additional dimensions like this personalization rubric. So we have a rubric, let's actually create an eval off of it.

**Aakash Gupta** (00:19:12)

Does that make sense?

**Dheerja Kaur** (00:19:14)

And then you're essentially in real time as you're running these things in the wild. You're essentially live evaluating and then iterate on your evals based off of that.

**Aakash Gupta** (00:19:24)

So your offline evals are really important when you're like developing the first version of the product. But after that, you're mainly focused on what's live, how are people experiencing it? Okay, got it. And does the evals team, are they still managing that once it goes live? What is the PM sort of collaboration model with them?

**Dheerja Kaur** (00:19:45)

I mean, it's a small team, right? So when I say evals team, like we have one applied AI team across like PM, engineering, and that, you know, there's an evals component of that team, you know, there's the, you know, et cetera. So, I mean, again, we're, I would say this feels very much like a startup, right? And so we have like a small group of people, daily stand up, looking at conversations, but also looking at, you know, LLM judges, looking at the evals, looking at what's being triggered in production and like triaging them every single day. And then we have a lot of internal dogfooding as well.

**Aakash Gupta** (00:20:18)

What can you share of the early success of this product?

**Dheerja Kaur** (00:20:20)

Yeah. So it's really exciting. Like I said, you know, we're only a couple of months in, rolled out as an experiment, right? Not fully at scale yet, but we're already seeing 3x the customer engagement, which is like kind of insane, you know? And we're seeing the AI companion. Resolve 80% of conversations without needing a human in the loop, which is just massive. To have that on day one is kind of crazy. And that's even before we've really started to scratch the surface around being proactive, not just reactive, right? Because what we've started to do since launch is that the companion is now practically reaching out to you. Like I said, if it notices that your weight is plateauing or, hey, you hit a celebration or you hit a milestone, let's celebrate that. Let's check in on how you're doing. And that's really where your engagement loop comes into play.

**Dheerja Kaur** (00:21:02)

And we haven't even scratched the surface on that. So it's super exciting.

**Aakash Gupta** (00:21:06)

So talk to me about the team behind this, how they work. How has that changed? Are you guys embracing sort of the AI-pilled way to work? And what are the components that have been most successful for you?

**Dheerja Kaur** (00:21:18)

Yeah, for sure. So I would say this team especially, I mean, these are all AI folks at their core, right, across engineering and PM. Doctors are now getting AI pill too, you know, right? Because they're all operating in kind of the newish way of working. I say newish because, you know, I feel like we're all there. But yeah, I mean, it's kind of some of the stuff that I think you've talked about in your podcast, right? So if you talk to the team, you know, they're not using, you know, classic project management tools or classic like sprint planning processes as much as they are. Operating extremely lean, extremely fast. They have like a Git repo where PRDs, if you even want to call that anymore, you know, specs are basically committed into Git. Sometimes you're just auto-generating PRs based off of that, right? And you're operating in like a super, super kind of code-based environment, you know, where you're getting from like spec to code in hours, if not minutes sometimes, you know?

**Dheerja Kaur** (00:22:10)

And obviously you have all the checks and balances on top of that. So... It's fun.

**Aakash Gupta** (00:22:13)

Specs in GitHub, huh? What does that look like? Oh, yeah.

**Dheerja Kaur** (00:22:16)

Actually, most of our teams are doing that now. That's crazy. Yeah.

**Aakash Gupta** (00:22:20)

So is planning run out of GitHub, too?

**Dheerja Kaur** (00:22:22)

Planning has not been solved yet. Let's put it that way. I think the quarterly, yearly planning process around... Business goals, you know, what our roadmap bets are and all of that. That's still a little more traditional. I think what we're seeing is like on the ground product execution is getting a lot more. Similar to like what you talked about in your past podcast, like a team OS type.

**Aakash Gupta** (00:22:42)

Yeah. What have been the benefits of a team OS for you guys?

**Dheerja Kaur** (00:22:45)

Yeah. Well, so I think one is like shared context layer, right? Like we all are pulling from the same or they all, you know, every team is operating a little bit differently, but, you know, they're all pulling from like the same data, the same information. I mean, this is like table stakes stuff, but a lot of the like, Nitty-gritty manual tasks of reporting on data, experiment decisions, flagging and monitoring gaps and what's happening in production. All that stuff is happening in one single place that everybody can pull from. I think really what we're seeing with the AI team is that there's Yes, there's this shared context layer, but then there's this workflow perspective of it, like I mentioned. You're getting specs checked into Git. Engineers are pulling those down. Those can get auto-generated into code in some stages, sometimes designs. I think every team has a different flavor of that workflow, but I think that's the dream state.

**Aakash Gupta** (00:23:37)

Very cool. So what's your take as the leader? Like, are you pushing your teams to embrace all of the latest new AI workflows as soon as they come out? Like, how are you guys properly piloting and figuring out which ones of these things you're going to take on? Because it feels like there's a new one every single day. Now they're talking about instinct. It's like, are we going to all embrace instinct all of a sudden?

**Dheerja Kaur** (00:23:58)

Yeah. So we... I think we're probably doing what most companies at this stage are doing, which is you can't be prescriptive, right? Because if you say, okay, everybody's going to now use this tool and this is exactly how we're going to do it. And then you have to like go through change management every single month, basically, if not sooner, like you just don't do that. And so we've been pretty explicit with the teams across product engineering, design, even like the business teams that we're going to operate in Wild West mode and it's going to be fun. So here are some Tips and tricks and tools like we set up a Git repo for like basic team OS setup, you know, so that we actually hold inspiration from your podcast on. There's also like a PMOS version of that for like PRD templates and things like that.

**Dheerja Kaur** (00:24:39)

So people can just sort of get up and running with they don't have a place to start from.

**Aakash Gupta** (00:24:43)

Nice.

**Dheerja Kaur** (00:24:44)

But then make it your own. Right. And then have like tons and tons of forums for people to share what they're doing. Right. And it's been awesome. Right. I think it's been very organic. And what it's felt like is everybody's a builder again and trying stuff. And I think you have to just embrace the Wild West of that. We have been also hesitant to go out and adopt new like kind of enterprise level tools for that reason. Because I do think that, again, because then you have to get into like change management, onboarding. And by the time you've done that, is there a new and better tool out there? And so we've let Teams, you know, use the basics, right? Obviously, everybody has Claude, you know, et cetera, and kind of build their own tools, you know, and see how far you can get with that.

**Dheerja Kaur** (00:25:24)

For example, like our TPM team built an entire in-house roadmap tool for us that auto pulls from JIRA, you know, all of that. And so I think, again, I definitely feel like it's way too early to know what, like, the right processes and tools should be. And you got to be in this, like, Wild West, figure it out.

**Aakash Gupta** (00:25:40)

So it's kind of like... I'm hearing like three different things in your strategy. Number one, you're actually getting people access.

**Dheerja Kaur** (00:25:49)

I think a lot of the healthcare PMs, although

**Aakash Gupta** (00:25:51)

you said it's obvious, they actually don't even have access to Claude that I'm talking to. They're stuck on Microsoft Copilot. Maybe they have chat GPT, but they don't even have MCPs or API connections. So give people access. Number two, Give people a scaffolding if they want a starting place. Totally.

**Dheerja Kaur** (00:26:10)

No cold start.

**Aakash Gupta** (00:26:11)

On what we think could be a good thing. And for us, it sounds like it's PMOS and TeamOS as that scaffolding. And then the third thing, which maybe is the most important, is don't be overly prescriptive. Let your best people discover what the new stuff is and then bring that to the rest of the team. 100%.

**Dheerja Kaur** (00:26:29)

Totally. Yeah.

**Aakash Gupta** (00:26:30)

It sounds simple because we just made it three ingredients, but I would guess 90% of teams aren't doing that, right?

**Dheerja Kaur** (00:26:37)

I always wonder that if I'm totally honest, because sometimes, I mean, as a product leader in this day and age, I worry every night, like, are we behind? Everybody has that, right? The anxiety around being AI-pilled enough is real.

**Aakash Gupta** (00:26:52)

Okay. Right?

**Dheerja Kaur** (00:26:53)

Like, I think that's true. Like, if you talk to folks in the industry, and then, of course, there's the anxiety around that everybody has around, like, I have agents that can do so many things. Am I doing enough, right? Yeah. So, yeah, I'm not sure, actually. Like, I think at least in tech companies, and to your point, I think industry by industry, this looks different. I think that this is most of what I'm seeing, you know, is that, like, everybody's just building again, figuring it out, and everybody's coming at it with this mentality of, We don't know what this job is going to look like. We should completely first principles this, you know, and like play around and have fun. And like I said this before, I'm having the time of my life. Like this is the most fun I've had in my entire career since I was an engineer, you know, and I think that's super fun.

**Dheerja Kaur** (00:27:33)

I imagine there's a spectrum for sure.

**Aakash Gupta** (00:27:35)

At the CPO level, what's changed? How has your life changed?

**Dheerja Kaur** (00:27:39)

Ooh, that's a good question. I was talking to my husband about this because in some ways the anxiety is there because a lot of my job hasn't changed, right? Like, you know, you still have to, like a lot of the tactical pieces of it have changed, right? Like I think a lot of people have like chief of staff agents, right? That are teeing up, like even teeing up the prep for this podcast, you know? And kind of like running down meeting prep and doc creation and all that fun stuff. I also created like a Deirdre AI agent to... I try to codify my product judgment. So, you know, I'm just like playing around with the stuff. But what I'm finding is like that those are more efficiency gains still for my job because a lot of my job is like running a team, you know, and setting strategy and direction and then like reviewing work and giving feedback and figuring out where the consumer product is going.

**Aakash Gupta** (00:28:26)

Not to mention hiring a good team.

**Dheerja Kaur** (00:28:28)

Yeah. So, you know, so it is true that what I'm trying to do is like how much of that judgment and kind of role can I like continue to codify to like really get Sort of the step change benefits. But I kind of paused on a lot of the like my job aspect of it. And it's like, hey, actually, the mentality I should embrace is that most of my job should actually be about like enabling that on the teams. Right. Like that's where you get the most leverage as a business, you know. And so it's less about like. AI pilling the CPO job and more about my role now shifting to being how do I unlock the benefits of this technology for the teams and getting in the details on that, trying to code stuff myself, trying to play around with different workflows myself. And that's been the fun part.

**Aakash Gupta** (00:29:09)

Coding stuff yourself. And you mentioned being a builder. What's your take on this? LinkedIn, they actually renamed their APM program to Associate Product Builder. Recently had Srini Raghavan on CPO at Freshworks. He thinks that The PM role might be replaced by the product builder role in the future. Do you think that's likely? Are you embracing the product builder role?

**Dheerja Kaur** (00:29:31)

You know, it's so funny. This reminds me of, do you remember when Airbnb, I forget how long ago it was, but they were like, we don't believe in the PM job anymore. There's a lot of these like hot take narratives. And I kind of ignore a lot of it because I think it really is just This like constant renaming exercise or like reinventing of the fact that you still need this fundamental job. What you call it and like what you title it, it

**Aakash Gupta** (00:29:57)

just doesn't matter.

**Dheerja Kaur** (00:29:58)

Like I love that product builder. Great. I do think product manager if you really boil it down Like that's kind of a crappy title because it kind of implies that all we do is just like ring lead and we don't actually have like judgment or we don't build and we're not hands on. But like transparently, even pre-AI, the best PMs are like builders at heart. Right. So I think this is a little bit of like you get lost in the The spicy hot takes on LinkedIn and narratives, right? And so I love it. Great. We can all call ourselves product builders now. I don't think that actually changes the fundamentals of the job and what you look for. I think what you are saying, and I'm sure you've seen this a lot when you talk to folks, is that there are a couple of things that are happening with the PM role or PD or PB role now.

**Dheerja Kaur** (00:30:37)

So one is it is causing the folks who spike on the fundamentals. So I'm talking like Judgment, instinct, taste, all the things that we say are important in AI, and just drive, hustle, ownership, build, get shit done. Those are the things that spike even more than they used to. But those were the things that most companies that looked for great product people looked for, like horsepower. And then the people who spike more on just the tactics of the job... But don't necessarily spike on that first bucket. I think that's the real tension, right? And the reality is like, you know, Zerp era, like hyper growth in tech, the PM job sort of exploded. And so you have quite the spectrum of skills. And it is true that there are often like different flavors of PMs. And I think those who spike in the fundamentals will just be the most valued people at a company, even though I'm a little biased, obviously.

**Dheerja Kaur** (00:31:31)

And then those who are spiking more on like the tactics of it. I mean, sure, I think you can reinvent yourself and all of that, but like the tactics are getting automated away.

**Aakash Gupta** (00:31:40)

Briefly covered the fundamentals, but if you had to define them into like clear buckets, like these are the three to four skills you should be thinking about, what would those be?

**Dheerja Kaur** (00:31:48)

Yeah, for sure. And again, I will say this has not changed. Like I have looked for this in the last like decade of product hiring. And I think it's easy to anchor to, like I said, some of more of like the outputs and the tactics and not do enough to like interview for the fundamentals. But these fundamentals have not changed about what makes a great PM. So the first is, yeah, like I just said, so just like core product intuition, judgment, decision making, taste. And it depends on what type of role you're talking about, like AI PM versus pure consumer PM versus platform PM versus growth PM, like how judgment and Decision making manifests look a little different. Right. But the reality is like the highest leverage job for a company is somebody you can like make the right calls. Right. And like use their reps that they've learned, use their intuition that they've learned or just like the raw intuition that they have to like make the right calls.

**Dheerja Kaur** (00:32:38)

That's it. Like that is the number one thing. Second would be this is especially when you apply to like this to more junior folks. It's just like high slope, high horsepower. Like you just know and you can interview for this and they're like ways to interview for it. But like. Somebody who is just like a sponge, super high intellect, high horsepower, high slope, maybe doesn't have as much of the first sometimes because they just haven't been around the block enough. They don't have the reps. But like the second they see something, they pattern match and they pick it up and they apply it the next time. That I will pick over experience any day. Over deficiencies. And then the third is like these are all soft because like we're saying like. The tactics of the job were dramatically changing, right? So I don't interview for tactics anymore as much, right?

**Dheerja Kaur** (00:33:18)

It's like, yes, you understand that they can do the job, but these three things are the things that get them to do the job well. The third is just that ownership and drive. You were just hungry, right?

**Aakash Gupta** (00:33:28)

Being high agency too, right?

**Dheerja Kaur** (00:33:30)

So high agency, especially when you're in these regulated industries, to be honest. At Robinhood, I think the best PMs at Robinhood Are the ones who would just be like, okay, there's all this like ambiguity around, you know, this legal question, for example, right? I'm going to go read the law. I'm going to figure this out and partner with legal and just like embrace that. And I just think that like those have always made the best PMs at every company.

**Aakash Gupta** (00:33:53)

So, yeah.

**Dheerja Kaur** (00:33:54)

And then like, again, the tactics of how you execute are looking, it looks so different now than they did, you know, four years ago. And I think really smart people who have those three things can figure that out. They can adapt,

**Aakash Gupta** (00:34:06)

especially if they're given the right scaffolding. So how do you find these PMs now? What's your process look like these days to hire PMs?

**Dheerja Kaur** (00:34:16)

We do interview loops. We do case studies. We've integrated AI into all of that. I would say I try not to repeat things that I

**Aakash Gupta** (00:34:22)

think people have heard a lot.

**Dheerja Kaur** (00:34:24)

My favorite interview is maybe old school of me, you know? But it's like we're going to spend an hour, and you're going to take me through the hardest product and problem that you've ever shipped. And I need you to take me through every micro piece of it along the way. We're going to go really deep. And we're talking like, okay... Wait, this metric moved this, but this didn't. But like, what about this? And like, what were the four experiments you shipped right after? And like, and just like, because it's the best pressure test of like the, can you take a curveball, you know, and the judgment and the decision making along the way? Because there are a lot of PMs who can talk the talk in case studies and interviews, right? Like there are books on, you know, there are books on these things, you know?

**Dheerja Kaur** (00:35:03)

And so like really putting them to the test on like, explain every little decision that you've made along the way and how you corralled and what, Like, the gnarly problems that you had to work through. It just picks people apart, usually. And then, like, you know, I think now we're trying to figure out how do you test for people who are also builders? Going back to what you were saying earlier, because the way you execute the job just looks different. Like, your classic prototypes before PRDs, like, Are you just ready to get your hands on keyboard to try something versus just write docs and send them over the line or send them over the fence? And so I think there are ways to do that. And we were playing around with a few different ones. But again, maybe I'm just old school, but I think they're just those fundamentals that are going to be true no matter what

**Aakash Gupta** (00:35:45)

age we're in. That's interesting that you mentioned prototypes before PRDs because I wasn't sure when we were talking about specs and GitHub earlier, I wasn't sure if specs still played a key role. But the prototype is really the main sort of, because the PRD, what did we used to use it for? Basically, it was like a gating document. I'm gating that legal has signed off on this, compliance, product marketing, everybody. So is there still a role for something like that?

**Dheerja Kaur** (00:36:13)

Yeah, it's interesting. So one is the PRD did used to be the beginning of the process. And I think for a lot of those products, a picture says a thousand words, right? So to be able to articulate, okay, not just my problem statement, but also like here's the thing I'm envisioning. Yeah. It's also just more fun. Like I'm telling, like what PM would prefer to write a doc on that to explain it than like make something cool, you know? And I think that happened pretty early on in AI, right? Like I think that was like one of the first use cases for PMs, which was like, whoa, I can like, whoa. I can bring this thing to life and it's so much easier to explain the way I'm thinking about this and then me in design can jam on this from here, you know? So that think has been great.

**Dheerja Kaur** (00:36:56)

You know what I mean? That has been around for a while now.

**Aakash Gupta** (00:36:58)

Just to pause though, not everyone is sold on that if I'm honest. Interesting, really. If you go look at the Itamar Giladz of the world who's very evidence -based product management or even Marty Kagan has cautioned against this. He says, Because If you start building the prototype, you can anchor the solution way too soon. But you guys haven't found that to be a problem.

**Dheerja Kaur** (00:37:18)

No, I think a lot of that depends on the talent itself and the partnership between product and design. Assuming you have design. If you don't, then you got to do it. Then that is it. Because the best designers in the world are the ones who are like, okay, I think I understand what you're saying. But I'm not going to take that at face value, right? So like, let me rev on it. And so what we've seen, honestly, we do this amongst the exec team too. We'll just exchange protos, you know, to like rev. We had the Slack channel for like, what does the app look like in the future? And it was just like myself, our founder, like a bunch of like, we were just like literally exchanging cloud protos like every day. And it was just fun. And you're just revving on each other. So I think as long as like you have the people...

**Dheerja Kaur** (00:37:58)

Who understand that this is meant to be illustrative, right? And know how to then say, okay, great. I get why, where you're coming from, but let me boil that back down and come up with my perspective. It's magical. We're not committing to the solution.

**Aakash Gupta** (00:38:10)

We're really using this to discuss.

**Dheerja Kaur** (00:38:12)

A hundred percent. Yeah. Yeah. But I do agree with that, like anything, you know, in the wrong context or with not the right dynamics of a working relationship. That could totally stagnate things, right? Because now suddenly you have PMs who have to be designers, which isn't necessarily the right skill. Yeah.

**Aakash Gupta** (00:38:32)

That's the thing. So we were talking about hiring. Yes. And you had mentioned that you guys have case studies and they're integrated with AI. Can you open that up a little bit more? What are your case studies? How are they integrated with AI?

**Dheerja Kaur** (00:38:42)

Yeah, for sure. So I'm like, should I give the case study prompt?

**Aakash Gupta** (00:38:46)

No. Because we interview a lot of them. No. But what is the nature of it? Is it a homework assignment? Is it a slide?

**Dheerja Kaur** (00:38:52)

Sorry, I was trying to be like, I probably shouldn't share our case studies. Sometimes case studies are just,

**Aakash Gupta** (00:38:57)

like if you're in big tech, it's just a 45 minute hypothetical that they make you work.

**Dheerja Kaur** (00:39:02)

Yeah, and we did this at Robin Hood too. We played around with like, should we do homework or take home or not? And transparently, I just, people are really busy, especially the best people. And I think if you can avoid making people do homework, the better. I just do. And I also think that the element of people thinking on their feet shows you a lot. I really think it does and like sure maybe you have to sort of like lower your bar for the complete amount of output you can get out of an hour of people on their feet versus like, I don't know, a few days or a week at home but I don' know we played around with it a lot at Robin Hood and I just found that, you know, it was just asking a lot for people to take something home and especially you're off to talk to people who Who's got the time for that?

**Dheerja Kaur** (00:39:45)

And then two, again, you don't really know how much of that they were able to do and how fast. So again, the thinking on your feet is really good, especially for a case. So we do a classic, honestly, very similar to historical big tech interviews. Classic product case tied to our industry and start with a basic prompt, you gotta take me through it from here. And I think the main AI integration is show me and play around with it and anything. We're batting around different ways to do this, but can you actually show me how you use AI to ideate and prototype off of that?

**Aakash Gupta** (00:40:15)

Okay, so people will pull up their laptop, you'll watch them actually use AI. Are they using prototyping? How are they prompting it? Is it a quality prompt?

**Dheerja Kaur** (00:40:27)

The reason I'm pausing is because... I feel like the industry is evolving so quickly that I don't know how good of a signal that is anymore. Because I think that most people at this point are using Claude and stuff to prototype. So to me, I don't know how much signal you get out of someone's AI fluency from doing that. However, I do think that a signal of a good PM is somebody who can, to our earlier conversation, illustrate their ideas. Because suddenly the onus is on you to do that. You're not just writing docs and sending them over. I'm open to tips and ideas. We're figuring it out.

**Aakash Gupta** (00:41:03)

Yeah, I always like to zone in on the hiring component because I think the type of PM that succeeds in today's world may not have been the same as five years ago, right? There's a certain amount of fundamentals that is really, really important. There was a certain type of PM, like I interned at Google, who I think

**Dheerja Kaur** (00:41:28)

They didn't even get access to talk to customers ever.

**Aakash Gupta** (00:41:31)

You know what I mean? The corporate came up with the future. So they also didn't even need the pure strategy. What they were really good at was working within an organization. Yeah. That I feel like has become a little bit less of an archetype that can succeed than it could in the past.

**Dheerja Kaur** (00:41:49)

I agree. I think that and that's kind of what I was saying earlier about the spectrum and the size of how many PMs there are out there has It just exploded over the last decade, maybe less. And transparently what that's meant is that, like I said, you have people who spike on different things and some of those things might not be as relevant anymore. So I do think that there was definitely like there's a long period of time where like the pure executor PM who knows how to like corral people. Right? Cross-fledged partners. That's an incredible skill, you know? It had value. It was so much value because, like, you gotta corral, you gotta, like, wrangle the people, you gotta herd the cats, you gotta, like, drive decisions forward, all of that. Now, I think that will still be relevant, but not at the level that, like, you know, it has been.

**Dheerja Kaur** (00:42:35)

And like I said, the judgment, the taste, like the sort of first principles, thinking the structure, thinking all that stuff. You don't have that, but you only expect an execution. Like, I just I think that's going to be that's tough for folks. Yeah.

**Aakash Gupta** (00:42:46)

So you mentioned AI PMs, Growth PMs, Core PMs. So you still have a role that is AI PM.

**Dheerja Kaur** (00:42:52)

Yeah.

**Aakash Gupta** (00:42:53)

Why is that a different role? Why isn't every PM just an AI PM now?

**Dheerja Kaur** (00:42:56)

It's pretty straightforward in that we are actually building AI products, you know, and so building an AI product, and I think anybody can become an AI PM for what it's worth. Like I don't think you need to have some like deep experience in AI because who actually does, right? You know, or like ML backgrounds and things like that, right? I think Like the best consumer PMs can become AI PMs, but the role does look different, right? Because like the way you build an AI product, like what we just talked about and described, is different from like a classic growth PM that's like, you know, conversion optimization and things like that, right? And so from a skill set perspective, whether you come into it with this or you learn it, you have to understand the technology at a deeper level and how to work with it. With those engineers.

**Dheerja Kaur** (00:43:38)

And it just looks very different than like historically product development looked like. So that's the difference really is like, are you actually building an AI product or are you a PM who uses AI? Which is what should be everybody.

**Aakash Gupta** (00:43:49)

So building an AI product PMs, those are PMs who spike in AI fundamentals and teaming with AI research and engineers. And they're really good at building AI evals and teaming with the AI eval team.

**Dheerja Kaur** (00:44:01)

At least partnering. Yeah. And I'm sure this is different company to company. You know, I'm sure if you work at OpenAI or Anthropic, like the level of depth there is much required is higher if you're like a foundational model company. For us, it's a little bit more of this balance of like, I need you to have great consumer fundamentals too. Right. Because you're basically you're also crafting the experience of interacting with it. Right. But you need to be able to work with the engineering team and like get into the nitty gritty because otherwise you can't execute. You're just like crafting a design and then you're just handing it to engineers and they have to figure it out. But like the hard part of that job and creating the product that I described we built is not the user experience. Right. It's like the evals, like the protocols, like how do you create a personalization rubric as we're experimenting with like more proactive outreaches and things like that, that the companion can do.

**Dheerja Kaur** (00:44:48)

How do you build a conversational guide for those, you know? And so like how you do that is just kind of retraining like retraining the execution muscle. Right. And so you have to learn it or you have it coming in again, which is more rare. And that does just like the type of work that you do day to day just looks different.

**Aakash Gupta** (00:45:05)

You mentioned personalization rubric a couple of times. I feel like it might mean more to you than me. Can you break down what is that? What's involved in that?

**Dheerja Kaur** (00:45:13)

Yeah. And I use that as like, because I like to give concrete examples. Otherwise we all talk in like these terms. So this is one example of many that our AIPM team created as we were creating this companion. And it's kind of what I was referring to earlier, which is we were playing, we were like dogfooding the very first version internally. And it was like, you were talking to a very impersonal doctor. So a lot of exact feedback in our product review is like, hey, How do we layer on the fact that like we know a lot about you, not just like the data, like your clinical data, but also like your goals and like where you are in your health journey and who you are as a human. Like we know all these things from these conversations. How do we layer on like tone and brand and the kind of like warmth and conversational style?

**Dheerja Kaur** (00:46:02)

And then how do we layer on like the synthesis of that information? And so like to this. Point of the conversation we're having. That is a classic example of like a skill that the AIPM needs to figure out, which is how do I take that and like codify it in a document that can then be turned into something that actually changes the user experience of interacting with an agent. Right. Which like I don't think that document ever was like. A thing, right? In like classic product development. Like pyrities and specs are much more like straightforward from that perspective. Like, you know, if you're like specking out a UI, you were like, this button does this and this button does this. But this is like trying to codify that type of feedback. It's like it's just a new muscle. That's what I meant by personalization rubric. It's just like one example of many.

**Dheerja Kaur** (00:46:48)

Another is what I was saying, which is like we call these things conversational guides, which is our companion proactively reaching out to you or you ask it a question like, hey, I'm feeling some side effects. There is the clinical protocol, but then there's like, how do I guide the conversation around that, you know? And you have to like figure out as a PM, how do you codify that for the engineering team to run with? Does that make sense?

**Aakash Gupta** (00:47:11)

Yeah. What does good look like there? How do you codify that?

**Dheerja Kaur** (00:47:13)

We're figuring it out, man. Okay. Like to really go under the hood. It was really funny. The conversational guide, we were just talking about this a few weeks ago. The very first version of these Got so prescriptive and deterministic that you, like, it's so easy to, like, lose sight of the fact that this is an LLM. Oh. You know? So it's like, you know, just as an example, it's like, okay, if customer asks about this, then start with, like, this thing. Then do this. And then, like, kind of you craft the response. Then you start. Then you get narrower and narrower. And you're like, you know, because you start getting anxious, right, as a PM of, like, or even, like, as a designer or whatever. You know, how do I make sure that it doesn't, you know, like, it's really, like, Doing the thing that I want it to do.

**Dheerja Kaur** (00:47:54)

And so these conversational guides, like I remember at some point the docs got super long. And then you'd read them and we'd all be like, we're kind of like losing the point here, right? Like actually like the whole power of an LLM is that like it's like flexing to the customer itself, right? And like it's like learning about them. So how do you find this balance between giving it, between like kind of writing that type of like a rubric or a guide so that it's hitting the right points, you know, and not too off kilter without being like overly disappointed. Deterministic and prescriptive. And, like, it's crazy, right? It's just, like, what words do you use? Like, what is the structure of that document? Like, we're just, like, revving on that, you know? And so it went from this, like, really, really long deterministic thing to, like, more of, like, guidelines.

**Dheerja Kaur** (00:48:34)

And we're just playing around with it. Like, and you had to try it out, right? Like, what's working, what's not from that. So.

**Aakash Gupta** (00:48:40)

So we talked about this title, AIPM. Some people hate this title. They're, like, really against it, you know?

**Dheerja Kaur** (00:48:46)

Why is that?

**Aakash Gupta** (00:48:46)

Because they say, like, it's putting too many roles into one label. Actually, the head of product at Sarvami, I just had a LinkedIn post on it this morning. He said, hey, we're putting way too many roles under the label AI PM. We really need to talk about, like, maybe you have your AI evals PM. Somebody I was just working for just got hired into purely evals role. Maybe we need to have our AI model PM because maybe you decide, oh, we should actually be custom training our models. We shouldn't be relying. Then maybe you have... Your AI feature PM, who I think would probably be owning the personalization rubric that we just covered, right? So what do you think about that? I know we talked a lot about titles today, but people seem to really zone in on hating this title.

**Dheerja Kaur** (00:49:31)

Oh man, that's interesting. Yeah, I was always somebody who was fundamentally allergic to the over-specialization of PM titles in general, because I like akin this to, or this is akin to like Back in the day when it was like, is Growth PM a thing? Is Platform PM a thing?

**Aakash Gupta** (00:49:47)

I grew up as a Growth PM.

**Dheerja Kaur** (00:49:48)

Right? There you go. And so I think my default mode is like, wait until it hits a breaking point where you're seeing such different profiles of people, and some are clearly successful and some are clearly not, for that to warrant this specialization. And of course, it also depends on to what end is this title important. Is it for hiring purposes? Is it for like, Calibrating, you know, what the expectations of a role are. If it's the latter, yeah, I think that you can just get kind of like lost in titles, to be honest. So if I like draw that analogy, it's like, okay, there was a time when it was like, everybody's a PM. And people just spike on different things. But like, why are we over-specializing everybody? Because like we said earlier, like the fundamentals are there no matter where you're applying it. But then, you know, you get to this point where you realize that like, yeah, the people who are successful in growth versus platform versus like zero to one consumer, the different spikes are so dramatically different.

**Dheerja Kaur** (00:50:39)

And I feel like they are. I totally agree that they are, that they are like, it is very useful from a hiring perspective, from like a career development perspective, you know. And I remember even at Robinhood, we would, Have people who bounce between them. And it was like a moment. It was like, okay, you're now going to try consumer for the first time. Let's like make sure you're learning these skills. So it's like very valuable from that perspective. I don't know if we're there yet with AI.

**Aakash Gupta** (00:51:03)

Yeah.

**Dheerja Kaur** (00:51:03)

Right? Like it feels like a little early. And fine, let it be the Wild West for now. You know, but like to me at least for now, maybe depends on where you work. Right? Like I think if you're at like a foundational model company, maybe that specialization need is there. Yeah. You know? I don't think at our company we're seeing that.

**Aakash Gupta** (00:51:17)

That's why Sarvam cares, because they're building a foundational model. I totally buy that. So they need the specialization, but if you're sitting on top of the models, it's a little bit less important. Exactly. You also said anyone can become an AIPM, and a lot of people want to.

**Dheerja Kaur** (00:51:32)

Yeah.

**Aakash Gupta** (00:51:33)

Not just for the career development and the market signaling, but it seems to be that AIPM roles pay a little better. So how does anyone become an AIPM?

**Dheerja Kaur** (00:51:43)

Yeah. Okay. A couple of things. One... I think you have to be at a company where this is like core of the bet and core of the consumer product if you want to do it within a company, which is oftentimes the easiest way to learn something and transition into something. And I think that the reality is that there are going to be a lot of companies and products where they are looking for their AI feature, but it's just not core to the strategy, no matter how hard you try. And so I think the Most straightforward path is like you work at a company, similar to what I'm describing, where like it is the thesis of like how that company wins because you're like in the thick of it then. And then whether you actually move into like a full AI PM role at the company or like no matter what you work on, you're getting exposure to how to build AI products.

**Dheerja Kaur** (00:52:34)

Like that is just like such a natural like graduation, right? Because you got to like get the reps in somehow. And then I think separately, you know, On the flip side, I don't think that there are that many IPMs out there because it's a whole new world, you know? Everyone calls themselves it somehow.

**Aakash Gupta** (00:52:49)

Yeah, everybody calls themselves IPMs.

**Dheerja Kaur** (00:52:51)

To our point earlier, like, what does that really mean? Is it that you use AI or are you, like, building an AI product? Like, you know, putting that product. So it's like, again, it's like kind of the wild west right now. And I think that at least for us, like, I think a lot of companies do this. Like, you just take bets on great PMs, right? I think it's still early enough that, like, if I don't think anybody, maybe not anybody, but, you know, a lot of companies aren't, like, The number one skillset I need is somebody who has done this before versus somebody who's a great PM with the right instincts around the space that I'm in and high horsepower. And they have people to learn from. In our example with our AI PM team, It's a bunch of folks who haven't necessarily worked in AI product, but they're also working with applied AI engineers who are best in class at it.

**Dheerja Kaur** (00:53:31)

And so I know they'll learn it from them. And so my advice is oftentimes the best way to learn is adjacency within the company you're in. And so if you're at a company where AI is at its core, go for it. It's awesome. We've given internal folks opportunities to do that within our company. And then alternatively, I think people will hire you if you're a great PM. It's still the Wild West out there.

**Aakash Gupta** (00:53:54)

Yeah. A lot of people listening to that, they're saying, well, I can't move internally to my company and I may be, I'm not ready to leave either for whatever reason. Is there like a path, like an upskilling path that you think could be useful, whether it's side projects or content or something like that in order to... Get yourself prepared for that next AI PM role.

**Dheerja Kaur** (00:54:20)

Yeah. But what's going through my mind right now is that I think there's so much you can do to learn how to use AI effectively, right? And reading your newsletter and podcast and playing around with stuff on your own and all of that. I do think to go... A next layer deeper to be like, I can call myself an AI PM, which means that I actually know how to build AI products. That's like a meaningful investment, right? That means that like maybe on the side, like you are actually trying to build a product yourself. That's worthwhile, you think? Yeah. I mean, right now, like I think building is so fun that, you know, if you have the time for that, like go for it, you know? I actually know a lot of people who are like taking a mini career break or taking a pause so they can just like get in there and learn the technology.

**Dheerja Kaur** (00:55:04)

So I guess my high level encouragement is like, To me, it's less about consuming content and more just, man, if you can carve out time in your weekday, which for most PMs doesn't exist, to just build hands-on and then try to go deeper and deeper into it, not just build like, The fun, like, you know, I built a little home management assistant or something, you know, but you're going, like, layers deeper.

**Aakash Gupta** (00:55:28)

Actually have an AI model that you've done something, whether it's fine-tuned or it's using rag or something like that.

**Dheerja Kaur** (00:55:36)

Exactly, yeah. Which is, again, hard to do on your own in, like, a side project, but a lot of people are doing it.

**Aakash Gupta** (00:55:41)

Yeah, I mean, it's actually just a few prompts away or a couple NN workflows. It's been easier than it ever was.

**Dheerja Kaur** (00:55:47)

Exactly. And, you know, I'll give this story. You know, we have a PM who was... On our pharmacy and fulfillment systems was we build our own software for our pharmacies. In addition to that was just like, you know, one of our early adopters of AI and, you know, helped build like the PMOS and things like that. And then we just gave him an opportunity to join the AI team because he was like, I want to like actually, what you're saying, right? I want to like, Nice. That's a really concrete example.

**Aakash Gupta** (00:56:32)

So What you can do is you can do some side project stuff. You can try to enable the overall PM team with some of the stuff you're learning. That created the confidence in you. Then say, okay, yeah, you can move into this new team. And so it's almost about, sometimes people think side projects are like against your current job, but in the way this person did it, it seems like he framed it in the right way to you.

**Dheerja Kaur** (00:56:58)

Yeah. And I think that right now in this day and age, Learning on your own and like having the like intellectual curiosity to be like, I just want to like learn everything I can about this new thing because it's so cool. I think that, you know, at least for me, like I love leaning into that, you know, and like showcasing that. Whether that means you're moving into an AIPM job or we're just like totally elevating that, you know, I think that is. It's just so necessary for the culture that you want at companies these days. I think it's very different than maybe in the past when side projects were truly side projects. These aren't really side projects. One of the best things I think PMs can do on our team is have the intellectual curiosity to embrace what their jobs could look like in the future, what they could build.

**Dheerja Kaur** (00:57:45)

I know that that will pay dividends for their job day to day. We have to foster and embrace that for sure.

**Aakash Gupta** (00:57:53)

So we've had two major threads in this conversation. In the first half, we talked about essentially how to build successful AI products in regulated industries like healthcare. In the second half, we talked about how you can become a successful AI PM, whether it's really a role. I want to kind of end on this note of what are the mistakes that AI PMs in healthcare or regulated industry make so that If somebody's listening to this, they can avoid making those mistakes.

**Dheerja Kaur** (00:58:25)

Yeah, yeah. It's probably going to be pretty obvious. I think what makes a great PM in these regulated industries, even pre-AI, is Really understanding and like fundamentally intellectually embracing the fact that you are in a regulated place and whether, you know, in health care, it's like your doctors and finance is often like your compliance friends, your legal team. They are builders with you. Like there's just this mindset you have to have. And I think when you what I observe for folks not coming from those industries is like that is a big learning curve. Right. Because oftentimes those are like ancillary teams. Right. Those are just sign off teams. Exactly. They're just sign offs in a, you know, PRD. Right. It's so different in these spaces. Like you have to build a solution together. You just do. And so when you're because oftentimes like half the battle of building these products is understanding the constraints.

**Aakash Gupta** (00:59:14)

Yeah.

**Dheerja Kaur** (00:59:15)

And then figuring out the creative solutions to do so. And what's awesome is that in the best companies in these industries, they've hired folks in these roles who are like creative people. Solutions thinkers. Right. Like our I mean, I'm obviously biased, but like our hims and hers legal team is like world class. Right. Like they're so good at what they do. They know their stuff and they like understand what we are trying to do in the industry and like know how to partner with like builders to do so. And that's incredible. But you have to like totally rethink your relationship with those functions compared to other industries. Right. And so going back to like the point of your question. Yeah. So one is like, you know, embracing that and not like And checking your biases on how to work with those functions. And then just recognizing the magnitude of what you're doing.

**Dheerja Kaur** (00:59:59)

So if I go back to the example of what we've shipped... We've launched an agent that is the front door of the consumer experience that is directly autonomously interacting with customers. That's awesome. And that also comes with real risk. And so it's not just a one-time solutions thing. It's an ongoing engagement. We have our legal and clinical partners in the room every day in a stand-up, looking at what's going on in production. Monitoring and all of that. And there's just like a MO of how you operate. And if you don't, you might just have blind spots and you make mistakes. And like, that's also my job to make sure that doesn't happen, you know? But I think it's also like inherent to the PM role.

**Aakash Gupta** (01:00:37)

All right, guys, we just walked you through a live case study of a company that had a very successful product. This is a public company. They went through the agentic transformation. They put it on the front door of the product in a regulated industry. This is going to be what all companies end up doing in the future. You just got a taste of it, what the role looks like. Deirdre said this off camera, but their entire team is using the Team OS that we published in this newsletter on this podcast. Go pick one of those up. Like she said, go check it out in your side time. You don't necessarily need to wait for your company to give you the scaffolding. You're one of those 1% of people who are going way above and beyond and listening to the end of this podcast. So like she said, now shift from the content to doing.

**Aakash Gupta** (01:01:33)

Go send a couple prompts over to Cloud Code. Here's my instruction to you. Cloud Code, let's build an AI product together. I want it to have rag and fine tuning. I'm passionate about X. Where should we start? It can literally help you from that simple prompt. So go learn the tools, go get the job, go apply to hims and hers, go apply to a regulated industry. As you see, they're actually embracing AI totally in a way that surprised me. And good luck with your career. Episode. Thanks for watching to the end. It really helps if you can leave a comment down below on Make sure that you are subscribed on the channel, you are listening and rate and review us if you want access to a year free of my favorite AI tools including.
