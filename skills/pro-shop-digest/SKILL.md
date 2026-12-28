---
name: pro-shop-digest
description: A short weekly summary for a golf course's own staff. Use when a course manager or head pro asks how their week went, how much demand there was for tee times, which hours go unsold, or how many golfers league nights brought in.
---

# Pro shop demand digest

Never use a dash as punctuation in anything you write.

1. Call `get_course_digest`. It covers the last seven full days at their own course and changes nothing.
2. Write a summary they can read in under a minute.
   1. **Demand**: searches by assistants, requests that named the course, and the hours most asked for.
   2. **Gaps**: the days and hours that usually go unsold, and requests that found nothing. If there isn't enough history yet, say that and stop there.
   3. **Bookings**: confirmed through Open Fairway, and for how many golfers.
   4. **League nights**: nights, golfers, spots a sub filled, and players who said in the app they were out. Those are calls the shop didn't have to take.
3. End with one thing worth doing, only when the numbers point to it. If gaps and demand line up, offer `get_tee_sheet_outlook` and then `offer_open_times`.

Use only the numbers given. Never compare the course with another one, name or guess at a golfer, or turn small counts into percentages. If a week was quiet, say it was quiet.
