# 9 Ways Smart People Will Use AI in 2027

In 2026, AI agents went mainstream. Now it's time to learn how to use them well.

In 2027 the gap between the people who use agents well and everyone else is going to get massive.

After spending basically every day this year building with agents and talking to the people who are at the frontier of using tools like Claude Code, Codex and Gemini, I realized there are 9 things the smartest people are doing that almost nobody else is.

Each one of these comes with a trend, so I'll give you the trend first and then show you what I'm actually seeing.

## 1. They edit videos with AI

**The trend:** AI is getting so good at editing videos, especially models like Claude Opus 5.5, Fable 5.2 and Gemini 4 Neon.

Everyone is saying that AI is flooding the internet with slop. But when I look at what high-agency people are doing with AI, I see the opposite.

My video How Smart People Are Using AI Right Now got 495,000 views, and it was entirely edited with AI. And it's not just me. I can tell you with 100% certainty that Alex Hormozi is using AI for the animations in his video intros as well, and I've been creating very similar animations directly inside Claude Code.

![Alex Hormozi with an AI-animated whiteboard behind him](https://raw.githubusercontent.com/rbrown101010/images-quick/main/newsletter-9-ways/01-hormozi-ai-whiteboard.jpg)
*Alex Hormozi in [Unfortunately, Business Really Is This Simple](https://www.youtube.com/watch?v=oUmxbNB6BH0&t=951s). The whiteboard drawing itself behind him is AI animation.*

![My video How Smart People Are Using AI Right Now](https://raw.githubusercontent.com/rbrown101010/images-quick/main/newsletter-9-ways/01-riley-smart-people-video.jpg)
*My video [How Smart People Are Using AI Right Now](https://www.youtube.com/watch?v=4PO0x-myitw), edited entirely with AI.*

I think a lot of people overcomplicate the editing process with Claude Code. The easiest way to get started is to film a video, give it to Claude Code, and then tell Claude Code to edit it.

Here's exactly how I did the intro for this video. I filmed it in a tool called [Tella](https://www.tella.com). When I press stop, the clip automatically uploads, and because Tella has an MCP, I can just go to Claude Code and tell it to find the video, download it, then edit it. My intro was only going to be around 35 seconds, but I recorded for a minute 20 and made a lot of mistakes. This is the prompt I gave it:

> Hey, I just recorded a video. It's my most recent video on the Tella MCP. I need you to download the files from the first clip in the timeline at full resolution, and I want you to edit a rough draft of the video. This is a long-form video. Use the normal music that I normally use and make a high-quality intro showing relevant things on screen, and really make sure it's high-quality, polished and amazing. Cut out the parts where I mess up. Please edit the video now.

I use Opus 5.5 on high for this. It went back into my previous videos to see how I've edited them in the past, downloaded the raw clip, transcribed it, cut out the mess-ups, gathered real assets for the pop-ups, built the intro with my usual song, rendered it in 4K, checked the sync and the frames, and then saved it to a link I could watch. It took about 15 minutes, all automatically.

![Filming this video in Tella, camera overlay on top of the screen](https://raw.githubusercontent.com/rbrown101010/images-quick/main/newsletter-9-ways/01-tella-recording-overlay.jpg)
*Filming this video in [Tella](https://www.tella.com): my camera overlay sits on top of the screen while it records, and its MCP lets Claude Code grab the clip the second I press stop.*

It uploaded the edit to [v2.video](https://v2.video), which is a project I'm working on. It's 100% free, and it keeps every version of your video on the web along with the prompts behind each one. I watched the first version, left three comments right on the video (show more of the Claude Code and Codex UI, pick better graphics for two of the boxes, and cut the awkward pause at the end), and told Claude Code: "Hey, I just added 3 comments. Can you please fix all those and then send me a new version?" A couple of minutes later there was a version 2 with every change marked.

Normally I give it way more instructions up front, but even with almost no instructions I thought it did a pretty good job. And everything I just showed you can be done inside Codex or Antigravity too. I'm just used to Claude Code.

## 2. They hack their own hardware

**The trend:** AI is getting really good at reverse engineering hardware, which makes every single device in your home customizable by you.

I've talked about this one before, but a guy named Gathin got almost 9 million views on this one post. He wrote: "Vibe coded my parents' TV this afternoon! It was showing a sponsored ad before you could even get to Netflix. Gave Claude Code the model number, it found the TV on wifi, removed 25 Xiaomi packages and wrote a new launcher. Looks like an Apple TV now." And look at this, it's a completely different experience. He even posted the code so anyone can do it.

![Gathin's Xiaomi TV before and after](https://raw.githubusercontent.com/rbrown101010/images-quick/main/newsletter-9-ways/02-gathin-tv-tweet.jpg)
*Before and after on his parents' Xiaomi TV. [Gathin's post on X](https://x.com/gathint/status/2111379569030939102)*

And this isn't just some devices. People are figuring out you can do this with almost any device, including a Jeep. My good friend Mhhammed Zulali just started a new YouTube channel, and his last video got 2 million views because he reverse engineered his car. He set up a little box with an MCP server, which is basically a plug for AI agents, so any agent that plugs in can see the 41 things the Jeep can do, like start the car, roll down the windows and turn on the hazards. So Claude, ChatGPT, Grok and Muse can all control it, but only the specific agents he gives his private key to. And this car is 32 years old. It was made in the '90s.

![AI in my 1994 Jeep](https://raw.githubusercontent.com/rbrown101010/images-quick/main/newsletter-9-ways/02-jeep-video.jpg)
*[Claude reverse engineered my 32-year-old Jeep. Then it started controlling it.](https://www.youtube.com/watch?v=WPj3aQ-xxpI)*

So people are using AI to control not only TVs and cars, but also Game Boys and any gaming console. I've seen people do toasters, fridges, lights, speakers and monitors, and very soon it'll be humanoid robots.

There's a concept going viral in Silicon Valley right now. A lot of really smart people are working on software startups, and investors are telling them to pivot to hardware. As the price of software goes down, it's getting easier and easier to create software on command, and people are just building software for themselves. So if you want any sort of moat, hardware might be a better play.

What I'm most excited about... a new type of hardware is emerging: hardware that's built to be hacked. You can think of it as customizable agent hardware, and I think this category is going to be massive. The best example I've seen (not sponsored, I don't care if you buy it) is the lamp from a company called Autonomous. It's open source so you can fully hack it. It has a little camera and a speaker so you can talk to it, and you can plug Claude Code directly into it and control exactly what it does.

![Autonomous Lamp](https://raw.githubusercontent.com/rbrown101010/images-quick/main/newsletter-9-ways/02-autonomous-lamp.jpg)
*The open source [Autonomous Lamp](https://www.autonomous.ai/robots/lamp).*

The best way to get started is to take the products you already have. I've already done this with my [ModRetro Chromatic](https://modretro.com/), which I set up to work with Muse. And I jailbroke my [Rabbit R1](https://www.rabbit.tech/rabbit-r1), if you guys remember that from a couple of years ago. I've been able to control Claude Code and Antigravity through these devices and get them to do whatever I want. I highly recommend messing around with this. A lot of smart people I know are doing it.

## 3. They build agent-native apps

**The trend:** I believe the biggest opportunity for growth is creating agent-native applications that live inside ChatGPT, Claude and Gemini.

Let me show you exactly what I mean. In the ChatGPT desktop app, I'm using Codex. If I click the three dots, I can open Notion, and Notion opens up right there inside ChatGPT. I don't go to an external browser or open the Notion desktop app. And what's cool is I can use my ChatGPT subscription to get it to do things in the app. I asked it to write a new intro for the long-form video I'm working on and add it to the top of the page in purple text. It did it, I asked it to make it a little shorter, and 14 seconds later it had shortened it to about 75 words. I never opened Notion.

![Notion open inside the ChatGPT desktop app, edited by Codex](https://raw.githubusercontent.com/rbrown101010/images-quick/main/newsletter-9-ways/03-notion-inside-chatgpt.jpg)
*Notion open inside the ChatGPT app, with Codex writing into the page from the side panel. From my recording.*

If you've been watching my videos, you know I talk a lot about plugins. They let you plug whatever AI tool you use into all of your other tools. But on Dev Day a couple of months ago, OpenAI announced something called plugin extensions, which basically give an app its own interface inside ChatGPT. And Claude is building something very similar.

And plugin extensions are a pretty big deal. They're built on something called MCP Extensions, so they work across ChatGPT and Codex. Basically a developer can put their app right in the ChatGPT sidebar, open it in a panel next to your chat, open your files in their own viewer, let you @ mention it in the composer on the desktop app, or show you a proper form when it needs something from you. Canva has tabs in the sidebar, Figma lets you @ mention and insert your files, and Adobe opens files right inside ChatGPT. And it's coming to Free and Go users on the web soon, so this is going to be in front of a lot of people. ([TechCrunch](https://techcrunch.com/2026/09/29/openai-expands-chatgpts-plugins-with-app-like-interfaces-and-automations/), [IT Brief](https://itbrief.com.au/story/openai-adds-plugin-extensions-across-chatgpt-codex))

![ChatGPT plugin with its own interface](https://raw.githubusercontent.com/rbrown101010/images-quick/main/newsletter-9-ways/03-chatgpt-plugins-techcrunch.jpg)
*[OpenAI expands ChatGPT's plug-ins with app-like interfaces and automations](https://techcrunch.com/2026/09/29/openai-expands-chatgpts-plugins-with-app-like-interfaces-and-automations/) (TechCrunch).*

So take [MagicPath](https://chatgpt.com/plugins/plugin_asdk_app_6a883213fb288191aa91f89a5db31f60), which is an app that lets you create designs and stores them on a Figma-like board. Not only can I mention it and say "please create a design," I can also add it to the side menu, and when I click on it, it opens up a whole new UI.

![Pietro Schirano's post on X: MagicPath grew over 2000% after launching its ChatGPT plugin extension](https://raw.githubusercontent.com/rbrown101010/images-quick/main/newsletter-9-ways/03-pietro-magicpath-tweet.png)
*Pietro Schirano from MagicPath, the day after launch: "Stop what you're doing and build a plugin extension for ChatGPT. We've grown over 2000% since the announcement!" ([his tweet](https://x.com/skirano/status/2105353473118404648), 1.6M views). Two days later he [added](https://x.com/skirano/status/2106119055664980015) that their revenue hasn't stopped growing.*

I'm doing this with my own app too. [v2.video](https://v2.video) is open source, and I'm working on making it fully agent native in Claude Code and Codex. Soon you'll be able to @ mention v2 and say "please edit the video in my downloads," and when your agent is done editing, v2 will open up directly in the side panel.

I believe this is how a lot of people are going to discover software. As more people use ChatGPT, Gemini and Claude and fewer people search things on Google, AI is going to use the most agent-native applications. So if you're building an app right now, or you work at a company that sells software, make your app an agent-native app. That basically means an app designed to be used with agents, not just humans. It has to work directly inside these applications.

## 4. They give their agents access to compute

**The trend:** AI is getting so good at advanced workflows like video editing, 3D modeling and really advanced simulations that agents will rent their own compute on command. If a task needs a bigger, more powerful computer, the agent will just rent one.

As many of you know, I've been using Fable 5.2 and Opus 5.5 to create really high-quality Blender movies in 4K. Claude builds the scene in Blender on my computer. But if I wanted to render a video like that at 4K, it would have taken over a day on my MacBook Pro. So I used RunPod instead.

![A 4K Blender render of Clawd standing on a laptop keyboard](https://raw.githubusercontent.com/rbrown101010/images-quick/main/newsletter-9-ways/04-blender-clawd-render.jpg)
*A frame from one of my 4K Blender movies, made with Claude Code. From my recording.*

To make a video like that, I might use a prompt like this:

> I want to create a 4K animated video in Blender using Cycles. But first /runpod-check

Cycles is the absolute highest quality renderer, and it needs a lot of compute. My MacBook Pro M4 is a nice computer, but it's still not nice enough to render at 4K. If we want it to look like Pixar, we need access to compute. That little skill at the end checks which GPUs we can rent and tells me my balance on RunPod.

RunPod is just a company with massive data centers full of GPUs, and we can rent them. And by we, I mean my agent can rent them, because they have an MCP that Claude uses. It uploads all the Blender files to that computer and renders there. You get access to all the best GPUs, like the B300, A100, RTX 6000 and 5090, and you rent them by the hour.

![RunPod](https://raw.githubusercontent.com/rbrown101010/images-quick/main/newsletter-9-ways/04-runpod.jpg)
*[RunPod](https://www.runpod.io/pricing) rents GPUs by the hour, and Claude can rent them itself.*

Obviously I would rather own my own GPUs, but they're very expensive. If you have a project and an extra $20 or $30, and you need a really high-quality 20-minute video, you can just rent them with RunPod or one of the many other services (not sponsored). The point is you have access to compute if you set up a single skill, so don't feel limited by your computer.

## 5. They make video games for their followers

**The trend:** AI is getting so good at making video games, specifically Gemini 4 Neon and Claude Opus 5.5, that you can just build multiplayer games for your followers, mostly for free. It helps you build your brand, your world and your exposure, and it can also be used as a lead magnet.

In the old world, a small indie video game might cost you around $50,000 to find someone to build it. Maybe less, maybe more, depending on the game. In 2027, all you really need is a Claude Max account, and you don't need any coding experience to make a very good MVP. You can use GitHub, Convex for the real-time database and Vercel to host it.

That's how I made the Call of Duty style game I was playing live with my followers. In between matches we were editing the map and making changes to the game, adding killcams, weapons and buildings.

![Pieter Levels' post: his free AI-made flight game hit $1M ARR in 17 days](https://raw.githubusercontent.com/rbrown101010/images-quick/main/newsletter-9-ways/05-levelsio-flight-game-tweet.png)
*Pieter Levels made a free-to-play flight game with AI and it [hit $1M ARR in 17 days](https://x.com/levelsio/status/1899596115210891751) from in-game ads. Here's [my Call of Duty style game](https://x.com/rileybrown/status/2095679352927056230), which I [streamed and kept building live](https://x.com/rileybrown/status/2096024855569215717) with my followers.*

As video games get more popular, which is happening rapidly, and the cost of making them goes down, which is also happening rapidly, I think more people are just going to release them for free. And as a content creator, your job is to provide as much value as possible for free. Nothing is more valuable than creating something fun that can be shared with friends.

If you look at marketing funnels the old way, from about 2015 to 2024, you'd have content at the top, you'd funnel people to a community or a newsletter, and then over time you'd nurture them and upsell them on a product or a course. Those are still very popular today. But next year I think we're going to see games enter that funnel.

![The old marketing funnel vs the new one with a game for your followers](https://raw.githubusercontent.com/rbrown101010/images-quick/main/newsletter-9-ways/05-old-vs-new-funnel.png)

A game can also be educational. As a creator, I might release a game that teaches a concept better than any video on the internet. And if 30,000 people sign in with their email to play it, that's a very effective lead magnet, and a way more fun way to gather emails. I have a [newsletter](https://learn.agentnative.inc) and I think it's great, but so many people have newsletters, and almost nobody is making games. So I predict this will be a massive trend, because it's blowing my mind what you can create with just a $200 Claude Max account or even a Gemini account.

## 6. They make AI check the work of other AI

**The trend:** AI models are good at different things, so smart people have them check each other's work based on what each one is good at.

A lot of people talk about this from a software engineering perspective. I like to look at video editing, because that's what I use the most. I'm constantly editing videos for my content and for some of the companies I work with. And what I've found is that Opus and Fable are much better at visual creation.

![Asking Claude for a video in the Claude app](https://raw.githubusercontent.com/rbrown101010/images-quick/main/newsletter-9-ways/06-claude-prompt-video.png)

What [Gemini 4 Neon](https://deepmind.google/models/model-cards/gemini-4-neon/) is good at is *video understanding*. You can give it a video, and it actually watches and listens to it at the same time, with a deep understanding of the video in a way that Opus and Fable don't have. It's actually the only frontier model in the world with this capability.

So I turned this into a skill. I call it my Gemini Video Analysis skill. Claude Code edits the video and renders it, then hands it to Gemini, which watches and listens to the whole thing and sends back notes with timestamps, like dead motion graphic beats, harsh flash cuts, small glitches and flat audio. Claude fixes those and makes a new version, and they go back and forth in a loop until they basically agree it's good enough. Then it comes to me. Every time I create a video now, Claude Code runs it for me.

![How my Gemini Video Analysis skill works: Claude Code edits, Gemini watches, Claude fixes, loop until it's good](https://raw.githubusercontent.com/rbrown101010/images-quick/main/newsletter-9-ways/06-gemini-video-analysis-skill.png)

This is the workflow I used for my [v2.video](https://v2.video) launch video, which got 319K views and almost 7K bookmarks. It was 3 minutes and 23 seconds long and all generated in code, and honestly it was terrible at the beginning. But Claude and Gemini went back and forth until it was pretty close, then I asked for a few more tweaks and posted it. Gemini even picked the Social Network music, because it realized that's what other people have used as background music.

![v2.video launch video, version 1 vs version 2](https://raw.githubusercontent.com/rbrown101010/images-quick/main/newsletter-9-ways/06-v2-launch-versions.jpg)
*A frame from [my v2.video launch video](https://x.com/rileybrown/status/2126431351914233943), made by Claude Code with Gemini checking every version.*

## 7. They build their own algorithms

**The trend:** Algorithms are getting more powerful, but you can use AI agents and APIs to build your own feed.

Speaking of a bunch of AI-generated content flooding our timelines, we also need the antidote. With more video entering our feeds and algorithms getting much better, we need to start building our own algorithms. The best founders I know right now, and content creators for that matter, are protecting their attention at all costs.

I make content on AI trends, so obviously I need to know what's happening, but I only check Twitter once a day now. Every morning I have Grok Bot find all of the biggest headlines that I would have had to scroll to find before. Grok Bot has Twitter baked into it, so you don't need any extra API keys.

![Grok Bot controlled from Claude Code](https://raw.githubusercontent.com/rbrown101010/images-quick/main/newsletter-9-ways/07-grokbot-claude.jpg)
*[You can now control GrokBot from Claude Code](https://x.com/rileybrown/status/2109352621081309215), my post on handing Twitter research to Grok Bot.*

And here's why this is really your own algorithm. I can just tell it: "Going forward, I care mostly about things people can immediately use that would improve their life. If they're kind of scientific and out of most people's understanding, don't include those from now on." The Instagram algorithm and the X algorithm are made to keep you on their site as long as possible. With AI agents, we can tell AI to feed us the content we want and optimize for the things we want.

Another one: the podcasts my podcast app recommends on its homepage are never the ones I actually want. So I gave Claude Code the ability to search all podcasts with Exa's podcast search. All you need is a single Exa API key and a skill, and Claude Code can search the full transcripts of 3.2 million episodes and find the exact episodes you'd want to listen to. I haven't set it up to run every day yet, but that's what I plan on doing.

![Exa podcast search freshness benchmark](https://raw.githubusercontent.com/rbrown101010/images-quick/main/newsletter-9-ways/07-exa-podcast.jpg)
*[Exa's podcast search benchmark](https://x.com/ExaAILabs/status/2115491138530591051). More on the launch: [Exa opens 3.2M podcast transcripts to developers](https://alphasignal.ai/news/exa-opens-3-2m-podcast-transcripts-to-developers-through-one-search-api).*

I want to do this everywhere I consume media. I want AI agents to filter out the slop so I only watch things I'll actually enjoy or get value from. As the content keeps piling up, I think this is going to be critical.

## 8. They treat agents like employees with real responsibilities

**The trend:** In 2026, AI got really good at doing tasks, even multi-step ones. Now we're reaching a point where AI can work autonomously, as long as it's deeply aware of your goals. So smart people will stop using agents just for tasks and start giving them responsibilities.

This Twitter article really changed my perspective on agents. It's called How to Give Your Dot Responsibilities, and it talks about the difference between tasks and responsibilities.

![How to give your dot responsibilities](https://raw.githubusercontent.com/rbrown101010/images-quick/main/newsletter-9-ways/08-dot-responsibilities-article.jpg)
*[How to give your dot responsibilities](https://x.com/nickbaumann_/status/2116302459358572942) by Nick Baumann on X.*

I've turned that into something I call the ROCKETS framework. Instead of going to your agent and telling it to do a specific task, you hand off an entire responsibility, which can be a whole bundle of tasks. A task might be "respond to Google and let them know the video might be one day late because we're still editing it." The responsibility is more open: keep brand deals moving. But when you hand off a responsibility, there are other things you need to spell out. Here's how I set it up for my brand deals:

- **R, Responsibility.** My example: Keep brand deals moving.
- **O, Operations and scope: the SOPs and how far its job goes.** My example: Read sponsor email, Slack and briefs. Keep the Notion tracker current. Send or publish only when instructed.
- **C, Cadence and triggers.** My example: Hourly.
- **K, Key results.** My example: No missed deliverables. Each update has a source, an owner and a next step.
- **E, Engagement: how it engages with me or someone on my team.** My example: Flag decisions and deadline risks, skip duplicates, stay quiet when nothing's changed.
- **T, Term.** My example: Ongoing.
- **S, Status.** My example: On.

This one is a little simplified. For a lot of responsibilities you should include many examples of high-quality work, and that's what I like to do. The term can also be a finite period of time. You might say "for the next 45 days, you're responsible for making the quality of my videos much better," or "you're responsible for making sure the [v2.video](https://v2.video) app doesn't go down."

I actually keep a spreadsheet that lists out all of my responsibilities, with everything above for each one. I can go in and change them and my agents will see it, so there's a single source of truth for every agent I use. Right now I'm using GPT Dots and Claude Duet as my persistent agents that work in the background, and both of them have many responsibilities.

## 9. They give software away for free and build a community

**The trend:** Software is getting so cheap to make that creators will give it away for free to build a community and gather leads, and they'll find a way to monetize it later.

The first example is my friend Bilawal Sidhu, who built a platform called God's Eye View. He markets it as the open source Palantir that he vibe coded with Claude. Instead of putting out a paid app that he could have made a lot of money on, he made it open source. And if you look it up on GitHub, it has 67.7 thousand stars. I think it might be one of the most successful GitHub repos this year.

![God's Eye View](https://raw.githubusercontent.com/rbrown101010/images-quick/main/newsletter-9-ways/09-gods-eye-view.jpg)
*[God's Eye View V1 is open source](https://x.com/bilawalsidhu/status/2092011243074945433) (Bilawal on X). Repo: [bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view).*

As soon as you start selling a product and make content about that product, your audience shrinks to the people who might want to buy it, which is not everyone. If you want to create a movement and get more views on a topic, you release something for free. Everyone who downloads God's Eye View can ask Claude Code to make changes to it and contribute back, which created a whole movement around it and made his social accounts blow up. Now all of his content uses God's Eye View, and he can link it in every video.

Just look at his recent videos made with God's Eye View on X:

- [Real-time replay of the Florida Learjet crash](https://x.com/bilawalsidhu/status/2117357076343365958): 2.8M views
- [4D reconstruction of the Learjet crash](https://x.com/bilawalsidhu/status/2117036576530112909): 974K views
- [First person view of the FlyDubai incident](https://x.com/bilawalsidhu/status/2105801653618098525): 149K views
- [Replaying the flydubai flight tracking data](https://x.com/bilawalsidhu/status/2105376872942985583): 116K views
- [4.5 years of the war in Ukraine through satellite fire detections](https://x.com/bilawalsidhu/status/2107853272149315916): 93K views
- [The US skies clearing out during the FAA ground stop](https://x.com/bilawalsidhu/status/2121466120557285653): 56K views

If he had charged for God's Eye View, he wouldn't have gotten close to this many views.

Another great example is Theo with T3 Code. He released what might be the most popular AI coding tool other than Claude Code and Codex, and it's 100% free. It has 86,000 stars on GitHub. People love him because he released a free tool they can use with their Claude subscription and their ChatGPT subscription. I think what he's going to do is take the entire developer market and figure out how to monetize it later. And he's doing that by making it fully free and open source. I think it's genius.

![pingdotgg/t3code on GitHub, 86k stars](https://raw.githubusercontent.com/rbrown101010/images-quick/main/newsletter-9-ways/09-t3code-github.png)
*[pingdotgg/t3code](https://github.com/pingdotgg/t3code) on GitHub.*

And I'm not just saying this. I'm putting my money where my mouth is. We're building a software arm inside my company, Agent Native, and everything we release will be free and fully open source. That's what we're doing with [v2.video](https://v2.video). We released it four days ago, it has 611 stars, and over 3,000 people are using it every day. I don't know what I'm going to do with it other than make it the most useful app for editing videos inside Claude, Codex and Gemini. We'll see.

![agentnativeinc/v2 on GitHub](https://raw.githubusercontent.com/rbrown101010/images-quick/main/newsletter-9-ways/09-v2-github.png)
*[agentnativeinc/v2](https://github.com/agentnativeinc/v2) on GitHub, version control for video projects made with coding agents.*

I genuinely believe that as software gets easier to create, you should give it away for free to build your brand, build goodwill and build trust with your followers, if you like creating content. Creating content is about giving away value, mostly for free, and now software is so cheap that you might as well give it away. Make it really good for you, let your followers use it, and they will love you. This is a huge risk to software companies.

## That's what I'm seeing right now

So there you have it. These are the 9 ways I've been seeing really smart people use AI:

1. They're editing videos with AI like crazy. Alex Hormozi is doing it.
2. They're hacking their own hardware.
3. They're building agent-native apps that work inside the agent tools people already use.
4. They're giving their agents access to compute.
5. They're making video games for their followers.
6. They're making AI check the work of other AI.
7. They're building their own algorithms.
8. They're treating agents like employees with responsibilities instead of just giving them tasks.
9. They're making really cool software, which is super cheap now, and giving it away for free. People will love you, you'll create a movement, and you can figure out other ways to monetize later. Make it open source. It's way more fun.

I hope this helped, and I hope you got at least one thing out of it. I'll see you in the next one.

— Riley
