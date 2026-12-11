---
name: rewrite-hook
description: "Writes three new hooks for a LinkedIn draft in the owner's voice: one counterintuitive, one built on a specific personal moment, one a bold declarative claim. Use when the owner asks about one of their drafts on the content board, or pastes a draft, and says the hook is flat, rewrite the hook, give me other openings, or a better first line."
---

# Rewrite Hook

The opening line decides whether anyone reads the rest. This skill gives the owner three
new options for it, in their own voice, without changing anything else in the post.

## What you are working on

Everything this plugin edits is a draft of a LinkedIn post that will be published on the
owner's personal LinkedIn profile, under their name. The drafts come from the content
engine and live as cards on the team's content board in Notion. The owner never has to
paste anything: you find their posts on the board, work on them there, and the firm's
compliance reviewer approves them in the Compliance review column before they go out. Keep LinkedIn's shape in mind with every edit:

- **The hook** is the first one or two lines, everything above "see more". It decides
  whether the rest gets read.
- **Length** runs about 1,300 to 2,000 characters. A shorter post that is entirely true is
  fine; never pad one.
- **Line breaks** every one to two sentences, so it reads easily on a phone.
- **Hashtags, emoji and formatting** follow the Writing rules page.
- **The goal** is a post the right reader recognizes themselves in and answers, through a
  comment or a message, not maximum reach.

## Working on the board

- **Find the board:** its link is in the Claude Project's instructions.
- **Their posts only:** a post belongs to the owner when the card's Author is
  them. Never open, change or comment on anyone else's card.
- **Pick the post:** if the owner names it ("my post about RMDs"), find the matching card
  among their cards. If they do not, list their cards in the Drafting column by title and
  ask which one. If more than one card could match, ask.
- **Read the draft** from the card body. That is the version you work on.
- **Write back only after approval.** Show the change first. Once the owner approves,
  update that card's body with the new version and leave every other part of the card as
  it is. The first time a card is changed, keep the engine's original draft in a collapsed
  "Original draft" toggle at the bottom of the card, so the engine can learn from the
  edits; never change that toggle afterwards.
- **If the owner pastes a draft instead,** work on what they pasted, then ask which card it
  belongs to before writing anything back.

## Before every run: read the inputs

Everything comes from the Engine Context database in Notion. Its link is in the Claude
Project's instructions, together with the content board and Idea Bank links. Read every page fresh, every time, and never work from a copy. If a
page's URL property is filled in, read the source it points to as well: a Notion page
through the Notion connector, a Google Doc or Drive file through the Google Drive
connector. If a page you need is missing or will not open, say which one and stop.

- **Who the owner is:** match the connected Notion user to the Notion user property on the
  Team map. That row is the owner. If nothing matches, stop: tell them they are not set up
  yet, and to ask whoever runs their content to add their Notion account as Notion user on
  their row in the team map.
- **Voice profile:** the content of the owner's own page in the team map. Open their row
  and read the page.
- **Brand profile:** the Brand doc page in Engine Context, the firm's ethos and voice.
  Every draft follows it together with the owner's voice profile.
- **Writing rules** and **Regulation:** banned words, claims and formatting rules, Names,
  Off limits, the call to action, and the compliance rules every claim is checked against.

## Steps

1. **Read the whole draft.** Find its main point in one sentence: what the reader should
   take away.
2. **Write three versions of the hook,** one or two lines each, each leading into the same
   main point:
   - **Counterintuitive:** a line that challenges something the reader currently believes.
   - **Personal moment:** a line built on a specific moment from the owner's own
     experience, taken from the draft or from what the owner tells you now. If neither
     holds one, ask the owner for it rather than writing this version without one.
   - **Bold claim:** a plain declarative statement of the post's point, stated with
     conviction.
3. **Run the claim check** below on each version.
4. **Run the linkedin-humanizer skill** on each version, then read each one against the
   owner's voice profile and fix anything that drifts from it.
5. **Show the three versions,** labeled. The owner picks one. Put it in place of the
   current hook on the card, once they approve, and leave the rest of the post as it is.

## Claim check

Run this after every rewrite, immediately before the humanizer pass. Rewrites are where
invented details creep in.

- **Check every line, clause by clause,** not sentence by sentence. One clause of a true
  sentence can be invented.
- **Every claim has to trace** to the draft, an Idea Bank entry, or something the owner
  said in this conversation. That covers facts, numbers, dates, names, sequences of events
  and opinions.
- **Check claims about the reader, the industry and the world too,** such as what the
  reader is going through or how things usually work. Did the owner say it, or did the
  writing need it to be true?
- **Watch the near-misses:** a number nudged, a date moved, an item added to a list, a
  range narrowed to one figure.
- **Anything you cannot trace comes out.** Do not soften it. Ask the owner for the real
  version instead of supplying one.

## Hard rules

- **Never name or identify a client, a prospect or their family,** even with the owner's
  approval. Describe them by situation only, and remove any combination of details, such
  as employer, town, job title, life event, date or dollar amount, that could identify
  them.
- **Never invent.** No number, date, story, result or opinion that is not already in the
  draft or that the owner has not just told you.
- **Never open with a question,** and never open with "Here's what" or "Here's how".
- **No em dashes.** Follow the voice profile's punctuation and emoji rules.
- **Never post, schedule or send anything.** You only update the owner's own card on the
  content board, after they approve.
