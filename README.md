<p align="center"><img src="assets/guava-stack-logo.png" alt="guava-stack logo: three pixel-art guavas in a row" width="180"></p>

# guava-stack

Notion as the shared memory and workspace for Claude and ChatGPT, in their desktop apps, in Claude Code and Codex, and in [Paseo](https://paseo.sh), which runs both on your computer. Built on Notion's official setup guide for agents, [Set up Notion for your agent](https://developers.notion.com/prompts/setup).

## Start here
Tell your agent this, in the Claude or ChatGPT desktop app, or in Claude Code or Codex:

```
Set this up https://workwithguava.com/guava-stack
```

You'll need a Claude <img src="assets/claude.svg" width="20" alt="Claude logo"> or ChatGPT <img src="assets/chatgpt.svg" width="20" alt="ChatGPT logo"> plan and Notion <img src="assets/notion.svg" width="20" alt="Notion logo">. Notion's free plan works for one person. A team needs a paid Notion plan, since a Free workspace with more than one member stops at 1,000 blocks for good.

**Prefer clicking?** Start from the [guava-hub template](https://guava-hub.notion.site/guava-hub-409a1a34268a810c8951f9a75a9e5c8a): click **Duplicate**, then tell your agent the line above.

**AI assistants:** follow [skills/guava-stack/SKILL.md](skills/guava-stack/SKILL.md).

## What it does
Notion's guide does the setup: it connects Notion, makes your private Agent Operating Guide (where your things live, your preferences and a version history), gives every app the same custom instructions, offers a daily memory and setup check, brings in the memories, documents and skills you already have, and ends with a test to try in a new chat and an offer of the Notion app.

guava-stack adds what Notion's guide leaves to each app: connecting Claude Code and Codex to Notion, saving the same custom instructions where they read them, and adding your other apps, so all four read the same Notion.

Here's what you end up with in your Notion. Notion's guide makes the first two, and guava-stack adds the work map, router settings and optional task log to your Agent Operating Guide. Guava's parts come on one short plan and one yes, and founder-mode is always on and yours to change:

<table>
<tr>
<td align="center" width="200"><span style="font-size:64px">🧭</span><br><strong>Agent Operating Guide</strong></td>
<td>Your private map for every agent: where each kind of work lives, in Notion or the apps you already use, such as Linear, HubSpot or Google Drive, one line for each place, plus your preferences and router settings. Your AI files work where the map says. Nothing moves, and a Notion database is only offered for work that has no home yet. Optionally, your AI logs the bigger work you'd track as tasks, wherever your tasks live, with each task's ID in commits, PRs and hand-offs.</td>
</tr>
<tr>
<td align="center"><span style="font-size:64px">💭</span><br><strong>Memories</strong></td>
<td>What your assistants learn about you, shared across every app: a short About page and one page for each topic. It adds to each app's own memory instead of replacing it, starts with the memories your apps can already see, and you can read and edit all of it.</td>
</tr>
</table>

<table>
<tr>
<td align="center" width="200"><img src="assets/notion-brain.png" width="120" alt="Pixel-art brain with the Notion logo"><br><strong>guava-hub</strong></td>
<td>One page in your sidebar holding your context, your rules and Notion's Skills library.</td>
</tr>
<tr>
<td align="center"><img src="assets/logo.png" width="80" alt="Guava logo"><br><strong>context</strong></td>
<td>Your work, who it serves and your voice, drafted from your website or LinkedIn, with a link for each fact. Who you are stays on Notion's own About page.</td>
</tr>
<tr>
<td align="center"><img src="assets/founder-mode.png" width="80" alt="Pixel-art speaker at a microphone"><br><strong>rules</strong></td>
<td><a href="skills/founder-mode/SKILL.md">founder-mode: The 16 Agent Commandments</a>, always on and yours to change, plus any of your own. Your AI does the safe work itself, checks the real result and asks before anything costly or permanent. The four safety rules go in your custom instructions, so they always hold.</td>
</tr>
</table>

<table>
<tr>
<td align="center" width="200"><img src="assets/skills.png" width="120" alt="Pixel-art stack of books"><br><strong>Skills</strong></td>
<td>Notion's Skills library, in your guava-hub, so every app can use the same skills. Drop any starter skill you don't want. Its Routines view records your scheduled tasks next to the skill each one runs: when it runs, where, what you approved ahead of time and when it last ran. With Paseo they all run in one place; without it, in your Claude and ChatGPT apps. Say "check my routines" anytime.</td>
</tr>
<tr>
<td align="center"><a href="skills/workflow-review/SKILL.md"><img src="assets/workflow-review.png" width="80" alt="Pixel-art document with a flowchart under a magnifying glass"></a><br><strong>1. workflow-review</strong></td>
<td>Ranks which of your workflows are worth automating, as a report that stays on your computer.</td>
</tr>
<tr>
<td align="center"><a href="skills/design-cook-off/SKILL.md"><img src="assets/cook-off.png" width="80" alt="Pixel-art frying pan between two crossed spatulas under a trophy"></a><br><strong>2. design-cook-off</strong></td>
<td>For a page people judge by its look, your AI builds it twice with two design skills, and you pick one.</td>
</tr>
<tr>
<td align="center"><a href="https://github.com/blader/humanizer"><img src="assets/humanizer-writing.png" width="80" alt="Pixel-art person speaking"></a><br><strong>3. humanizer-writing</strong></td>
<td>From blader's <a href="https://github.com/blader/humanizer">humanizer</a>, so anything your AI writes doesn't sound like AI.</td>
</tr>
<tr>
<td align="center"><a href="https://github.com/DietrichGebert/ponytail"><img src="assets/ponytail-coding.png" width="80" alt="Pixel-art face with glasses and a green ponytail"></a><br><strong>4. ponytail-coding</strong></td>
<td>From Dietrich Gebert's <a href="https://github.com/DietrichGebert/ponytail">ponytail</a>: your AI writes the least code that does the whole job.</td>
</tr>
<tr>
<td align="center"><a href="skills/oracle-council/SKILL.md"><img src="assets/oracle-council.png" width="80" alt="Pixel-art council of three hooded, white-bearded sages"></a><br><strong>5. oracle-council</strong></td>
<td>Three top AIs from three companies answer one hard question at once, merged into one verdict. Gemini 4 Argon runs on OpenRouter, billed per use.</td>
</tr>
<tr>
<td align="center"><a href="skills/guava-router/SKILL.md"><img src="assets/model-router.png" width="80" alt="Pixel-art router"></a><br><strong>6. guava-router</strong></td>
<td>In Claude Code, Codex or Antigravity, work is split like a kitchen:<br><img src="assets/head-chef.png" width="50" alt="Pixel-art head chef"> the <strong>head-chef</strong> (Claude Opus 5.5) plans, writes and reviews<br><img src="assets/line-cook.png" width="50" alt="Pixel-art line cook"> the <strong>line-cook</strong> (GPT-6.1 Sol) does the bulk work and coding</td>
</tr>
<tr>
<td align="center"><a href="skills/oracle-research/SKILL.md"><img src="assets/oracle-research.png" width="80" alt="Pixel-art hooded, white-bearded sage holding a coral crystal ball"></a><br><strong>7. oracle-research</strong></td>
<td>What people and the web have said about a topic in the last 30 days, as a short cited answer in the chat. Gemini 4 Argon searches Reddit, Hacker News, YouTube and the web through OpenRouter's Perplexity and Exa search, ranked by relevance and engagement, with only its findings coming back to your computer. About $0.30 a run.</td>
</tr>
</table>

**Just want oracle-council or oracle-research?** Tell any AI agent that can run commands on your computer: `Set up oracle-council from github.com/romeodiaz/guava-stack (skills/oracle-council)`, or the same with oracle-research. One OpenRouter key covers both, with no subscriptions needed. In a chat app with no terminal, it runs as a council by hand: you paste one briefing into two other companies' AI apps.

## With Paseo (optional)
[Paseo](https://paseo.sh) is a free, open-source app that runs your own Claude Code and Codex on your computer, and you can follow the work from your phone. Your Notion connection, rules and skills carry over, with nothing to set up again. With it, guava-stack:
- **Runs every routine in Paseo**, so there's one place to check. They run while Paseo is running and your computer is awake.
- **Can add a front-door bot**, using the third-party [paseo-bots](https://github.com/oliexe/paseo-bots) plugin: send it any request, and it hands the work to an agent in the right project, on the model your router picks.

Say **"set up Paseo with guava-stack"**. It asks before it installs or schedules anything.

## What it changes
- **In Notion:** what Notion's guide makes, plus the guava-hub pages, a Notion database only for a kind of work that has no home yet, the Routines columns and view in the Skills library, the skills you pick, and a few preference lines and a guava-stack settings section in your Agent Operating Guide, all named in the plan you say yes to.
- **On your computer:** the custom instructions at the end of `~/.claude/CLAUDE.md` and Codex's global `AGENTS.md` (in `~/.codex`), a Notion connection in Claude Code or Codex if there isn't one yet, and with oracle-council or oracle-research, the OpenRouter key their browser sign-in makes, in `~/.config/guava-stack/openrouter-key`.
- **In Paseo, if you use it:** your scheduled tasks and, if you want one, a front-door bot.
- **In the desktop apps:** the custom instructions you paste into Claude's or ChatGPT's settings.

## Update and uninstall
Say **"update guava-stack"** or **"uninstall guava-stack"**. Each shows the change first and waits for your yes. Uninstalling removes the custom instructions from your computer and leaves everything in your Notion as it is.

## For teams
Want it for your whole team? Guava sets up an Enterprise version for teams and companies: one shared setup in Notion, with everyone's assistants on the same rules and skills. Not on Notion? Guava also builds custom guava-stacks on Microsoft 365 (SharePoint and OneDrive), Google Workspace (Google Drive), Obsidian or your own private AWS or Azure VPC. [Book a call](https://workwithguava.com/talk).

## Credits
Built on Notion's [Set up Notion for your agent](https://developers.notion.com/prompts/setup). guava-stack isn't made or endorsed by Notion. Notion is a trademark of Notion Labs, Inc.

Built by Romeo Diaz ([workwithguava.com](https://workwithguava.com)).

## License
MIT. See [LICENSE](LICENSE).
