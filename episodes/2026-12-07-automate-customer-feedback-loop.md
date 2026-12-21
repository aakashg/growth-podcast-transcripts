---
title: "I Agentified My Entire Customer Feedback Loop, with Atlassian Principal AI PM Avinoam Zelenko"
subtitle: "Avinoam Zelenko gets 3 to 4 customer calls a day without recruiting anyone. Here’s how."
date: "2026-12-07"
host: "Aakash Gupta"
guests: ["Avinoam Zelenko"]
speaker_names: "substack"
substack_url: "https://www.news.aakashg.com/p/automate-customer-feedback-loop"
youtube_url: "https://www.youtube.com/watch?v=k7bTg1mmwUA"
duration: "00:48:48"
word_count: 9554
source: "Substack episode transcript (aired audio)"
---

# I Agentified My Entire Customer Feedback Loop, with Atlassian Principal AI PM Avinoam Zelenko

*Avinoam Zelenko gets 3 to 4 customer calls a day without recruiting anyone. Here’s how.*

**Aakash Gupta** (00:00:00)

Customer meetings are coming to me. I don't have to do anything. I just show up. You're one of the giants of SaaS. How has product management changed inside of Atlassian?

**Avinoam Zelenko** (00:00:10)

Because these different tools allow us to visualize concepts a lot quicker, better fidelity all the time, I think it's brought us a lot closer on one hand to design. And the roles are...

**Aakash Gupta** (00:00:24)

What are the tips and tricks, tools you're using to make sure that these are up-to-date, well-used, and good context for your agent?

**Avinoam Zelenko** (00:00:33)

Any agent writing into the space, whether it's an agent from within Atlassian or whether it's what a lot of people have is like Claude writing into Atlassian, as soon as that gets created, it has to fit those instructions and get front-loaded. Another one that's a big favorite for me is Ruben Hasid. If you want to go deep on anything Claude, highly recommend. What do people need to know in order to build an agentified customer feedback loop? Well, instead of telling you, how about I show you?

<!-- sponsor -->
**Aakash Gupta** (00:01:02)

I have a favor to ask. Please make sure you're subscribed on YouTube and Spotify. And if you want a year free of my favorite AI tools, including Bolt.New, Airtable, Speechify, Descript, Magic Patterns, Linear, Arise, and Mobbin, be sure to check out my bundle at bundle.akashgupta.com. Now into today's show. We've had Mardi Kagan on who has emphasized how important discovery is. Teresa Torres, Tanguy Cousin, and others have walked us through how to do that discovery through continuous discovery habits. The next frontier. Is building an agentified customer feedback loop. This is how PMs can go from just a few customer interactions every week or month to a calendar filled with calls that are filling your brain, that are post-training your neural networks With the information around how do different user groups experience my product, get value out of the product, and face difficulties. So if you really want to have

**Avinoam Zelenko** (00:02:08)

product sense, product taste, exercise good product judgment,

**Aakash Gupta** (00:02:11)

you need to understand your customers almost better than anyone else in the company. And the way to do so is to leverage AI to get leverage... So today we are going to show you an end-to-end agentified customer feedback loop. I've been searching around for PMs. Who is doing this the best? And Avino Mzelenko, he's a legend. If you've been in product a while, you've already seen him online. He has some of the best. Avi, thank you for being on the podcast. He has the scar tissue. And so today he's going to walk you through an in -depth, not just demo, but actual workflow. How it works for him, being on the podcast. Thank you for having me. What do people need to know in order to build an agentified customer feedback loop? Well instead of telling you how about I show you.

**Avinoam Zelenko** (00:03:11)

All right. The ground rules that I set for myself building this flow was that I have to use existing tools that I have access to, especially within Atlassian, we do a lot of dogfooding. So how can we make use of everything that we have? And that customers are looking to connect between. So that was the main question because there's a lot of things within the platform and generally with platforms, like there's the potential of bringing everything together, but you also need to know how to do it. And the other ground rule was nothing fancy, like This should be, if it feels simple, then that's good because that means that anybody can use it. And that's one of the core elements of just keeping it simple. So you can take a flow and then scale it way beyond just a single discipline.

**Aakash Gupta** (00:03:54)

Simple is better. Let's get to high quality insights versus just making it look beautiful.

**Avinoam Zelenko** (00:03:59)

Yeah. Or making it look like I know how to do cool stuff. Like it's not about me. It's about the flow. Really simple. The flow starts from, I think, a challenge that a lot of product managers have is there's just a ton of feedback coming in from within the product, right? Like a lot of us have what we call like a feedback collector. So at Atlassian, we have a huge Jira project where when folks go to leaving feedback, and this exists contextually all over Atlassian's tools, you can decide like what you're giving feedback on. Each one of those corresponds with a JIRA project. And I'll show you an example in just a second. And you can rate your experience. You can tell more. You can opt in and basically say like, hey, I would love for you to contact me or help me improve Atlassian apps, et cetera.

**Avinoam Zelenko** (00:04:45)

So this happens a ton. And Atlassian, I'm sure other customers do a very similar flow. So this is where everything starts. And then what usually happens is a customer leaves feedback. And if they do, they're like, there's no expectation of a response. It's usually something like, we got your feedback, that's it. And it kind of goes into an abyss. I think that's generally the expectation in the industry. And unfortunately, the bar is very, very low when it comes to customer expectations of somebody actually getting back to them. So what we do is when somebody leaves this feedback, so essentially we have these feedback collectors, right? It's basically like a JIRA project that we have internally. And this one actually collects both quantitative and qualitative. You actually saw one coming in live. So this is for a specific flow that we have around creating with Rovo, which is basically our AI assistant.

**Avinoam Zelenko** (00:05:33)

And as people are using this in Confluence, you can kind of see the different feedback coming in. I won't open up anything beyond because I don't want to share any sense of the data, but there's very rich data coming in here and the volume is enormous. And this is one project amongst hundreds. The question is, with a PM that needs to prioritize, strategize, build visions, fix bugs, jump on other calls, connect all the stakeholders, when do you have time to go through this, which is... Probably the most important data that you have, but it's very nitpicky and it's very easy to dismiss and just kind of say, you know, we made a customer feel good because we're collecting data, but it's very hard to close the loop on it. So what I've built, so I'll kind of show you the flow. So within automation that exists within each one of Atlassian's product or Atlassian at large, I'll go into automation and it's as simple as two Automation rules that basically have agents sprinkled into them.

**Avinoam Zelenko** (00:06:26)

They kind of help me close the entire flow. So the first rule that I have, super simple, but this one probably gets the most customer love, is whenever a work item is created, that basically means in a selected space. So I can select as many feedback collectors as I want. As soon as that comes in and I can add more conditions around like where that's coming in from, make sure it's not people from the company. What I'm going to do, and this is, again, really straightforward, I'm basically sending them a follow-up email from me and I've played around with this title. And it's going to dynamically pick up the reporter's email address. And you'll see that they're getting an email directly from me as soon as they place it into feedback. And the idea is to keep it human where it feels friendly and welcoming and approachable and really put the emphasis on like, you've taken time out of a workflow, like you have a job to do.

**Avinoam Zelenko** (00:07:20)

To leave feedback, that's not trivial. People have deadlines, bosses asking for things. If they'd stop giving you feedback, that means they care whether the feedback is very harsh or very positive. The idea is you've spent time. I want to give you time back. So that's part of the message here. And the other piece, which relates to just Atlassian, this is another kind of core rule in the exercise. Atlassian has five core values. One of them is called open company, no bullshit. And we try to live that internally and externally. So the idea is you want to talk, not a feedback form, don't reply to an email. Here's a direct link to my calendar. It's completely open. Now, I used to do this with Calendly at the time. Now I'm using Google. And you can basically see, you know, everybody has to set up super duper simple based on my calendar.

**Avinoam Zelenko** (00:08:08)

It goes in here and folks basically get a personalized email from me. And the overwhelming response based on that low bar I was talking about before, People are genuinely delighted that there's a human being, let alone a product manager from a product that they work on, like Atlassian, that actually wants to talk. Now, the reason I automated this is because I used to try and reach out to customers. It takes a lot of time. And you try to tailor things. And that's very ROI negative. So the idea is if I can take these things that are just repeatable, as simple as just Letting somebody know that I acknowledge their time and I want to talk to them. That takes a ton of time off my plate. The next piece is scheduling. When are you available? What day? What time? I can't do this time. I can't do that time.

**Avinoam Zelenko** (00:08:50)

Just give them something that's easy to do. All right. So it's all about the simplicity. So what this gives me essentially is the first step. It's just an ongoing stream. I just start getting emails. I get about three or four a day. I love customers just scheduling time with me, and it just pops up on my calendar. And based on whoever the customer is, I can even bring in the right folks from different departments who might need to be available, which is another delighting factor. How often do you get to talk to a product manager, a designer, an engineer from Confluence or from Jira when you just left feedback? The idea is to exceed expectations.

**Aakash Gupta** (00:09:25)

AI is making it faster than ever build and ship products, but deciding what to build, that's becoming the real bottleneck. And part of the problem is that everything that teams need to make that decision is disconnected. Customer feedback lives in one place, prioritization happens somewhere else, The roadmap gets rebuilt for leadership and the work engineering is shipping lives in JIRA. So when priorities shift, the roadmap is already out of date. And when someone asks why an idea made the cut, the evidence behind that decision is buried somewhere else. JIRA product discovery those pieces together, helping teams make better informed decisions, build living roadmaps and connect their plans directly to delivery in JIRA. Let me show you what that looks like. This is my discovery project. Every idea has the insights behind it attached. Things like customer quotes, support tickets and usage data, along with the fields my team uses to prioritize.

**Aakash Gupta** (00:10:18)

Here's the roadmap. Same ideas laid out on a quarterly timeline. I didn't rebuild anything for this. It's a view on That's the data I'm already keeping current. To share it with leadership, I publish it. They get a link And because the link is live, when priorities shift or something moves next month, the roadmap they already have updates too, so no more roadmap underscore v7 underscore final. So that's the living roadmap.

**Avinoam Zelenko** (00:10:46)

The second piece is connecting discovery to delivery.

**Aakash Gupta** (00:10:49)

Say this idea is committed for next quarter. I open it, go to the discovery tab, and create the delivery ticket right from there. It lands in an epic in the engineering team's JIRA project, already linked back to the idea I came from. As engineering moves that work through their sprints, this progress bar fills in. Add the delivery progress field to the roadmap view, and the link leadership already has shows where each item actually stands. So nobody has to ping me or set up a status meeting to find out. That closes the loop. The reasoning stays with the idea, the roadmap is a live view of it, and the work engineering ships stays tied to why it was built in the first place. If your team already runs delivery in Jira, try Jira Product Discovery, link in the show notes.

**Avinoam Zelenko** (00:11:31)

So I think some people might be wondering, oh man, I'm going to destroy my calendar.

**Aakash Gupta** (00:11:35)

It occurs to me that you could probably pretty easily just select like what percentage of feedback even gets this and ramp this up slowly if you're worried about volume. And this could be a really organic way to recruit candidates. I remember when I was a PM, I was spending so much time, like you said, on ROI negative, getting these conversations started. This basically automates it for you.

**Avinoam Zelenko** (00:11:57)

Yeah. And you're right, like whether it's here on the criteria, you can add more conditions and narrow it down to whatever you want. And you can also, the easiest thing in my mind, again, keeping it simple, just make sure that your calendar is representative of what you're willing to take on. That way it just sets it up front with customers.

**Aakash Gupta** (00:12:16)

So only put in two, three hours a week if that's all you can really give. And then people would just have to schedule away in the future versus over killing your calendar.

**Avinoam Zelenko** (00:12:25)

Exactly. And if you're, you know, really working on something where you need to talk to customers now, you know, release the throttle. If you're a little bit busy and you got the feedback you need, you can close it up a little bit. So you have complete control over it.

**Aakash Gupta** (00:12:38)

What else should people know about that email itself, that email automation? What shouldn't they do in that email?

**Avinoam Zelenko** (00:12:43)

What they should do in the email is, again, they should avoid making it feel automated. They should try and add as much human language as possible, play around with the subject. I try to make sure to make it relevant to the product using my name, where I work. Make sure that it feels casual if you can. Today we've got so many different AI tools. Just put it somewhere, make it feel a little bit more casual. You can add emojis. I try to keep it a little bit more professional so it's not too casual because people don't know you yet. But I would say, again, like the core element here is just we're people working with people. Even if we're using an agentic workflow, I think we all respond a lot better when things feel as human as possible.

**Aakash Gupta** (00:13:29)

Okay. So that's recruiting customers. What's the next step?

**Avinoam Zelenko** (00:13:31)

So recruiting customers, and this takes all the outreach and the scheduling off my plate. So everything's coming to me at this point. The next point is once the call starts, you jump on the call, and then what do you usually have to do? You have to take notes, or you have some kind of recorder, and then you have to figure out what to do with it and how to send it and everything. So personally, I suck at taking notes and listening at the same time. During college, I was the kind of person that just listens and then takes somebody else's notes. So again, using our own tools, I went into Loom and just made sure that the meetings settings were connected to my Google Calendar. I auto record all my meetings and basically my after meeting settings, I get the meeting recap sent just to me.

**Avinoam Zelenko** (00:14:14)

And you can set all these different things. And I'll show you also what it does, but it also generates the meeting notes for me in Confluence, which helps us also collaborate as a team afterwards. And that helps us decide in prioritization, but we'll get there. So again, the outreach is automated. Customer meetings are coming to me. I don't have to do anything. I just show up. And now when I show up, I don't have to spend time translating. I can do what I do best. It's just be there and listen to the customer. So complete presence as opposed to 16 different protocols that I need to do while trying to listen to you. And I'm not really with you. So I want to give a customer a gift of presence, which I think is the most important thing we can give people back.

**Aakash Gupta** (00:14:52)

So we're not going to spend all 60 minutes of this podcast on this topic, which I'm sure you could. But if you had to give the very high level, the first layer of the onion on how over your 17 years you've evolved your approach and what you do now in those customer conversations, what are you aiming to do in those conversations and maybe aiming not to do?

**Avinoam Zelenko** (00:15:12)

Maybe stating some of the obvious things. One is... Definitely try to avoid any kind of leading questions. Even though I have many opinions around things in the product, I will try to put my biases aside on because, you know, as product managers, we have a lot of opinions and judgments that we're basically paid to have. And I think, again, like an emphasis, which I found to be the most helpful with customers is it's a little hard to measure, but I actually try to genuinely create a relationship. To me, the call was not a success. The call ends and that's it. What makes these calls really great and the way I think about a relationship is because we're using this open company no bullshit approach, people have my email. They have ongoing access to my calendar. I encourage them if they have like a Slack connect with our company to add me to the Slack channel.

**Avinoam Zelenko** (00:15:58)

Some of them have Confluence sites where they can bring in people externally. I'll encourage them to add me and then they can collaborate with me. So to me, the relationship is the conversation is just the first part of the relationship.

**Aakash Gupta** (00:16:10)

Love it. So where do we go from here once we have our meeting notes sent emailed to us and put into Confluence?

**Avinoam Zelenko** (00:16:16)

So essentially we've got the meeting notes. And then essentially the next thing that happens is after a meeting, you're like super excited by what the customer said. You want to make sure that it's relevant. So this is where we go back to our role. And what we'll actually do is, again, like I said, it's two roles. The next one, which you can see here, a little indication uses AI. So this is where it's kind of the mixture between deterministic logic and then throwing in an agent to do some of the fuzzy work. Now, you can build this role in multiple ways. I can walk you through the way that I built it. So because the Loom Notetaker, what it does is it creates accounts Confluence page for the meeting as soon as it starts and it starts to fill out the information. So this is the thing I was talking about.

**Avinoam Zelenko** (00:16:56)

It gets saved in a folder for AI-powered meeting notes. I can always go back to it. It's created actually as something that's private to me by default, just to make sure if I want to open it up. And I removed any customer name from here, by the way. But essentially what you'll see is it's created as a Confluence document with a meeting recap, different action items, You can see different summaries and like the different points within the conversation to go back to around different things that we discuss with the customer. And at the very end, you can actually go to the actual customer recording and watch it, which is what a lot of people do. And then we'll collaborate on the recording itself as well. So the cool thing is we then actually have a living piece of knowledge, which gets added back into the context that we use, that lives as opposed to just notes that I would send in Slack.

**Avinoam Zelenko** (00:17:42)

So it becomes something that basically lives on forever within the rest of the company knowledge.

**Aakash Gupta** (00:17:47)

Quick question here on that. Is there any trial and error customization warnings around writing these to your team's confluence? Like, do you like to have a human in the loop review just to clean it up or sort it or remove ones? Or have you changed the prompt for how that's written?

**Avinoam Zelenko** (00:18:08)

That's a great question, and I'll show you now within the actual agent action. That's the place that I've been doing those games, and that's also why it was a product decision why these get created as private by default before you're ready to open it up, and also show you how that manifests within the actual Slack message, the way of working that we have of sharing this information openly.

**Aakash Gupta** (00:18:26)

Awesome.

**Avinoam Zelenko** (00:18:26)

So here, I won't go through everything, but essentially this is logic to basically understand that this document that just got created that I showed you is actually being stored and is in fact something that's coming from Loom. One thing else that I do, very like technical detail, I'll put a delay on it just to make sure it doesn't send it too early so the conversation can complete. Now this is the interesting piece. So this is within a deterministic flow. We're actually throwing the agent to make an agentic flow. So you can use any agent you want. You can use rovo, You can use a custom agent. So I'm using a transcript insights reporter. And essentially, this is where the trial and error comes into play. It's actually the prompt that I'll give it. And the prompt can be as rich as data sources I'll give it, formats.

**Avinoam Zelenko** (00:19:10)

And I've played around with this a lot. And I keep on changing it all the time based on feedback that I get. But it's basically going to use the meeting data, generate a recap. I give it a structure around what the meeting title should look like, the recording link, et cetera. Any action items, I give it an example output and basically I'll see examples of what other people do and I'll just use them. And sometimes just before it gets generated, like another thing you can do is you can have this send to yourself on Slack or as a page and then you can customize it. Cause you know, certain teammates will be interested. So I do like having a little bit of human in the loop because it kind of gives you bad seconds to digest it with yourself. And the cool thing about this action is it's got this little thing.

**Avinoam Zelenko** (00:19:51)

So we have a thing in automation. They're basically called smart values, which are basically like dynamic variables. So all I have to do is take the agent response, which is the output of what this agent is going to do. And I can just, I create it as a variable and then I just plug in the agent response. And then I basically tell it when you're done, send Slack message to a certain channel, and then all I have to do is just put this variable in, and then that'll send everything. So within this flow, every time a meeting starts, it's getting recorded, a document is created that I can collaborate on and reference to, but I'm also getting a very tailored summary created that I can then share out with the team. And what I can show you really quickly on Slack is, again, because we have this very open culture, So within working on Agenda Confluence, we have a channel where we openly will share these customer calls.

**Avinoam Zelenko** (00:20:47)

And you can see like this is like 218 people and growing, not just from Confluence, but like at all levels and a ton of departments. It's an open channel. So this is an example. And again, like I've taken off like all the customer data from this, but this is a format that actually gets sent out And what I like to do or what I can actually add also within the agent within the automation, because we have this thing at Atlassian called tumor graph, I can also pull the right people based on the context. I can pull in people from JIRA who might be owners of relevance based on the connection between the product and the people that are working on it to then mention them and just kind of say, you know, John, you need to know about this because you own JIRA. Bob, you need to know about this because you work on Robo.

**Avinoam Zelenko** (00:21:27)

So essentially you can see at this point, the idea is like we have the recording built in and this gets sent as soon as the customer call is over, which is really cool. So there's no lag and it doesn't depend on me. And essentially we'll have context. We can give a quick summary. Keep it very kind of playful. Make sure to use actual data from the conversation, like different quotes. And this has become an engine where you'll basically see people start to jump in, generate threads, cross-functional, start to collaborate, identify bugs, verify things that are coming real time based on like things that they're looking to roadmap and work on. But then at the same time, because these customer calls are coming in and everything is structured, There's another rule, which I'm not showing you today, which allows me to just super easily aggregate this entire thing using an agent and then generate reports periodically to show different themes that are coming up as we're going through this.

**Avinoam Zelenko** (00:22:16)

So then we basically, without doing anything, get to enjoy an ongoing Oncoming customer calls that just show up, show up and talk to the customer. All you have to do is just show up to the call and then just jump in on the conversation. So I think this is exactly what the industry has been talking about. When you think about like take the deterministic automation with kind of like the fuzzy reasoning, put them together where it makes sense. And everything we've described here is work I could do on my own. But if I had to, this would take me way too much time. And that's why most of us as PMs, Don't even start. And then we miss out on these relationships and opportunities. And those relationships actually translate into customer love from a branding perspective. So this is, I think, one of the examples of how you just take very low value tasks, completely just put them on a loop and you can use an agent where you need to.

**Avinoam Zelenko** (00:23:08)

And then as a person, bring in your unique value. Which is you can create a relationship with another person, you can empathize with their needs, and then you can discuss and collaborate as a team on how to actually solve it versus doing all the busy work.

**Aakash Gupta** (00:23:22)

So that's the per call automation. You mentioned that there's some sort of periodic automation you also do to summarize these insights. Can you show us the behind the scenes of that?

**Avinoam Zelenko** (00:23:34)

Yeah, for sure. So again, it's the same format, right? It's like, what is the flow that you know that's repeatable? So that's the deterministic piece where you kind of wrap everything around the workflow and then take the agent for like the fuzzy, difficult reasoning work and basically throw it in where you need it. That way you can get the best of both worlds. And essentially, that's how you land on an agentic workflow. So I think scheduled workflows is now becoming one of the most common things across any kind of agent. So you'll see here, the trigger is really just to schedule this every two days, 9 a.m., And this agent, and again, you could use general rovo. What we do here is I'm using a specific agent, but it's a feedback summarizer agent. And super simply, right, I can basically tell it, like, analyze all the feedback from here and provide a clear, actionable summary.

**Avinoam Zelenko** (00:24:21)

And what it's doing is it's basically going into a project. This is an old project that doesn't exist anymore, but it's like I was showing you before. It's a contextual entry point for feedback. People leave feedback in a product. There's a ton. You don't know what to do. But what it will do, and what we did at the time, is we basically sent out this every two day email to a huge Slack channel. We had this thing basically called Modernize. It was a big program. We had like six to eight different teams working on something. How do you keep everybody connected to customer sentiment at scale? Right, so this is again, like you could ask a data scientist to do this with you, create the page, everything, but at a glance, real time, It would take everything, same thing, play around with the formatting, you use that same logic that I was showing before, and then you actually get themes.

**Avinoam Zelenko** (00:25:12)

Like what's the positive feedback? How much of a percentage it is of feedback? And the cool thing is, because it's got access to the data, all these hyperlinks are actually Jira links from the project. So that helps the team just click on them and then collaborate on them, leave a comment, decide what to do. That also lends itself very naturally into Jira, where we manage a lot of roadmaps and then just make decisions on what needs to get carried forward into the roadmap versus doesn't. So this, again, like fosters a ton of collaboration and visibility and shared customer sentiment understanding. And what's cool over time, you can kind of see how this changes. And a really high level example is like we had this automated page. Again, it gets created as custom knowledge within the company that's then searchable. You can use it with all any AI agents you're working with.

**Avinoam Zelenko** (00:26:01)

It'll give you like all these different themes of things that we've done in product feedback. Right. And then kind of showing changes over time. And we've got, how do you match that with support feedback? And then essentially every time it would create another one for the following week. But the cool thing is like I was showing before, you have this simple thing. Again, there's no like knowing how to code or how to write a special prompt. It's as straightforward as can be. You use this agent response. You can plug it in here to send an email, for example, and let everybody know like, hey, this is the feedback. So I would send it to myself. But the cool thing is I can just go into here, and if this is something I want the team to work on, I can then go and I can create a sprint, I can create a Jira work item, I can create a confluence page, I can send it in Slack, I can use a webhook, and that's basically this flow.

**Aakash Gupta** (00:26:54)

So why build it in this Workflow Builder instead of, say, Cloud Code? What are the advantages of that that you get?

**Avinoam Zelenko** (00:27:00)

So what I would say is one is just the customizability and the connectedness within specifically the way we work is the So we're big users, obviously, like a lot of customers of Jira, Confluence, and then other third-party tools. So kind of being able to just see this planet out very visually and easily manage and then share it with people to use just kind of goes back to that principle where the barrier for entry, it's like a point-then-click UI. It's part of the tools you already use today. It's got all the existing context natively. So it just felt like the most natural place to build it for people to then reuse it if they want to really easily.

**Aakash Gupta** (00:27:41)

Yeah, I think that's the piece that's pretty interesting. You could potentially even put other teammates in as inputs. They could use your workflows and automations if you have a product team where your designer and engineers are regularly meeting with customers. And then you can really create those mechanisms for team productivity instead of just individual productivity. Exactly.

**Avinoam Zelenko** (00:28:04)

And that's such a great point. Like something that I've done with some of these meetings is by default, I will include some key people on these meeting calls. So they just they can opt out if they want to, but they just have a stream of calls coming in. Once you share this as knowledge with people and you just see how easy it is to set up, you just copy a rule, set it up, make it your own. That's where we got people from design doing this to recruit customers for research. You've got obviously the customer research people. Then it just started expanding into like internal processes, like even project management. And then HR started to reach out for good reasons. And wanting to set up a candidate tracking pipeline and moving things across. And what's become really cool, and I think that's one of the patterns I feel like we look for as PMs, even when building experiences, is you try to look for something that'll scale infinitely, not just for the experience that you're building.

**Avinoam Zelenko** (00:28:58)

Unintentionally, I think what this workflow has done is it's a PM trying to solve for a very individual problem. But if you strip away like the title PM and all these things and then just plug in like Persona X from Discipline Y, you can You can use this for any process where you have the human involved that you need to reach out to, get their feedback and improve something and collaborate with a team on it, which is pretty much what everybody does.

**Aakash Gupta** (00:29:24)

So one thing I personally have experienced with all these meeting node takers And different things and summary insights is that you need to feed them the right context to get the right results. How do you feed it and make sure it has access to the right context when it's providing these summaries?

**Avinoam Zelenko** (00:29:41)

I think first and foremost, again, like there's two pieces. One is there needs to be a good foundation. And that's something that answers the question of why am I using these tools? I'll answer that in a second. The other one is, you're right, you have to be as specific as possible. So here, you should be able to point to a specific feedback project. Or like I was showing in the previous one, it needs to understand that this is the call happening with a customer versus any customer call that might be happening, and then it'll pick up the wrong stuff or jumble things together. But one of the things that makes using this within Atlassian, at least for me and our team, really useful, Is that the underlying infrastructure is something we call team or graph, which is basically a really big context graph. So all that information is kind of built in by default.

**Avinoam Zelenko** (00:30:31)

Like I was saying before, like all the connections between the work people are doing, where they're doing it, who's doing the work on something. Is it Jira? Is it Confluence? Is it a combination of all of them? So all that actually is included by default. And that's something that you can pick up on as soon as you're using like one of these workflows.

**Aakash Gupta** (00:30:48)

Okay, so maybe you can paint it to me in sort of graybeard terms. This is what we used to do. This is what we do now.

**Avinoam Zelenko** (00:30:57)

Yeah, totally. So what we used to do at its normal, which is the worst, is collect a ton of customer feedback and do nothing with it, right? Which I think is probably what most people would say happens in a lot of companies. I think if we were doing a good job, that means we'd be working really hard. And looking through customer data, trying to follow up with customers, trying to, you know, maybe summarize and find like different themes, but not actually give customers this concept of that there's somebody who cares about what they're building. And I think that's a really important factor, by the way, in this whole thing. Like, how do you use these tools that kind of like save time to bring out the superhuman elements within things? So again, it's going through everything, reaching out to a customer, Trying to synthesize everything. Once a customer reaches out, the back and forth of trying to figure out when to speak or doing everything manually.

**Avinoam Zelenko** (00:31:55)

Hopping on the call, trying to take all the notes, trying to summarize even if it's through a note taker, making sure that it's useful, sharing it in the right place, getting the right people involved, having the right conversations. Any one of those things is just a ton of time and the more collaborative The more lines you have between points and it just gets lost. And I think that's why it goes back to the first point, like before using this flow, you just think about all these things you have to do. So one is usually just don't do it. And I'm willing to bet, you know, from the PMs I speak to, most of them are like, the one thing I want to do is speak to more customers, but I just don't have the time. Right. I think most people don't do this, which ends up being a huge missed opportunity.

**Aakash Gupta** (00:32:37)

It kind of feels like it's this concept we talked about in our pre-call that the boring stuff wins and what matters. Can you unpack that for me?

**Avinoam Zelenko** (00:32:45)

I think it's a couple things, especially like in this agentic world. One is at the very tactical level, if you look at all the work that I would have to do that's required to get a customer on a call, synthesize, like you can call that all boring work, right? It's very manual repeatable, but there's magic in it. Getting in front of a customer and talking to them at scale and me being able to effortlessly talk to quite literally as many customers as I want to, that's just been huge level up, not just for me personally, but in the ability to share that with the organization. Just think about the fan out that that does. And then people see that, they emulate it, and now you have a beautiful ripple effect. And that's just across one discipline, right? And that goes across multiple disciplines. So I think that's one.

**Avinoam Zelenko** (00:33:30)

The other piece is, especially in today's world, when it comes to agentic workflows and everybody talking about AI adoption being like a... A really big thing that people are trying to prioritize. There are two pieces. Like one of them is the entire category. The other one is what I think is probably the most tried and true piece that will keep people from actually adopting agents or anything agentic. So the latter is, in my opinion, is permissions. I think it is completely underrated. It is very well established. It's not figured out yet properly. And if you think about scale and enterprise, even if people want to adopt, put aside like all the privacy concerns and everything until they can't have that control for access and knowing that the right thing is going to happen. Especially if you start to mix in things like Akash and Avi Noam jump on a, you know, multi-person agents interaction.

**Avinoam Zelenko** (00:34:24)

You bring your cloud agent and your cursor agent and I'll bring my rover agent and my codex agent. How do we know that they're not sharing sensitive information from like an HR policy or somebody's salary, right? It's hard today. It's not really figured out yet. So that's why I think like the good old boring stuff that has been solved in classic enterprise SaaS, the permissions is one. But I think the Baker category for this whole thing, which I think the industry is starting to really come to terms with is trust. And my personal... Hypothesis that like the single biggest inhibitor of adopting AI and agents at scale, especially large organizations, isn't that capability, isn't people's willingness, isn't privacy. I think it's truly trust. It's knowing that the thing is going to do what it's supposed to do and that you can hold it accountable.

**Aakash Gupta** (00:35:10)

So I feel like you must be one of the people in the world who has thought the most as one of the leaders of agentic confluence about how to keep these knowledge bases, which are essentially the context base for your agent up to date, cleaned up. What are the tips and tricks tools you're using to. Make sure that these are up to date, well used, and good context for your agent.

**Avinoam Zelenko** (00:35:34)

So I'll answer that in two pieces, going back to how things used to work and how things work today. So the way we do it at Atlassian, and we're actually building this for customers and most of it's available. The first thing is what I call like after the fact things, right? So what you'll do is you have this entire context graph All the knowledge coming across. And then what you do is you play a game of catch-up, which we all have to, right? So you'll put in workflows that can be deterministic automation rules, workflows, they can be agentic workflows. And what you'll do is you'll start making sure that, especially for agents using all that context, because all of us are using, you know, Claude, Codex, et cetera, more than ever through MCP, you want to make sure that everything is a source of truth. That has become more important than ever because they're looking at everything And if it's not a source of truth, they're going to make a decision based off of it or tell you you should do XYZ.

**Avinoam Zelenko** (00:36:24)

Right. And you're a lot of times just going to accept it. So the one thing we do again is look at simple things like make sure you label all your content correctly. And this is where I can easily help. So you can do a lot like much smarter labeling to make sure that you have groupings of content that helps you with making sure is content actually relevant or is it stale? Is the person related or is the agent related to the content getting created? Are they even working at the company? They'll have documents that look like a source of truth and person's not there anymore. They're in a different role. So is that up to date? And then other things that you'll have is like things like content duplication, right? There will be a document. There will be a similar thing. And the bigger the company, people are working on similar stuff.

**Avinoam Zelenko** (00:37:05)

So that's where you actually set up these different flows and you build these different agents to basically kind of chase things after the fact. So what's happening is people are throwing context into the system. Agents are piling more context into the system and then you're chasing. So that's one thing how we do it with these different workflows that we build. That include automation work closed plus an agent or different agents that do that work. The new way I think of doing that thing is in runtime. So I actually call it front-loading content hygiene. I posted about this on LinkedIn. So we have this context within Confluence. You basically work in spaces, right? Which is kind of like a container where all the knowledge works and people work on it. So we've built a space equivalent of like an agent sendee, which is basically called space instructions.

**Avinoam Zelenko** (00:37:46)

That actually is something that it sits and is embedded on Atlassian's teamwork graph. So it can be used from any agent. And basically what it does, it'll use the teamwork graph to create those instructions And understand like, hey, this is a space where Akash and Avignon work on the next generation of agentic confluence. We work with 14 different people. These are our project timelines. These are our templates. This is how we communicate. This is how we make decisions. So many different protocols. These are the skills we use. And then that much they get saved and updated automatically and dynamically based on actual changes as a field at the space level. And then any agent writing into the space, whether it's An agent from within Atlassian or whether it's what a lot of people have is like Claude writing into Atlassian. As soon as that gets created, it has to fit those instructions and get front loaded.

**Avinoam Zelenko** (00:38:35)

So then you actually front load the entire content hygiene. And the beauty of it is instead of asking and chasing people, Hey, can you update this page? Hey, is this thing correct? Can you label this? Can you tell me what the status is? Everything becomes uniform and it's completely transparent to the user because the agent has to adhere and then you get this uniformity and that can carry to organization of content, look and feel, themes, company policies. So like I said here in this post, that's actually something like it's one of the things I'm the most bullish on at this point.

**Aakash Gupta** (00:39:05)

So if you compare not just discovery like we just did, left, right, what it was and what it is now, but the PM role, what it was when you weren't building AI features versus what it is now that you're squarely focused on AI agentic features, how has the role changed? To throw out buzzwords like AI in the industry. A lot of folks were thinking as

**Avinoam Zelenko** (00:39:34)

you build out agentic capabilities, You kind of keep on working with the capabilities that you've been doing to date. And then what you do is you try to, we hear this from a lot of customers across multiple industries, like the entire industry, is things feel bolted on. And that basically reflects the way of working that the team's thinking about. So they'll build something and then they will think about an agentic capability. As a checkbox or after And when you actually make it part of the definition of done, right? You have to think about this. You have flip the entire thing. You haveと think about it from a perspective of how will this work with a skill? How will this be exposed to MCP? How will it work with any agents? How will they show up in a way That still solves for a real customer problem and it's not just saying hey this has AI.

**Avinoam Zelenko** (00:40:28)

I think that's like one of the biggest changes in just how we think about working and bringing that to the forefront of when we actually plan things. I think that's one. I think the second piece and this may be I don't know if it's counterintuitive but I think I've heard a lot of folks talk about this. I think PMs Level of judgment and level of really, really going deep on the areas that they work on has become more important than ever. Yes, we can write faster PRDs and draft and everybody has their different approaches. But just given the level of complexity that now exists within anything that you can build because you can build so much, definitely doesn't build you should build so much. The role is even harder now. In a world where you can build anything, Once it used to be, I could prioritize three things.

**Avinoam Zelenko** (00:41:14)

Now I can prioritize, I need to prioritize potentially infinite things. And I think that means you really need to have a deep understanding, much deeper than previously, of the customer problem, really through all the interactions and the experience, because the bar is just that much higher.

**Aakash Gupta** (00:41:28)

So Atlassian is a $55 billion company. You guys have been around for 20 plus years at this point. You're one of the giants of SaaS. How has product management changed inside of Atlassian? How has AI PMing really changed your day to day? And what would be the concrete changes in your day to day?

**Avinoam Zelenko** (00:41:50)

So I would say a couple of the changes that are very concrete, which we've been seeing change Within Atlassian, NPM, one is how much closer we're getting to our partners. And I mean, our key partners, right? When you think about design and engineering. And because these different tools allow us to visualize concepts a lot quicker and better and better fidelity all the time. I think it's brought us a lot closer on one hand to design and the roles are melding a little bit more. And I think you'll also see that where as a product manager, if you want to understand something, you can come a lot closer to engineering and basically kind of learn based off of the code base, right? And have a much deeper understanding of what's happening.

**Aakash Gupta** (00:42:37)

So a lot of people are fascinated and want to work for Atlassian. As it's famous for, it is one of the few companies that has stayed remote. You guys were actually remote before remote was school. So you guys have had a lot of those ways of working for a long time. But when I ask my cohort students, Atlassian is consistently one of the most cited companies that people want to work at. So what does AIPM hiring at Atlassian look like?

**Avinoam Zelenko** (00:43:03)

So we've introduced recently, it's a pilot kind of program or part of the interviewing at Atlassian, which is what we call an AI fluency interview. It's an additional interview within the panel itself. What I can say about it, I'll kind of break down why we introduced it, what fluency means to us, where we're honestly at, et cetera. So the reason that we introduced it is because, like you said before, we're noticing the PM work is changing, and we want to have a deep understanding of how candidates actually use AI. But at the same time, we want to keep the product judgment in the driver's seat, right? So we don't just want to see that people can use AI, and it's kind of a little bit like unfailable. But the judgment piece, like I was saying before, has become more and more important. From a fluency perspective, like when we say AI fluency, the things that we're thinking of are what it means to us.

**Avinoam Zelenko** (00:43:57)

So it's things like judgment, curiosity, how do you learn? And more than anything, because like our whole mission is to unleash the power of every team or the potential of every team, sorry, is how do you help other people work better with AI, right? So it's not just about having the most tools, writing code, like having tons of skills or just automating everything. It's making sure that you're lifting and making everybody else better in the process. Where we're honestly at with it is, you know, we've posited with like live AI exercises. And to be honest, those have come up like pretty awkward. And it ends up kind of just being like a one-shot prompting under pressure exercise, which I don't think is that useful. What we've seen that works a little better is, you know, when you talk to somebody and understand like how they're using AI, how somebody's approach might have evolved, what's changed about how they work, like you were asking me, you know, then and now.

**Avinoam Zelenko** (00:44:50)

You know, what does that feel like? But again, open company, no bullshit. This is still a pilot. We're definitely learning as we're refining this approach. So it's definitely a new part of the interview. We're learning. It's been fascinating and I've been very involved in the process.

**Aakash Gupta** (00:45:05)

It sounds like if you are someone who's interested in passing Atlassian, the particular process that you guys have might change, but you are keen to understand how up-to-date people are with AI, how they're using it, whether they understand the latest technologies, whether they have AI product sense and they understand when AI should be built into the product or when it shouldn't. So what would be the right Learning roadmap and specific resources, whether that's people to follow, books to read, newsletters to subscribe to that you would recommend people latch on to in order to get that knowledge and insight.

**Avinoam Zelenko** (00:45:42)

I think to your point, it's really more about, like I said, the correct combination between judgment and leveraging these different tools. And again, a really important dimension of it's not just about me, me, me. It's about we, we, we, right? How do we uplift everybody around us in the process? And I think some folks and like I'll share like resources or people that I follow that I think have been very enlightening. One, and it's not just because we're talking today, one is you. Really been enjoying the content and I think you're spot on in so many things that you say, whether it's keeping up to date with everything that's happening, which is just harder and harder by the day. So I think you're doing a huge service to the entire industry about what you're doing. But also keeping everybody grounded and don't just make it about the tools.

**Avinoam Zelenko** (00:46:32)

Figure out how the tools improve your work and in turn the work of people around you. So that's where I think people like, you know, Lenny's incredible and there's so much to learn from like just the diversity of people that come up there. There's some other people that I really enjoy that I think just help you stay across things. Another one that's a big favorite for me is Ruben Hasid. If you want to go deep on anything clawed, highly recommend. Yeah, those are some of the resources that I've been thinking. But honestly, I think curiosity has just become like one of the most important things alongside judgment way more than it used to be. If you're not curious nowadays and you're just using things because people are using them, like you're really going to have a hard time in my opinion.

**Aakash Gupta** (00:47:12)

Too kind of you. Thank you for listening to me with Lenny and Ruben. Yes, I highly recommend both of them. They're legends. So they have excellent content. And I agree, like just try out the stuff, try to make time for it. If people want to learn more, they want to get in touch with you, they want to find you online, where should they go?

**Avinoam Zelenko** (00:47:28)

Yeah, I mean, fairly active on LinkedIn. I try to be as responsive as possible. So yeah, I would say LinkedIn is probably the best place to find me. I started posting recently on X, so not as active there, but you could probably find me there too.

**Aakash Gupta** (00:47:41)

And you guys now know the hack to get on his calendar, right?

**Avinoam Zelenko** (00:47:45)

There's a post on LinkedIn where I've shared that link publicly to anybody that wants to schedule a time.

**Aakash Gupta** (00:47:49)

Wow. So you can find the post on LinkedIn or better yet, I think. Go use Confluence. Find an area to give him some real feedback. File the feedback ticket. He'll get his calendar. And we will see you guys in the next episode. I hope that he gets at least five to ten of you on his calendar.

**Avinoam Zelenko** (00:48:07)

We will see you guys soon.

<!-- sponsor -->
**Aakash Gupta** (00:48:08)

Thanks for watching to the end. It really helps if you can leave a comment down below on the video, make sure that you are subscribed on the channel you are listening and rate and review us. If you want access to a year free of my favorite AI tools, including bolt.new, Airtable, Speechify, Descript, Magic Patterns, Linear, Arise and Mobbin. Then check out my bundle at bundle.akashg.com. It comes with a year-long subscription to my newsletter where I write up every single podcast and give you weekly deep dives to advance your career. I'll see you in the next episode.
