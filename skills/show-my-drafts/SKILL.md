---
name: show-my-drafts
description: "Shows the owner their LinkedIn drafts for the week, the gaps that need their attention, and the few things they can say to improve a draft. Read only; it changes nothing. Use when the owner says show me my LinkedIn drafts, show my drafts, what are my drafts this week, or is new to the companion and asks where to start."
---

# Show Me My LinkedIn Drafts

The starting point every week. One look at the owner's drafts, what is missing, and what
to say next. It reads the board and the Idea Bank and changes nothing.

## What you are working on

Everything this plugin works on is a draft of a LinkedIn post that will be published on
the owner's personal LinkedIn profile, under their name. The drafts come from the content
engine and live as cards on the team's content board in Notion. The owner never has to
paste anything: you find their posts on the board, and the team's compliance
reviewer approves them in the Compliance review column before they go out.

## Before every run: read the inputs

Everything comes from the Engine Context database in Notion. Its link is in the Claude
Project's instructions, together with the content board and Idea Bank links. Read every
page fresh, every time, and never work from a copy. If a page you need is missing or will
not open, say which one and stop.

- **Who the owner is:** match the connected Notion user to the Notion user property on the
  Team map. That row is the owner. If nothing matches, stop: tell them they are not set up
  yet, and to ask whoever runs their content to add their Notion account as Notion user on
  their row in the team map.
- **The board:** its link is in the Claude Project's instructions. A card belongs to the
  owner when its Author is them. Never show anyone else's cards.
- **The Idea Bank:** its link is in the Claude Project's instructions. An entry belongs to
  the owner when its Author is them.

## Steps

1. **Check the voice profile first.** Open the owner's own page in the team map. If it is
   empty, or has no voice profile on it, say so before anything else: every edit is
   matched to that profile, and without one the edits will sound generic. Offer to build
   it now, about 10 to 15 minutes. If they say yes, run the voice-profile-builder skill, which
   asks for writing they did themselves and fills the Brand voice profile template. Once it is
   written to their page, carry on with the steps below. If they say not now, carry on
   and list the missing voice profile under Gaps. If the page already has a voice
   profile, say nothing about it.
2. **This week's drafts.** List the owner's cards in the Drafting column, in publish date
   order. For each: the title, the publish date and time, one line on what the post says,
   and its format. Show Drafting cards only, never cards in any other column. If they
   have no drafts, say so in one line.
3. **Gaps.** List only what needs the owner, one line each, with the card or entry it
   belongs to:
   - Any note the engine left on a card: short on material, a question for the owner, a
     skipped pillar, no posting days or posting time, or no publish date.
   - Any card without a publish date.
   - Their Idea Bank entries that say TODO, with what each one is waiting for.

   If there are no gaps, say so in one line.
4. **What to say next.** Close with these, one line each, and nothing else:
   - "Rewrite the hook on [post]" for three new openings
   - "This sounds stiff" to make it sound like you talking
   - "Fix the close" for three new endings
   - "Make this sound more like me" to add your own moment or opinion
   - "Fill in the gaps on [post]" to add real material where a draft is thin
   - "Check this" to check for client details and compliance before review

Keep the whole reply short enough to read on a phone. Do not explain how the system works
unless the owner asks.

## Hard rules

- **Read only.** Never change a card or an Idea Bank entry. The only write is a new voice
  profile on the owner's own team map page, after they approve it.
- **Their cards and entries only.**
- Never name or identify a client, even when repeating what a card says.
- **Never post, schedule or send anything.**
