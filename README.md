# Adrien Beyk’s AWESOME SKILLS

**Skills to Complete Large Projects without AI Slop or Drift from Original Requirements**<br>
For **Claude Code** and **Codex**

I got tired of typing the same instructions while building [Viventium AI](https://www.viventium.ai/). So I turned them into six skills.

**[Download all six skills](https://github.com/adrienbeyk/awesome-skills/raw/refs/heads/main/downloads/awesome-skills.zip)** · [Which skill should I use?](#which-skill-do-i-use) · [How I use them](https://medium.com/@adrienbeyk/i-had-to-correct-my-ai-938-times-but-now-i-use-these-six-skills-d184d54db906)

![Six keys labeled with the commands for Claude Code](images/six-skills.png)

## Install

From your project folder, run this with Node.js 22.20 or newer. Choose the skills you want.

```sh
npx skills add adrienbeyk/awesome-skills
```

Or [download the ZIP](https://github.com/adrienbeyk/awesome-skills/raw/refs/heads/main/downloads/awesome-skills.zip) and unzip it. Copy each skill folder you want into `~/.claude/skills/` for Claude Code or `~/.agents/skills/` for Codex. Keep the files inside each folder together.

Start a new chat. Type <kbd>/align</kbd> in **Claude Code** or <kbd>$align</kbd> in **Codex**, then add your request. The same prefixes work for all six skills.

## Which skill do I use?

### I’m starting a new task

[**align**](https://github.com/adrienbeyk/align) saves my request word for word, keeps the agent’s plan separate and checks the finished work against my request. [Download ZIP](https://github.com/adrienbeyk/awesome-skills/raw/refs/heads/main/downloads/align.zip)

> /align Speed up search. Run the same queries before and after. Show me if any results disappear.

### I’m picking up a project after a few months

[**01-build-context**](https://github.com/adrienbeyk/01-build-context) pulls my exact words from the chats and files I give it. It puts the dates, sources and corrections in one private file so I can see where I changed my mind. [Download ZIP](https://github.com/adrienbeyk/awesome-skills/raw/refs/heads/main/downloads/01-build-context.zip)

> /01-build-context Find every decision I made about what the background agent should receive. Which one still applies?

### The agent says it’s done

[**02-context-alignment**](https://github.com/adrienbeyk/02-context-alignment) checks the actual work against that file. It shows me what passed, what failed and what it couldn’t verify. I can read the findings before I ask for changes. [Download ZIP](https://github.com/adrienbeyk/awesome-skills/raw/refs/heads/main/downloads/02-context-alignment.zip)

> /02-context-alignment Run a task. Put my original message next to what the background agent received. Show me every difference.

### Someone has already solved this

[**raci**](https://github.com/adrienbeyk/raci) stands for Research, Analyze, Check, Improve. It studies how others solved the problem, checks where their approach breaks, then builds and tests a version for my project. [Download ZIP](https://github.com/adrienbeyk/awesome-skills/raw/refs/heads/main/downloads/raci.zip)

> /raci How do Hermes Agent and OpenClaw search memory? Try the best fit here. Measure search time and check for missing results.

### I want a second opinion

[**review-loop**](https://github.com/adrienbeyk/review-loop) gives a separate reviewer my request and the work. The first agent checks each finding, fixes confirmed issues when I’ve asked for fixes and tests again. [Download ZIP](https://github.com/adrienbeyk/awesome-skills/raw/refs/heads/main/downloads/review-loop.zip)

> /review-loop Have a fresh agent look for a way search could get faster by quietly skipping files. Report only.

### Several agents are working on the same release

[**aligned-intervals**](https://github.com/adrienbeyk/aligned-intervals) keeps one plan with an owner for each task. At each check, it counts what passed, what’s still open and what broke again. Recurring checks need a scheduler and permission to run the agents. [Download ZIP](https://github.com/adrienbeyk/awesome-skills/raw/refs/heads/main/downloads/aligned-intervals.zip)

> /aligned-intervals Split search and indexing between two agents. Every 30 minutes, run the same searches and reopen anything that fails.

Only give agents and reviewers access to material they need. Keep any saved conversations out of shared folders and repositories.

---

[Adrien Beyk](https://adrienbeyk.substack.com/) · [Viventium AI](https://www.viventium.ai/)
