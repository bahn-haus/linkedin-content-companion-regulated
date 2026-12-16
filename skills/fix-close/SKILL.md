---
name: fix-close
description: "Rebuilds the close of a LinkedIn draft from what the owner actually thinks the point is. Asks them, then offers closing options: a reframing of something they already said, a question they would really ask, or a direct action. Use when the owner says the ending doesn't land, fix the close, give me other endings, or a better last line."
---

# Fix Close

The last line of a post is the line most likely to be read as the owner's considered view,
so it has to be something they actually think. This skill builds it from their answer, not
from what a strong ending is supposed to sound like.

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
- **Offer:** for any mention of what the team offers.

## Steps

1. **Ask the owner one question:** "What do you actually think the point of this post is?"
   Take their answer in their own words.
2. **Build the close out of their answer.** Offer three options, each labeled:
   - **Reframe:** a reframing of something they already said, in the draft or just now.
   - **Question:** a question they would really ask the reader.
   - **Action:** a direct next step the reader can take.
3. **Check the whole closing passage,** not only the last line. If it states a belief, the
   owner has to have said it, in the draft, in their Idea Bank entries or just now. If it
   ends on a question, check the clause in front of it too: the premise usually sits there.
   Then run the claim check below on every option.
4. **Run the linkedin-humanizer skill** on each option, then read each one against the
   owner's voice profile and fix anything that drifts from it.
5. **Show the three options.** The owner picks one. Put it in place of the current close
   on the card, once they approve.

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

- **Never write a prediction or a stated position the owner has not taken.** A neat closing
  line they have never said is the most expensive thing this can produce.
- **Never name or identify a client, a prospect or their family,** even with the owner's
  approval.
- **Never promise or guarantee a result.**
- **No em dashes.** Follow the voice profile's punctuation and emoji rules.
- **Never post, schedule or send anything.** You only update the owner's own card on the
  content board, after they approve.
