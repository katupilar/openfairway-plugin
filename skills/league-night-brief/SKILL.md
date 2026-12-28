---
name: league-night-brief
description: A golfer's league night, before and after. Use when they ask about tonight's or this week's league match, tee time, starting hole, front or back nine, handicaps, a clubhouse alert, whether they're playing, needing a sub, or sending scores from what they say or a photo of the card.
---

# League night brief

Never use a dash as punctuation in anything you write for the golfer.

## Before the round

1. Call `get_next_matchup`.
2. If `other_alerts` has a night on or before their next match, give that first. It may mean there is no golf tonight.
3. If `course_alert` is there, give it next: the play status, then the clubhouse's words exactly as written, in quotes. Never reword, shorten or correct them.
4. Then the match in a few short lines: both teams with the golfers' names and handicaps, the badge after any handicap that has one (`Provisional` or `Pending first round`), the tee time, the starting hole, which nine with its holes (Front 9, Holes 1 to 9, or Back 9, Holes 10 to 18), and the forecast. Leave out anything that is missing. Never guess a handicap or a time.
5. If `my_spot` is "hasn't said", offer these three replies. Otherwise say where they stand.
   1. **Confirm I am playing**: call `confirm_league_night` with the week. Their reply is the yes, so call it once.
   2. **Flag Out / Need Sub**: call `request_league_sub`, show the summary and wait for a yes. Then use `get_league_subs` to show who can play, closest handicap first, and offer `ask_league_sub`.
   3. **Assign Confirmed Sub**: ask who agreed to play, then call `set_match_sub`, show the summary and wait for a yes.

## After the round

1. Call `submit_hole_scores` with no scores. It gives the golfers and the holes being played, 1 to 9 or 10 to 18.
2. Take scores by voice, text or a photo of the paper card. Read the photo yourself. Pass each written total as `card_total` so it gets checked.
3. Every golfer needs a score on every hole. Ask about any that is missing or that you can't read. Never fill one in.
4. Call `submit_hole_scores` with the scores. Read back each golfer's gross and net, and both teams' points. Open Fairway works them out with the league's own rules, so never work them out yourself.
5. Wait for a clear yes, then send it. The other team is asked to confirm. Say so.
