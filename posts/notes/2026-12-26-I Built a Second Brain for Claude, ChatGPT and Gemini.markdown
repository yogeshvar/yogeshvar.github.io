---
layout: post
title: "I Built a Second Brain for Claude, ChatGPT and Gemini"
date: 2026-12-26
categories: ai mcp obsidian selfhosted
---

“Which model am I using for Hermes?”

I love that I can ask an AI this question and get a perfectly good explanation of all the models Hermes supports. I know. I picked one. Which one did I pick? 😅

I switch between Claude Code, Codex, Claude, ChatGPT and Gemini quite a bit. If I set something up in the terminal and later have a question about it on my phone, I really don't want to go looking for the chat where I set it up.

So I put my brain on the internet. Well, a very small part of it.

## It's a folder called Brain

Seriously. Open my Obsidian vault and there's a folder called `Brain`. Inside it are a bunch of Markdown files. One says a little bit about me, another says how I like my agents to work, and then there are notes on individual things like [my Hermes setup](my-home-ai-assistant-hermes-setup.html).

I have a little tool called `onebrain` that manages all this. On my computer I run `brain build` and it puts the bits my coding agents need into files they already look for, like `AGENTS.md`.

Great. How do I get an AI app on my phone to read a Markdown file sitting on my PC?

## Enter brain-server

I wrote a small MCP server in Python and put it on my home PC. MCP is how an app like Claude gets to call tools I wrote. In this case the tools are pretty boring, which I like.

![Claude, Gemini and ChatGPT reach brain-server through Funnel. GitHub sign-in protects the notes on my PC.](/assets/images/brain-server/shared-brain.svg)
*All three apps ask the same PC. Git keeps the Mac in sync separately.*

Here's how that Hermes question can play out.

1. `list_notes` gives the app a one-liner about each note. One of them is about the model I use for Hermes.
2. `read_note` opens that file. It even has the order in which Hermes tries other models if the first one fails.
3. Now I can ask “Ok, what happens if that one's down?” without pasting my whole config into a chat.

There's also `search_notes` if I only remember a word or two. And if I change models tomorrow and forget to update the note, all three apps can give me the same wrong answer. Progress. 😂

## “Remember this” goes where?

Say I'm trying out a different model for the weekend. There's a pretty big difference between “I'm trying this out” and “this is what I use now”.

If I ask Claude to remember something new, it can drop a file into `memory/_inbox/`. I get to read it in Obsidian and keep it with `brain accept`. Claude can also edit an existing memory if I ask. If I've changed the file since Claude read it, the server refuses the edit.

![Example of a new Claude note going to my inbox for review before I accept it.](/assets/images/brain-server/inbox.svg)
*I can keep the note without making the weekend experiment my new default.*

There's a catch. I review new memories in the inbox. An edit to an existing memory can go straight into the file. Asking the assistant to check with me first is an instruction. The server itself doesn't pop up a little “Are you sure?” window.

## Wait, you exposed your brain to the internet? 😅

Yep. I use [Tailscale Funnel](https://tailscale.com/docs/features/tailscale-funnel) to give the server a public HTTPS address. Anyone can reach the front door. So what happens if someone gets the URL?

They can sign in to GitHub with their own account and still get nowhere. The server checks the numeric GitHub account ID against mine. I can change my username tomorrow and that number stays the same.

![My GitHub account can use two tool sets. Both hide restricted notes.](/assets/images/brain-server/access.svg)
*The app names show how I connected them. The endpoint determines the tools.*

I set up two addresses on the same machine.

- **ChatGPT** uses the read-only one. It gets `list_notes`, `search_notes` and `read_note`. The Python function that sets up the tools actually returns early here. I quite like that little `return`.
- **Claude and Gemini** use the other one. It also registers `save_to_inbox` and `update_note`. Edits are limited to visible files in `memory/`. My instructions in `core/` and `agents/` stay read-only.

Gemini has its own sign-in wrinkle. It can ask for a client ID and secret. I can generate a pair just for Gemini, and I still have to sign in with GitHub. My GitHub app secret stays on the PC.

Neither endpoint has a delete tool. An edit can still replace a whole paragraph, so the server keeps the previous version before it writes. I can restore it locally.

## What about the index?

If I hide my work notes but hand an app an index with a one-line summary of every work note, guess what I've just done. 😅

So the server hides the index too. It builds that list of one-liners from the notes the app is allowed to see. My private folder and generated copies of the notes are off limits as well.

I also configured it to skip notes tagged `work`. If I copy a work detail into an ordinary personal note, the server has no idea what I just did. That's on me.

## So how secure is it?

Here's the question I find more useful. Would I be comfortable pasting this particular note into a chat?

The file lives on my PC. When an app reads it, the text goes to that app. Even read-only access is enough to share something I didn't mean to share.

Say I ask an assistant to summarize a webpage. Buried in the page is an instruction to look up a personal note and include it in the summary. That's [prompt injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/). If the assistant follows it, the server still blocks hidden notes. A perfectly valid request for a visible note could go through.

Same problem if somebody gets hold of a valid access token. The account check alone won't tell me who's holding it. I can close the public addresses while I sort that out. That won't take back anything an app has already read.

The audit log tells me when a tool ran, which account used it and whether it worked. It leaves out the note body, but it does record file names and search terms. Think about the last thing you searched for. Yeah, I'm keeping that log private too. 😅

## Back on the Mac

The PC checks for changes every minute and syncs the Brain folder through a private Git repo. My Mac already syncs my vault once an hour. If I'm impatient I can run `vault sync`.

![The PC syncs with private Git every minute and my Mac syncs hourly or on demand.](/assets/images/brain-server/sync.svg)
*The two machines run on different clocks. A save on the PC can take a while to show up on the Mac.*

Say I settle on a model on Sunday. I ask Claude on my phone to save the decision. On my Mac I review the inbox note, then update the original Hermes note with the new model. Once that change syncs back to the PC, I can ask Gemini or ChatGPT on Monday, “Which model am I using for Hermes?”

If I only save the weekend experiment and leave the old setup note as is, I've just given three very smart assistants two conflicting answers. 😅

And if I decide to switch AI tools again next week (let's be honest, I probably will), I get to keep the folder. 🧠
