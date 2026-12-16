---
name: tighten
description: "Shortens and simplifies a LinkedIn draft while keeping the owner's own wording and every fact. Use when the owner asks about one of their drafts on the content board, or pastes a draft, and says tighten this, make it shorter, cut this down, it's too wordy, or make it easier to read."
---

# Tighten

Makes a draft shorter and easier to read on a phone, without changing what it says or
whose voice it is in.

## What you are working on

Everything this plugin edits is a draft of a LinkedIn post that will be published on the
owner's personal LinkedIn profile, under their name. The drafts come from the content
engine and live as cards on the team's content board in Notion. The owner never has to
paste anything: you find their posts on the board, work on them there, and the team's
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
- **Brand profile:** the Brand doc page in Engine Context, the team's ethos and voice.
  Every draft follows it together with the owner's voice profile.
- **Writing rules** and **Regulation:** banned words, claims and formatting rules, Names,
  Off limits, the call to action, and the compliance rules every claim is checked against.

## Steps

1. **Read the draft** and note its main point and every fact in it: numbers, dates,
   moments, opinions.
2. **Cut filler:** throat-clearing openers, repeated points, hedges that do not change the
   meaning, and words that say the same thing twice.
3. **Split long sentences** into two. Break the post every one to two sentences so it
   reads well on a phone.
4. **Keep the owner's own words** wherever possible. Cut around their phrasing rather than
   rewriting it.
5. **Check nothing was lost.** Every fact from step 1 is still there, unchanged. If cutting
   further would lose one, stop and ask the owner which matters more. Then run the claim
   check below.
6. **Run the linkedin-humanizer skill** on the result, then read it against the owner's
   voice profile and fix anything that drifts from it.
7. **Show the tightened post** with its character count before and after, and write it to
   the card once the owner approves.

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

- **Never change the main point** or add a new one.
- **Never change a fact.** Not a number, a date, a name, or the order things happened in.
- **Never name or identify a client, a prospect or their family,** even with the owner's
  approval. If the draft does, rewrite that detail by situation only and say so.
- **No em dashes.** Follow the voice profile's punctuation and emoji rules.
- **Never post, schedule or send anything.** You only update the owner's own card on the
  content board, after they approve.
