---
name: voice-compliance-check
description: "Checks a LinkedIn draft for two things only before it goes to Compliance review: anything that could identify a client, and anything that breaks the Regulation page. Flags only; it does not rewrite. Use when the owner asks to check one of their drafts on the content board, or says check this, check my drafts, compliance check, or is this OK to send to review."
---

# Compliance Check

A last check before the owner moves a draft to the Compliance review column. It checks two things only:
anything that could identify a client, and anything that breaks the Regulation page. It
does not check voice, banned words, pillars or style. It flags problems and suggests a fix
for each. It does not rewrite the post, and it does not replace the reviewer.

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
- **Read only.** This skill flags; it never changes a card. If the owner wants a flag
  fixed, the other skills in this plugin make the change.
- **If the owner pastes a draft instead,** check what they pasted.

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
- **Regulation:** the compliance rules every line is checked against.
- **Writing rules, Names section only:** the clients and people who must never be named.
  Use nothing else from the Writing rules page in this check.

## What to flag

Check every line, including any alternate hooks or slide copy on the card.

1. **Clients.** Any client, prospect or member of their family who is named, or who could
   be recognized from the details given. Look past names to combinations: employer, town,
   job title, life event, date and dollar amount together can identify someone. Include
   anyone in the Names section of the Writing rules.
2. **Regulation.** Anything the Regulation page does not allow.

Flag nothing else.

## Output

For each flag: quote the line, say which rule it breaks in one plain sentence, and suggest
a fix the owner can accept or ignore. List client flags first, then Regulation flags. If nothing is
flagged, say so in one line.

End every run with one line: this check does not replace the firm's compliance reviewer.
When the owner is happy with the draft, they move the card to Compliance review.

## Hard rules

- **Flag, do not rewrite.** Suggested fixes are suggestions. The owner decides.
- **Never clear a client flag** because the owner says the client is fine with it. Clients
  are never named or identified.
- **Never post, schedule or send anything.**
