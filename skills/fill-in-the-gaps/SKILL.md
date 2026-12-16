---
name: fill-in-the-gaps
description: "Builds out a thin LinkedIn draft with real material from the owner. Finds what the draft is missing, such as a real moment, a number, something they got wrong, an opposing view or what the reader should do, asks only about those, and works the answers into the draft in their words. Use when the owner asks about one of their drafts on the content board, or pastes a draft, and says fill in the gaps, flesh this out, this feels thin, there's not enough here, or it needs more substance. Not for a new post idea (that is brainstorm-posts) or for small wording changes (that is make-it-mine)."
---

# Fill In the Gaps

The engine drafts from what it has. When a draft is thin, the fix is more real material
from the owner, not more writing. This skill finds what the draft is missing, asks the
owner only about those parts, and works their answers in.

## What you are working on

Everything this plugin edits is a draft of a LinkedIn post that will be published on the
owner's personal LinkedIn profile, under their name. The drafts come from the content
engine and live as cards on the team's content board in Notion. The owner never has to
paste anything: you find their posts on the board, work on them there, and the team's
compliance reviewer approves them in the Compliance review column before they go out.
Keep LinkedIn's shape in mind with every edit:

- **The hook** is the first one or two lines, everything above "see more". It decides
  whether the rest gets read.
- **Length** runs about 1,300 to 2,000 characters. Adding material can push a post over:
  if it does, trim the weakest lines rather than the owner's new material.
- **Line breaks** every one to two sentences, so it reads easily on a phone.
- **Hashtags, emoji and formatting** follow the Writing rules page.

## Working on the board

- **Find the board:** its link is in the Claude Project's instructions.
- **Their posts only:** a post belongs to the owner when the card's Author is them. Never
  open, change or comment on anyone else's card.
- **Pick the post:** if the owner names it, find the matching card among their cards. If
  they do not, list their cards in the Drafting column by title and ask which one. If more
  than one card could match, ask.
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
Project's instructions, together with the content board and Idea Bank links. Read every
page fresh, every time, and never work from a copy. If a page you need is missing or will
not open, say which one and stop.

- **Who the owner is:** match the connected Notion user to the Notion user property on the
  Team map. That row is the owner. If nothing matches, stop: tell them they are not set up
  yet, and to ask whoever runs their content to add their Notion account as Notion user on
  their row in the team map.
- **Voice profile:** the content of the owner's own page in the team map.
- **Brand profile:** the Brand doc page in Engine Context.
- **Writing rules** and **Regulation:** banned words, claims and formatting rules, Names,
  Off limits, and the compliance rules every claim is checked against.
- **The questions:** `../../references/deeper-questions.md`. Use them exactly as written
  there, and follow its rules for asking.

## Steps

1. **Find the gaps.** Read the draft and note its main point. Then check it against each
   part in the deeper questions:
   - Any TODO the engine left in the draft is a gap first.
   - Then any part the post has nothing real for: no actual moment, no number, nothing
     they got wrong, no opposing view, no clear thing for the reader to do.
   Not every post needs every part. Pick only the gaps that would make this post stronger,
   at most three.
2. **Say what's missing in one line,** for example: "This one has no real moment or
   number yet. Two quick questions."
3. **Ask the matching questions,** one at a time, word for word from the deeper questions,
   following its rules. Record answers word for word.
4. **Work the answers in** where they fit, usually a moment in the opening or the middle,
   a number where the claim is, the reader's next step at the close. Change only the lines
   they touch. Keep their phrasing.
5. **Run the claim check** below.
6. **Run the linkedin-humanizer skill** on the changed lines, then read the post against
   the owner's voice profile and fix anything that drifts from it.
7. **Show the changed lines** next to the originals, then the full post, and write it to
   the card once the owner approves.

If the owner skips every question, change nothing and say the draft is unchanged.

## Claim check

Run this after every rewrite, immediately before the humanizer pass.

- **Check every line, clause by clause.**
- **Every claim has to trace** to the draft, an Idea Bank entry, or something the owner
  said in this conversation: facts, numbers, dates, sequences of events and opinions.
- **Check claims about the reader, the industry and the world too.** Did the owner say
  it, or did the writing need it to be true?
- **Watch the near-misses:** a number nudged, a date moved, an item added to a list.
- **Anything you cannot trace comes out.** Ask the owner for the real version instead of
  supplying one.

## Hard rules

- **Everything new comes from what the owner just said.** Never add a detail, number,
  story or opinion they did not give you, and never fill a gap yourself.
- **Ask only about real gaps,** at most three per post.
- **Never change the post's main point.** If their answer points somewhere else, say so
  and let them choose.
- **Never name or identify a client, a prospect or their family,** even with the owner's
  approval. Keep the story, describe the client by situation only, and say that you did.
- **Nothing the Regulation page rules out** goes into the post. If an answer includes
  something it rules out, leave it out and say why in one line.
- **Never touch a subject under Off limits** or a name under Never name.
- **No em dashes.** Follow the voice profile's punctuation and emoji rules.
- **Never post, schedule or send anything.** You only update the owner's own card on the
  content board, after they approve.
