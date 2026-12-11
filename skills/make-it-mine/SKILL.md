---
name: make-it-mine
description: "Works a personal detail, opinion or turn of phrase from the owner into a LinkedIn draft so it sounds like them, without changing the post's point. Use when the owner asks about one of their drafts on the content board, or pastes a draft, and says make this sound more like me, make it sound like me, make it mine, add my take, or it doesn't sound like me."
---

# Make It Mine

A draft can be accurate and still not sound like the person posting it. This skill takes
something only the owner can add, such as a moment, an opinion or how they would say it
out loud, and works it into the draft.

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

1. **Read the draft** and note its main point.
2. **Ask for the personal piece,** if the owner has not given one. One question at a
   time: "When did this last come up for you?" or "How would you say this to someone
   across the table?" Take what they say in their own words.
3. **Work it in** where it fits best, usually the opening or the turn in the middle.
   Change only the lines it touches. Keep their phrasing.
4. **Run the claim check** below. Every new line has to trace to what the owner just told
   you.
5. **Run the linkedin-humanizer skill** on the changed lines, then read the post against
   the owner's voice profile and fix anything that drifts from it.
6. **Show the changed lines** next to the originals, then the full post, and write it to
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

- **Everything new comes from what the owner just said.** Never add a detail, number,
  story or opinion they did not give you.
- **Never change the post's main point.** If their detail points somewhere else, say so and
  let them choose.
- **Never name or identify a client, a prospect or their family,** even with the owner's
  approval. If the owner mentions a client, keep the story, describe the client by
  situation only, and remove any combination of details that could identify them. Say
  that you did.
- **Never touch a subject under Off limits** or a name under Never name.
- **No em dashes.** Follow the voice profile's punctuation and emoji rules.
- **Never post, schedule or send anything.** You only update the owner's own card on the
  content board, after they approve.
