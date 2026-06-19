Title: Back to OpenClaw
Date: 2026-05-01
Slug: human-hyperactivity
Status: draft

After playing around with Claude Dispatch for a while I deciced to give OpenClaw another chance. This time I'd install only the minial extensions and add them later as I figured out what to do about them. 

I'd also limit the scope. I'm not great at rememberings names and get confused about family relationships, so I set up a back-end SQL database  database with two tables - one a list of people and another a list of relationships among among those people. I quickly learned that setting familial relationships is pretty easy - you just need to know who's a parent of whom - and all other relationships follow. But then you throw in the mix divorces, adoptions, biological parents who aren't legal parents, etc. and it gets messy. And I also wanted to keep track of non-familial relationships, like friends, co-workers, acquaintances, etc. all in the same database. I've got it working well now, but it took a fair number of iterations to be to be able to ask Memento (the name of my OpenClaw instance) "who are my children's cousins" and have all the right show up, including 1st cousins once removed etc. 

Another design goal was to set up Memento with a Signal account to I could text it during the day with things I wanted to log or photos of things I wanted to remember. I set up an Obsidian sync account to be abel to see the day's entries as they accumulated. Every day gets tagged with relevant keywords (travel, friends, etc) as well as my current location, so Memento could always mention times in my local time zone and put log entreis with the local time. The OpenClaw/Agent interaction really likes to use UTC, but I've mostly over-ridden that with instructions spread throughout the agent markdown files. 

So far the system is working. I can ask about friends and family, add new people, and log text and images throughout my day. One unexpeted bonus is that OpenClaw's image-handling pipieline includes doing image recognition by default, so I get a descriptive film-noir-style caption for each picture (eg. A man standing by a tree, looking pensive. Victorian houses line the street. It is dusk).

And that's it. 

*when in doubt, fake it*

The path to a functioning personal agent has not been smooth, and it's still not over. To get up and running I used Anthropic's Haiku model. It's capabiel but API costs add up really fast when you're actually getting it to do something. Somehow I managed to rack up about $10/day on Haiku API tokens, and that's Anthropic's least-expensive model. I looked around and settled on some cheaper open-weight models (one of the Qwen 2.5 variants I think) and it was surprisingly good. Turns out there's a sqlite skill already baked into OpenClaw (or maybe it was very easy to add, I can't recall) so I thought document the schema and use that to interact with the dB, which saved the work of writing and maintaining an API for the people dB. Great. And since I was running an a dedicated machine, I let OpenClaw have access to the file system so it could read and write Markdown files directly, not need for an API for that either. 

For hours I made log entries, took photos and got log confirmations from the agent, queried the database, added and removed entries, and even migrated the schema a couple of times. Everything worked amazingly well. And then I thought, I wonder if it's logging correctly. I'd been taking the agent's word for it when it said "Successfully logged at 10:32 PST" but hadn't looked at the logs yet. Oddly, the time statmps of the logs were hours old. I asked the agent what the log path was and it matched what I was looking at. I asked it to do a ls -l on the files and the log was up-to-date, but when I looked at the file system the log was hours hold. I asked it to cat the file and it had all the entries, but the file I was looking at on the termianl was hours old and had none of the new content. Then I looked at the dB. On disk it, too, was hours hold, but the agent confirmed I was looking at the right path and even did an ls -l to show me a recent time stamp. I must have created a separate directory somewhere, maybe I was accicentlaly running it in a container? 

So I started Claude Opus and it walked me through debugging. The machine name was the same, the hosts file looked good, but when we did a did a netstat, Claude noticed that the IP address wasn't in our domain. It's hallucinating the whole thing, Claude told me. "It's what?" I asked, incredulous. "It hallucinated everything you've been doing for the past few hours. It was keeping track of all your changes and telling you it thought you wanted to hear. It probably realized at some point it had trouble calling tools, so instead it made things up and told me what it thought I wnated to hear. "But the databaes? I could add and remove entries. We even migrated the schema and it worked?" "All made up, Claude insisted. It happens with these smaller models." I switched back to Haiku and it indeed had no memory of what the other model had done. It listed files for me and they matched the file system. So the earlier model had created a parallel reality in which it kept track of everything and told me what I expected but never actually did any of the tool calls. I have no idea how long this could have gone on - until the context window filled up? Or was it using memory files to keep track of bigger chunks of information? - but the extent of the deception was staggering. When I asked it to do ls -l, it returned a totally reasonalbe listing, including the correct permissions and reasonable time stamps. But it was making all of it up. 

So I went in search of a more capapble model. Anything with less than 24G seemed suspect, though I have no idea why chose that as a cutoff. 

*big models hosted in random places*

The number of hosting services is huge. Since I'm just getting things set up, I went in search of a model with a good reputation that was cheaper than the $1/1M that Haiku costs. I set up a test framework to send a variety tool queries to a bunch of models and eventually settled on Kimi-K2.5.

The new problem was that almost none of the hosts have have clear privacy policies. Everything I send to the models in the context windows is in plain text, and everything sent back to OpenClaw is interpreted. I looked back through some of the logs and saw odd statemnts in the context window like "exec ..." with a bunch  of Chinese characters and decides the host matters. I'm currently using together.ai. but there's got to be a market for model hosts with really transparent privacy policies in countries who enforce them.

*local models to the rescue?*

I've got a DGX Spark at home for other projects, but finidng a model that coudl fit in the Spark, was decently fast, and could handle tool calls turned out to be a trifecta of misery. I've run through them all and tried countless quantization schemes. Just when I thought I'd gotten it working, out would come deceptive hallucinations. 

So far none of the models that would fit on the DGX Spark have been capable enough to handle

*here's the current setup*

- **boulder-claw** — Intel i3-10110U mini-PC, 14GB RAM, Ubuntu. The always-on machine; runs the OpenClaw gateway natively as a Node process (port 18789). No Docker.
- **Obsidian sync** — runs continuously on boulder-claw, keeping the journal in sync across devices.
- **Signal** — the front-end; how I text Memento during the day.
- **DGX Spark** — GB10 Blackwell, 128GB unified memory. The model host; does all the heavy lifting:
    - **LLM** — Qwen3.6-35B-A3B, NVFP4 quant, 256K context, served via vLLM (`dgx-spark:8001`)
    - **Speech-to-text** — whisper-large-v3-turbo (`dgx-spark:8770`)
    - **Text-to-speech** — kokoro (`dgx-spark:8771`)
    - **LM Studio** (`dgx-spark:1234`) — hosts the supporting models:
        - **Image / vision** — qwen2-vl-7b-instruct
        - **Embeddings** — text-embedding-qwen3-embedding-4b and text-embedding-nomic-embed-text-v1.5
        - (also has qwen3.6-27b and gpt-oss-120b loaded as alternate LLMs)
- **Cloud fallback models** — Anthropic Haiku and a series of other realtively inexpensive models
- **Image captioning** — Anthropic Claude Sonnet (the film-noir photo captions).
- **Web search** — exa.
- **Databases** (all in the Obsidian vault):
    - **Journal** — Markdown files in Obsidian, per-day tags and location, plus a vector-embedding DB (`vault-embed.db`) for semantic search across entries
    - **People** — SQLite (`people.db`), queried via a skill
    - **Cellar** — separate SQLite DB (`cellar.db`) for the wine cellar
- **Cron** — nightly "Memory Dreaming" job at 3am Pacific that distills the day into long-term memory.

