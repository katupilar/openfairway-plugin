# Open Fairway Golf plugin

Golf leagues and tee times from your AI assistant, through your own Open Fairway account.

## Install

Add Open Fairway Golf from the plugin directory in Claude. The first time a skill needs your account, Claude opens Open Fairway so you can sign in and choose what it may do. You can change that or disconnect any time in Open Fairway under Me, AI assistants.

## Skills

| Skill | For | Say |
| :-- | :-- | :-- |
| league-night-brief | League golfers | "Give me tonight's league brief." |
| director-checklist | League directors | "Run my league checklist." |
| alerts-and-subs | League directors | "The clubhouse says walking only tonight." |
| tee-time-concierge | Golfers | "Find us a time Saturday." |
| pro-shop-digest | Course staff | "Give me this week's digest." |
| league-change | Golfers and directors | "Play the back nine in week 6 instead." |

## What its tools can do in your name

The Open Fairway connection has tools that send, publish, book, change and delete things in your Open Fairway account. You choose which kinds to allow when you sign in. This is every one that changes something.

**Send messages, invites and requests to other people**

* To a league you run, in the app and by email if you choose: `send_league_announcement`, `post_course_alert`, `send_score_reminder`, `do_league_to_do`, `set_league_rules`, `tell_league_about_tournament`.
* To golfers about playing: `ask_league_sub`, `request_league_sub`, `offer_to_sub`, `answer_league_sub`, `cancel_league_sub`, `start_group_round`, `change_group_round`, `answer_group_invite`, `change_booked_round`, `request_to_join_round`, `answer_join_request`, `change_head_to_head`.
* Tournament invites and replies: `invite_to_tournament`, `invite_tour_qualifiers`, `answer_tournament_invite`.
* Scorecards to the other team or the director: `submit_hole_scores`, `attest_match_scorecard`, `dispute_match_scorecard`.
* A request that couldn't be done, to your league's director, or to Open Fairway if you ask for that: `send_blocked_request`.
* From a golf course's staff, to golfers who already asked for that day: `offer_open_times`.

**Publish where other golfers can see it**

* `post_league_message` posts to everyone in a league. `post_open_round` and `update_open_round` show a round with open seats to friends or other golfers.
* Scores, results and standings show to the people in that league or tournament: `submit_tournament_scores`, `enter_bracket_result`, `decide_league_match`.

**Book and cancel**

* Tee times at connected courses: `prepare_tee_time_booking`, `confirm_tee_time_booking`, `cancel_tee_time_booking`, `join_tee_time_waitlist`.
* Automatic booking, which books later without asking again, inside the day, times and limits you gave: `book_when_times_open`, `set_weekly_repeat`, `change_weekly_tee_time`. `stop_automatic_booking` ends it.
* Lessons with your coach: `book_lesson`, `cancel_lesson`. A lesson cancelled late can still be owed to the coach.

**Delete, remove or replace**

* `remove_league_player`, `remove_league_team` and its matches, `remove_bracket`, `delete_tour`.
* `make_league_pairings` and `set_week_pairings` replace matches. `change_season_length` can remove a week. `group_tournament` replaces groups. `draw_bracket` can undo a draw. `set_tournament_status` can cancel a tournament.
* Friends, trips, goals and starred courses can be removed with the tools under Change your own account.

**Change who has access**

* `update_league_player` can make another player a director, who can then run the league, or take that away. It can also change a player's name or email.
* `join_league` and `join_bracket` add you to one. `add_league_players` and `add_bracket_golfers` add other golfers by name.

**Change leagues and tournaments you run**

* Leagues: `create_league`, `start_next_season`, `update_league`, `update_league_week`, `set_league_scoring`, `set_league_holes`, `set_league_handicap`, `take_handicap_updates`, `set_league_team`, `set_match_sub`.
* League changes with no screen in the app, from a fixed list, and undoing them: `execute_override`, `revert_override`.
* Tournaments: `create_tournament`, `make_tournament_team`, `set_tournament_holes`, `create_bracket`, `create_tour`, `update_tour`.

**Change your own account**

* `update_my_profile`, `update_usual_tee_time`, `set_notice_choices`, `change_trips`, `star_course`, `change_goals`, `change_friends`, `log_round`, `mark_notices_read`, `add_booked_time`, `set_sub_weeks`, `confirm_league_night`.

**Pay**

* No tool pays, charges or moves money. You pay the course, coach or organizer yourself. `record_entry_payment` only notes that a golfer paid the organizer.

The rest of the tools only look things up.

## What it can and can't do

You can only do what your Open Fairway account can do. A golfer acts on their own spot and matches. A director acts only in leagues they run. Course staff see only their own course. Anything that changes something is shown to you first and waits for your yes. Automatic booking shows you the day, times and limits and waits for your yes before it's set up. Two things happen as soon as you ask: saying you're playing, and stopping an automatic booking.

Emails go only to golfers with an account, people already on the list of a league or tournament you run, or one person you name for a tournament invite. League and tournament emails say which league or tournament they are from. Golfers with an account can turn them off by subject, and Open Fairway then skips them. No tool takes a list of email addresses or phone numbers.

Open Fairway takes no payment. Bets, side games and anything about golfers under 18 stay in the app.

## What it runs

The plugin is written instructions and one connection, to https://openfairway.app/api/mcp, which you sign in to yourself. It has no scripts, hooks or packages. It doesn't install anything else, change settings, or create scheduled tasks. No information goes from the plugin to any other service.

## What Open Fairway keeps

Nothing you write is sent to Open Fairway for product improvement, analytics, marketing or model training unless you choose to share it. This plugin's skills never send feedback or offer to. The Open Fairway connection can send a request as feedback only if you ask for that yourself, and it's off by default.

To do the job, a league change made this way keeps one short line saying what to change, with the old and new values, in your league's log so a director can see it and undo it. If a golfer asks for something only a director can do, that line is in the log too. For each tool call Open Fairway records the tool name, the course, the time and how it ended, not what you typed. Staff at a golf course see how many people asked for their times and when, never who asked.

## License

The files in this plugin are under the MIT License, in `LICENSE`. Open Fairway itself is a separate service with its own terms at https://openfairway.app/terms.
