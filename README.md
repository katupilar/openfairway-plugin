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
| ai-override | Golfers and directors | "The app won't let me do this. Do it anyway." |
| weekly-routines | Everyone | "What do I schedule to get the brief every Monday?" |

## What it can and can't do

You can only do what your Open Fairway account can do. A golfer acts on their own spot and matches. A director acts only in leagues they run. Course staff see only their own course. Anything that changes something is shown to you first and waits for your yes. Two things don't ask a second time, because asking is the yes: saying you're playing, and automatic booking.

Emails go only to golfers with an account, people already on the list of a league or tournament you run, or one person you name for a tournament invite. League and tournament emails say which league or tournament they are from. Golfers with an account can turn them off by subject, and Open Fairway then skips them. No tool takes a list of email addresses or phone numbers.

Open Fairway takes no payment. Bets, side games and anything about golfers under 18 stay in the app.

## What it runs

The plugin is written instructions and one connection, to https://openfairway.app/api/mcp, which you sign in to yourself. It has no scripts, hooks or packages. It doesn't install anything else, change settings, or create scheduled tasks. The weekly routines skill only gives you words to copy. No information goes from the plugin to any other service.

## What Open Fairway keeps

Nothing you write is sent to Open Fairway for product improvement, analytics, marketing or model training unless you choose to share it. That choice is off by default and is made each time. It exists in one place: when an override does something the app can't, you can choose to send that request to Open Fairway as feedback, or ask for a refused request to be sent.

To do the job, an override keeps one short line saying what to change, with the old and new values, in your league's log so a director can see it and undo it. If a golfer asks for something only a director can do, that line is in the log too. For each tool call Open Fairway records the tool name, the course, the time and how it ended, not what you typed. Staff at a golf course see how many people asked for their times and when, never who asked.

## License

The files in this plugin are under the MIT License, in `LICENSE`. Open Fairway itself is a separate service with its own terms at https://openfairway.app/terms.
