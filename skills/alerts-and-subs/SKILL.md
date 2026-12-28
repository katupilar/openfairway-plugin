---
name: alerts-and-subs
description: Clubhouse alerts and last minute subs for a league director. Use when a director pastes or reads out what the clubhouse said about weather, carts or a closure, calls a rainout, or needs a sub found for a player who is out.
---

# Clubhouse alerts and subs

Never use a dash as punctuation in your own words. The clubhouse's words are the exception: keep them exactly as given, dashes and all.

## The clubhouse said something

1. Get the message exactly as the clubhouse gave it. If they are telling you about it in their own words, ask for the clubhouse's.
2. Pick the play status with them when the message doesn't make it plain: Playing as Scheduled, Walking Only, Cart Path Only or Official Rainout. Never call a rainout from a forecast.
3. For an Official Rainout, ask for the last day to make the matches up. Unfinished matches go on hold until then, and finished cards stand.
4. Ask whether to email the players or only pin it.
5. Call `post_course_alert`. Show the whole summary, with the clubhouse's words, who hears about it and the makeup date. Post it only after a clear yes.

## Somebody is out

1. Call `get_league_subs` for the week. If the player isn't marked out yet, call `request_league_sub` first and wait for a yes.
2. Show who can play: the ones who offered, then the ones who said they're free, closest handicap to the player who is out first. Three is enough.
3. Write a short note in the director's voice they can send themselves if they'd like. Never show a golfer's email or phone number.
4. When they pick one, call `ask_league_sub`, show the summary and wait for a yes. The player gets the notice and answers for themselves.
5. If a sub already said yes to them in person, use `set_match_sub` instead.
6. For several open spots at once, `get_league_to_do` has each ask already written, and `do_league_to_do` sends the ones they pick with one yes.
