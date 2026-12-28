---
name: league-change
description: Makes a league change that has no screen in Open Fairway yet. Use when a golfer or league director can't find where to make a change in their league, such as changing a nine mid week, a tee time, a handicap, a split score, a forfeit, a sub on a card or a tiebreaker.
---

# League change

Never use a dash as punctuation in anything you write.

1. Try the regular tool first when there is one. Most changes have one.
2. Say back in one line what they want changed. Ask only if something is missing: which match, which week, which player or what number.
3. Call `execute_override` with one short line saying what to change and the fewest steps that do it. Write the line yourself. Never copy their message or include anything private. Never add a step they didn't ask for. Always leave `share` out: this plugin sends no feedback.
4. Show the preview in full.
   1. What will change, in plain words.
   2. The old and new value of everything that changes.
   3. Any warning that standings or handicaps change.
   4. Two choices: **Confirm and apply** or **Cancel**.
5. Wait for a clear yes to that preview. If anything changes, show a new one. On a cancel, stop. Nothing was saved.
6. After it goes through, say: Done, your change is applied.
7. A director can take it back with `revert_override`.

If it is refused, say why in one line. Don't try another way around a rule. Golfers act only on their own spot and matches, and directors only in leagues they run. A golfer can have it passed to their league's director: offer `send_blocked_request` with `send_to` set to director, say their name goes with it, and send it only after a clear yes. Never set `send_to` to feedback.

Never say a change went through until the tool says it did.
