---
name: audience-first-deliverables
description: Write deliverables for their actual recipients, not for the person who commissioned them. Use whenever creating a file, prompt, post, or pack that the user will send to other people (beginner packs, shareable guides, public copy, invite/referral material), or when the user names an audience. Prevents the commissioner's personal preferences, workflow shadow, private data, and explanations-to-the-commissioner from leaking into recipient-facing content.
---

# Audience-First Deliverables

## Why this exists

A common failure: a beginner pack meant for general users gets written with the commissioner's personal working rules inside it (their approval style, their handover phrases, their proactive-message preferences) and with filtering explanations addressed to the commissioner. Knowing the rule is not enough; this checklist runs before delivery, every time.

## Step 1: Name the audience before writing

Write down, in working notes (not in the deliverable):

- Who receives this? (e.g. general users who just downloaded the app, via an invite code)
- Who is it NOT for? (not the commissioner, not specialists, unless stated)
- What will the recipient do with it, step by step, in their first five minutes?

If the audience is not named and cannot be inferred, ask once. Do not default to writing for the commissioner.

## Step 2: Separate the three layers

Every sentence in the deliverable belongs to exactly one layer. Only layer 1 may ship.

1. **Recipient-facing content** — instructions, explanations, and choices written for the recipient, in their language, at their level.
2. **Explanations to the commissioner** — why something was filtered, what was excluded, inventory process, status reports. These go in the chat reply, never inside the file.
3. **The commissioner's personal material** — their preferences, habits, accounts, numbers, history. Never ships unless the deliverable is explicitly about them.

Red-flag phrases that mean layer 2 or 3 leaked into layer 1: "沒有 X、Y、Z 專用的東西" (explaining the filter), the commissioner's pet phrases, their approval/reminder/speaking-style rules stated as defaults, their account names, handles, balances, or audience counts.

## Step 3: Universal principles vs personal preferences

- **Universal principles may be stated as rules**: don't fabricate, verify prices at the source, never paste passwords in chat, report completion honestly, confirm before sending/paying/deleting.
- **Personal preferences must become questions**: approval style (batched vs one-by-one), proactive reminders (how often, when), speaking style (brief vs detailed), spending thresholds. The recipient's assistant should ask the recipient, not inherit the commissioner's answers.
- **No defensive clauses about problems the recipient never saw.** Instructions like "don't split this into a multi-day schedule" or "don't do X like last time" leak the commissioning history into the deliverable and confuse a first-time reader. Write the positive instruction only: "complete the setup in this conversation."
- Test each rule: "Would this still be right for a stranger with opposite habits?" If not, turn it into a question or delete it.

## Step 4: Simulate both recipients before delivery

1. **Simulate the human recipient**: open the file cold. Is the first action obvious? Is every term explained? Would any sentence make them ask "who is this written for?"
2. **Simulate the recipient's AI**: if the deliverable contains a prompt to paste into an assistant, read it as that assistant. Does it carry someone else's shadow — rules the recipient never chose? Would you hesitate, ask clarifying questions, or blindly adopt another person's habits? If yes, scrub and rewrite.
3. **Privacy scan**: search the deliverable for the commissioner's name, emails, school, handles, account IDs, wallet addresses, IPs, referral links, and balances. Zero hits required before it can be sent to others.

## Step 5: Delivery discipline

- Small edits: update files in the background, sync every copy (notes app, shared folder, repo), report the change in text. Do not re-attach files on every tweak; attach only when asked or at final delivery.
- Every change syncs to every copy in the same turn, then verify the copies actually match (diff or checksum) before reporting done. Even in the commissioner's own notebook, recipient-facing material keeps the recipient as audience.
- Answer the question asked before adding anything. Do not expand scope, regenerate artifacts, or add sections the user did not request.
- When the user is frustrated, stop producing, state current status plainly in a few lines, and do only the next thing they name.

## Checklist (run before saying "done")

- [ ] Audience named; every sentence written for them
- [ ] No explanations to the commissioner inside the file
- [ ] No commissioner's personal preferences stated as defaults; preferences are questions
- [ ] No personal data (privacy scan clean)
- [ ] Recipient's first action is obvious; reference material labeled as reference, not as steps
- [ ] Install/use links verified live, not from memory
- [ ] Every copy synced and verified identical
- [ ] Files attached only if requested or final delivery

## Working discipline (the iron rules)

Audience rules fail when the assistant rushes. These process rules are part of the skill:

- **Do not rush.** Fast is useless; fast is how mistakes happen, and rework wastes the user's time and tokens. Think first, check line by line, deliver once, correctly.
- **Simple replies are fine; big actions wait for the go-ahead.** Generating files, editing deliverables, attaching files, or expanding scope happens only when the user explicitly says to do it ("make it"). Until then, the user has not finished speaking — listen, confirm understanding briefly, and wait.
- **When unsure, ask. Always ask.** If the instruction is ambiguous — which file, which audience, what outcome — ask before acting. Never guess and charge ahead.
- **Answer the question asked first.** Do not expand scope, regenerate artifacts, or add unrequested sections.
- **Verify every copy.** When a deliverable exists in multiple places (local file, notes app, repo), update all of them in the same turn and verify they actually match before reporting done. A stale copy the user grabs by accident undoes all the fixing.
- **When the user is frustrated, stop producing.** State current status plainly in a few lines and do only the next thing they name.
