---
name: setup-companion
description: "First-time setup for the LinkedIn companion. Works out which team member the owner is, builds their voice profile on their own team map page, then checks the Idea Bank and the content board and tells them what comes next. Use when the owner says set up my LinkedIn companion, set me up, first-time setup, or is using the companion for the first time."
---

# Set Up My LinkedIn Companion

The first thing a team member runs. It makes sure the companion knows who they are and
how they sound, then tells them when to come back.

## Before every run: read the inputs

Everything comes from the Engine Context database in Notion. The Claude Project's
instructions hold five links, and setup checks all five before anything else:

- **Engine Context database** (may be labeled "Context database")
- **Content board** (may be labeled "Content tracker")
- **Idea Bank**
- **Raw material database**
- **Content folder** in Google Drive

Open each one. If any link is missing from the Project instructions, or will not open,
list every one that is missing or will not open in one message, tell them to copy the
links from the setup page they were given into the Project instructions, and stop. A
Content folder that will not open usually means Google Drive is not connected, so say
that too.

Read every page fresh, every time, and never work from a copy.

## Steps

1. **Work out who they are.** Match the connected Notion user to the Notion user property on
   the Team map. That row is the owner. If nothing matches, stop: tell them they are not
   set up yet, and to ask whoever runs their content to add their Notion account as Notion user
   on their row in the team map. Greet them by their first name.
2. **Build their voice profile.** Open their own page in the team map.
   - **Empty, or no voice profile on it:** build it now. Run the voice-profile-builder skill, which asks for
     writing they did themselves and fills the Brand voice profile template.
     Show the finished profile, and write it to their page once they approve.
   - **Already has a voice profile:** say so in one line and ask whether it still sounds
     like them. If they want changes, update it the same way. If not, move on.
3. **Check the Idea Bank.** Count their entries: entries whose Author is them,
   that are not Used Ideas and not Done.
4. **Check the board.** Count their cards in the Drafting column.
5. **Tell them what comes next,** in two or three lines:
   - **No ideas in the Idea Bank and no drafts:** setup is done. Tell them their first
     drafts will be ready once the engine has ideas to work from, and to come back and
     say "show me my LinkedIn drafts" once a batch of drafts is ready. If they want to
     help fill the Idea Bank in the meantime, they can say "give me post ideas" or "find me inspiration," or send in something they already have by saying "send this in."
   - **Ideas, but no drafts yet:** setup is done. Tell them to come back and say "show
     me my LinkedIn drafts" once a batch of drafts is ready.
   - **Drafts are ready:** setup is done. Tell them to say "show me my LinkedIn drafts"
     to start on them now.

Keep every message short enough to read on a phone. Do not explain how the system works
unless they ask.

## Hard rules

- **The only writes are their voice profile and their Sites I read,** on their own team
  map page and row, after they approve them. Never change a card, an Idea Bank entry, or anyone else's page.
- Never name or identify a client, including in the voice profile or its examples.
- **Never post, schedule or send anything.**
