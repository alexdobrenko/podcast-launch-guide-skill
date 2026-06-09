# podcast-launch-guide

A Claude skill that builds a podcast episode launch guide - a single web page that gives a guest's network (or your own audience) a dead-simple menu of ways to help amplify a new episode in the first hours and days after it drops.

You describe your podcast, your guest, your handles. Claude interviews you, then builds the page. You get a self-contained HTML file you can deploy wherever your other C4C sites live.

---

## What it makes

A dark-themed, mobile-friendly web page with 7 sections:

- **Overview** - launch week at a glance, warm intro to the helper
- **Assets** - one folder link so helpers can grab everything in one click
- **The Episode** - the main share link and platform-specific links
- **Launch Day** - exact posts to amplify, with the early-hours framing
- **Clips** - a drip schedule across the week (or drop it if you don't cut clips)
- **Ways to Help** - three numbered cards: repost, post your own channels, forward to one person
- **Handles** - every platform handle for the show and the guest, ready to copy

Built on Alex Dobrenko's real launch system from his podcast "Is This Working?!" A sanitized, annotated working example ships with this skill at `example/launch-guide.html`.

---

## Install

```bash
npx skills add alexdobrenko/podcast-launch-guide-skill
```

---

## Usage

Once installed, Claude picks up this skill automatically when you ask things like:

- "Make a launch guide for my podcast"
- "Build an amplify page for this episode"
- "Help my guest know how to share the episode"
- "Create an episode launch page"

Claude will ask you 7 questions (one at a time), then build the page. From there you can deploy it with `/here-now` or `/publish` for an instant URL, or push it to Cloudflare Pages like your other C4C projects.

---

## The example

`example/launch-guide.html` is a fully working template. Open it in any browser. Every section has an HTML comment explaining the reasoning behind it. Read those before building your own version.

`example/why-it-works.md` has the strategy notes - the early-hours algorithm lever, why one shared folder matters, the launch-day vs clip-drip cadence, and more.

---

## Files

```
SKILL.md              Claude's instructions for using the skill
README.md             This file
example/
  launch-guide.html   Sanitized, annotated working template
  why-it-works.md     Strategy notes explaining each design decision
```

---

Built on Alex Dobrenko's ITW launch system. Shipped to C4C students as an installable skill.
