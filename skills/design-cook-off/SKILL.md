---
name: design-cook-off
description: Before building a page people judge by its look (landing page, marketing site, offer page, portfolio, new app screen), builds two designs to pick from. Also on "cook-off". Not for emails or docs.
---

# Design cook-off

AI-built pages look alike: a centered headline, a small label above it, three icon cards, a soft purple gradient. Two design skills fix this in different ways. **impeccable** ([pbakaus/impeccable](https://github.com/pbakaus/impeccable)) works like a design director with a rule book: it builds from what the product is, bans the common AI tells, and its engine checks the result against 61 detector rules. **taste-skill** ([leonxlnx/taste-skill](https://github.com/leonxlnx/taste-skill), installed as `design-taste-frontend`) works like an art director with a library: a script deals researched directions from 247 gallery sites, and the run picks one and screenshots its way to a finished page. This skill runs both on the same brief at once and shows the owner both.

## When it's worth it

Each run costs two head-chef runs, so use it only where a designed look changes the result.

- **Use:** a page someone outside the business sees and judges by its look first: landing pages, offer and pricing pages, marketing sites, one-pagers, portfolios, hero sections, event or launch pages. Also new app screens (dashboards, settings, inboxes) when the look matters to a client. This is where plain AI output is most generic and both skills help most.
- **Skip:** writing (emails, posts, Notion pages, docs), slides, charts (use a chart skill), reports built from a fixed template such as the workflow review, and small edits inside a page that already has its own design. There the design is already decided, and the skills add little beyond plain Claude.
- If unsure, ask the owner in one line: "This is a page people will judge by its look. Want two designed versions to pick from? It takes about 20 minutes."

## Needs

- A command-line tool on a computer, the one setup connected for the owner's plan: Claude Code or Codex (including the Claude app's Code tab and the ChatGPT app's Codex tab set to Local, which run the same tools). With the router, use the head-chef's tool. When the head-chef runs in Antigravity, which neither skill is set up for here, use the reviewer's model if it runs in Claude Code or Codex, or else the line-cook's, for both builds. The design skills run programs, so a regular chat or a cloud session can't run them.
- Both skills installed for that tool, straight from their GitHub repos: copy impeccable's `.claude/skills/impeccable` folder to `~/.claude/skills/impeccable` (Claude Code), or its `.agents/skills/impeccable` folder, made for Codex, to `~/.agents/skills/impeccable` (Codex), and the `skills/taste-skill` folder from taste-skill to `~/.claude/skills/design-taste-frontend`, `~/.codex/skills/design-taste-frontend` or `~/.agents/skills/design-taste-frontend` the same way. Both are third-party, so install them only after showing the owner what their skills.sh audits found (`https://skills.sh/pbakaus/impeccable/impeccable`, `https://skills.sh/leonxlnx/taste-skill/design-taste-frontend`) and getting a yes, as founder-mode says. Read both pages at install time, since the results change: as of November 2026, taste-skill fails Gen Agent Trust Hub over two sites listed in its `library/sites.json`, and the owner may want those entries taken out. Record each install as a pointer row in the Skills library (the repo, the commit, any change and the audits), as [guava-stack](https://raw.githubusercontent.com/romeodiaz/guava-stack/main/skills/guava-stack/SKILL.md)'s **Third-party skills** says. Before each cook-off, check each repo's newest commit (`git ls-remote`): if it differs from the recorded one, tell the owner in one line and run on the installed copy. Don't turn on impeccable's hooks.
- Node (taste-skill's scripts) and Chrome or Brave (both skills look at the page in a headless browser).
- Anywhere else (a regular Claude or ChatGPT chat), ask the owner to say "cook-off" in Claude Code or Codex on their computer instead (the desktop app's **Code** or **Codex** tab set to **Local**). With nothing to hand it to, say so in one line and build the page the usual way.

## 1. Write one brief

Both runs get the same brief, word for word, so the only difference is the skill. Save it as `brief.md` in a new folder, `~/Downloads/design-cook-off-<YYYY-MM-DD>-<name>/`:

- What it is, who it's for, and the one or two things they should do (with the real links).
- Every fact, number and claim the page may use, from the hub, Notion Memory or the owner. Say plainly what doesn't exist yet (logos, testimonials, photos), and that nothing may be invented.
- The voice from the context page.
- What to deliver: one self-contained `index.html` unless the project says otherwise, the widths it must work at (1440px and 390px), and any brand assets to use.
- "Don't ask questions: this brief is complete." Ask the owner anything missing before the runs, not during them.

## 2. Run both at once

Re-read the head-chef's model line in the Agent Operating Guide's guava-stack settings first. Start two agents in the same step (subagents, or two background `claude -p` or `codex exec` runs), each on the head-chef's model and effort (the model **Needs** names when the head-chef runs in Antigravity; without the router, this session's model), each writing only to its own subfolder (`impeccable/` and `taste/`):

- **A:** "Use the impeccable skill for new work. Build the page in brief.md." Its engine downloads on first run from the project's GitHub releases and checks its checksum. Don't use its `live` mode.
- **B:** "Use the design-taste-frontend skill and follow its run. Build the page in brief.md." It may use the photos its library deals. Don't run its `assets.mjs` image search unless the owner asked for found imagery: it pulls search results from public archives into the run.

Tell each agent to answer its skill's own questions from the brief, to use no other design skill, and to finish only after looking at the page at both widths and fixing what it sees. impeccable starts a reviewer of its own near the end, and the review can reach you instead of A: if A says it's waiting on a reviewer that already reported to you, send A the review.

## 3. Check facts and links

Check each page for mistakes only, never for looks:

- Every fact matches the brief, with nothing invented: no numbers, quotes, clients, logos or people that the brief doesn't hold. Numbers a run worked out itself, such as a price after a credit, count as new claims: list them for the owner.
- Links go where the brief says, and the page opens with no console errors at 1440px and 390px.
- Fix a wrong fact or a broken link in place and say what you fixed. If a page doesn't open at all, rerun that side.

## 4. Show the owner both files

Which one looks better is the owner's call alone. Don't compare, describe, score or rank the two pages, don't run either skill's checker against the other's page, and don't recommend one. Open both in the owner's browser (or send both files), labeled **A · impeccable** and **B · taste-skill**, with any facts from step 3 for them to confirm, and ask: "Which one do you want to build on?"

## 5. Build on the pick

Keep improving the page they pick with the skill that made it, as they ask: impeccable's commands (such as polish, bolder, quieter or typeset), or another taste-skill run on that page. Leave the other file as it is.

## 6. Note the pick

When the owner picks, save one line to Notion Memory, under a **Design cook-off** memory (update it, don't add a new one): the date, the kind of page and which skill they picked, plus their reason if they gave one.
