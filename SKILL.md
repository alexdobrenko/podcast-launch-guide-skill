---
name: podcast-launch-guide
description: Build a launch guide for your podcast episode. A single web page that gives a guest's network, or your own audience, a dead-simple menu of ways to help amplify a new episode in the first hours and days after it drops. Fires on - "make a launch guide for my podcast", "podcast launch guide", "help my guest amplify my episode", "how do people share my new episode", "build an amplify page for my podcast", "episode launch page", "how do I tell people to share my episode", "create a guest amplify page". Produces a self-contained, mobile-friendly HTML page built on a proven real example that ships with this skill.
---

# podcast-launch-guide

Build a podcast episode launch guide. One page, self-contained, mobile-first. A guest (or your own audience) opens it, immediately understands what's live and when, and can act on it in under a minute.

The design and structure come from a real system used on a live podcast. A sanitized working example ships with this skill at `example/launch-guide.html`. A companion doc at `example/why-it-works.md` explains the reasoning behind each section.

---

## Before you build anything

Read `example/launch-guide.html` and `example/why-it-works.md` first. The example is a complete, annotated template. Each of the 7 sections has an HTML comment explaining why it exists. Read those comments. They'll shape every decision you make when adapting it.

---

## Interview the student first

Ask these questions one at a time in a warm, conversational way. Don't dump them all at once. Wait for each answer before moving on.

**1. What's your podcast?**
Name, format (solo, interview, co-hosted), what it's about. One sentence is fine.

**2. What episode is this guide for?**
Is it for a specific guest episode (name the guest), or a general "how to support the show" page for your audience? If it's a specific episode, who's the guest and what's the episode about in one sentence?

**3. Who is this page FOR?**
The guest's network (they'll share it with their followers), your own audience or superfans, or both? This determines the framing of the whole page.

**4. What are your handles?**
Ask for all the platforms they're active on and the handle for each. If it's an interview, ask for the guest's handles too. Instagram, TikTok, YouTube, LinkedIn, X - whatever applies.

**5. Where do your assets live?**
Episode link, clips, cover art - is there a shared folder (Google Drive, Dropbox, Notion)? If nothing is organized yet, tell them: one shared folder is the move. Everything in one link kills the friction.

**6. Do you cut clips?**
If yes - how many, and over what time window after launch? (e.g. "3 clips over 10 days") This shapes the clips section. If no clips, that section drops entirely.

**7. Launch date and timing.**
When does the episode drop? What day of the week? Any clips already scheduled with dates?

---

## Build their version

Once you have all seven answers, adapt `example/launch-guide.html` to their podcast. Here's how each section maps:

**Hero** - swap in their podcast name, host name, guest name (if applicable), guest's org or role, and launch date.

**Overview** - write a warm 2-3 sentence intro addressed to whoever this page is for (guest team, superfans, etc.). Include the launch week at a glance table.

**Assets** - link to their shared folder if they have one. If they don't, output a placeholder and note that they should set one up before sharing the guide.

**The Episode** - swap in their actual share links once live, or use the "live at launch" placeholder style from the example.

**Launch Day** - list the specific posts the helper should go amplify. Use the host's actual platform handles. Keep the early-hours framing - it's the most important section.

**Clips** - if they cut clips, list them with dates and a one-line "why it lands" for each. If no clips, remove this section entirely rather than leave it blank or placeholder-heavy.

**Ways to help** - keep the "pick one, or do them all" card grid. Adapt the forwarding copy to match their podcast's audience (e.g. "someone who cares about [guest's world]").

**Handles** - list show handles and guest handles with exact @s and platform links. Keep the "exact handles remove friction" principle - if you have to go look up someone's @, you lose a third of the people who would have shared.

For a solo podcast or audience-facing guide (not a guest's network), reframe the copy. Instead of "here's how to help amplify [Guest]'s episode," the framing is "here's how to help spread this one" - toward your existing audience or superfans. The structure is the same; the voice shifts from "thank you for coming on" to "you know me, here's what you can do."

---

## Quality bar

Match the example. That means:

- Dark theme with yellow accents (#F5D000), Inter font, mobile-first
- All 7 sections present (or explicitly dropped with a reason, like "no clips")
- Section labels, dividers between sections, the `fade-up` observer
- The amplify table in the Launch Day section with real platform names
- The ways-to-help card grid with numbered cards
- The tag group blocks with exact handles
- A help/questions section at the bottom

One page, no separate files needed. All CSS inline. Opens from `file://` with no server.

---

## Deploying it

Don't pick a deploy method for the student. Offer them options and let them choose:

- For an instant shareable URL, the `/here-now` or `/publish` skill can push the file to the web in one command.
- For a permanent home alongside other C4C work, deploy to Cloudflare Pages like their other projects.

Explain the tradeoff briefly: `/here-now`/`/publish` is fastest and needs no config; Cloudflare Pages gives them a stable URL they own. Let them pick.

---

## Make it reusable (offer, don't force)

Once the guide is built and they're happy with it, offer to save it as their own template:

"Want me to save this as `launch-guide-template.html` so your next episode is a quick swap of names and dates rather than a full rebuild?"

If yes, create a template version where the guest-specific content is replaced with clear `[GUEST NAME]`, `[EPISODE DATE]`, `[CLIP 1 TITLE]` markers. They can update it in 10 minutes per episode.

---

## A few things to watch

- **No clips = no clips section.** Don't leave an empty or placeholder-filled clips table. Drop the section.
- **Solo podcast = reframe, don't reshape.** The page structure works for any format. Just change the voice from "here's how to help our guest's community" to "here's how to help spread this episode."
- **Raw URLs in the guide itself are fine** while building; just make sure the final delivered HTML uses actual `<a href>` tags for anything the user will click.
- **One file, self-contained.** No external CSS files, no JS imports other than the Google Fonts link. The guide has to work when someone opens it cold on their phone or forwards it as a file.
