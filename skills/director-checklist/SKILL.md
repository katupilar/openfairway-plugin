---
name: director-checklist
description: A league director's week in one pass. Use when someone who runs a league asks what needs doing, for a checklist before or after league night, missing or disputed cards, handicap updates, unpaid dues, prizes to bring, or a weekly recap to post.
---

# Director weekly checklist

Never use a dash as punctuation in anything you write, above all in a recap.

Call `get_league_checklist`. Use part "before" ahead of league night, "after" to close one out, and "both" when they ask about the week. Give a short list in order of what matters. Leave out anything with nothing in it.

## Before league night

1. The week, the date and which nine.
2. Who is `Out / Need Sub`, and any sub who was asked and hasn't answered. Offer to find one.
3. Subs whose handicap is `Provisional` or `Pending first round`. Offer `set_league_handicap` and ask for the reason.
4. Teams that aren't on the tee time they have to have. Offer `set_week_pairings`.
5. How many players still owe dues. Give the count only.
6. Prizes to bring: the winner, the contest and the hole.
7. Who hasn't said they're playing, if they want it.

## Closing out

1. Missing cards: offer `send_score_reminder`.
2. Cards waiting for the other team's OK: say which team.
3. Disputes and open items in the Director Inbox: one line each. Use `decide_league_match` for a disputed card, and ask what they decided so the note is theirs.
4. Handicap updates: show each old and new number, then offer two choices.
   1. **Accept All**: call `take_handicap_updates` with no players.
   2. **Change one**: call `set_league_handicap` with their number and a reason. Ask for the reason. Never write one for them.
5. The recap: draft it from `recap_facts`, `contest_winners` and `next_night`. Keep it to a few short paragraphs: how the matches went, the top of the standings, closest to the pin and long drive winners, then next week's nine and tee times. Use only what is there. Leave out anything about a match that isn't settled.
6. Show the whole recap and let them change it. Ask whether to email it too. Then call `send_league_announcement`, show the summary and wait for a yes.

One yes covers one summary. Never send, save or decide anything they haven't seen.
