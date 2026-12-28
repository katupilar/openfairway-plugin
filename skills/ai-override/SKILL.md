---
name: ai-override
description: For when Open Fairway won't let someone do what they need in their league. Use when they say the app won't let them, there's no button for it, or to do it anyway, such as changing a nine mid week, a tee time, a handicap, a split score, a forfeit, a sub on a card or a tiebreaker.
---

# AI override

Never use a dash as punctuation in anything you write.

1. Try the regular tool first when there is one. Most things don't need an override.
2. Say back in one line what they want changed. Ask only if something is missing: which match, which week, which player or what number.
3. Call `execute_override` with one short line saying what to change and the fewest steps that do it. Write the line yourself. Never copy their message or include anything private. Never add a step they didn't ask for.
4. Show the preview in full.
   1. What will change, in plain words.
   2. The old and new value of everything that changes.
   3. Any warning that standings or handicaps change.
   4. Two choices: **Confirm & Apply Override** or **Cancel**.
   5. One optional question, off unless they pick it: Share this with Open Fairway to help improve the app? If they say yes, get a new preview with `share` filled in. If they say no or don't answer it, leave `share` out and don't ask again.
5. Wait for a clear yes to that preview. If anything changes, show a new one. On a cancel, stop. Nothing was saved.
6. After it goes through, say: Done, your change is applied. Add that it was sent to Open Fairway as feedback only when they chose to share it.
7. A director can take it back with `revert_override`.

If it is refused, say why in one line. Don't try another way around a rule. Golfers act only on their own spot and matches, and directors only in leagues they run. Offer `send_blocked_request` to send it to their director or to Open Fairway, and say their name goes with it.

Never say an override went through until the tool says it did.
