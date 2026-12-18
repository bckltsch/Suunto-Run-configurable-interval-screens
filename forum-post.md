# Suunto Run: please render structured-workout data fields (the Run ignores guide fields that the 9 / Vertical / Race honor)

**Watch:** Suunto Run · **Topic:** interval / structured-workout data screens

## Summary

On the Suunto Run you cannot get a useful interval screen. During a structured workout you can see the countdown on one page and the current pace on another, but you cannot get **remaining + current pace + interval-average pace + heart rate together**, and the interval **REMAINING** countdown is not even a selectable data field. I tested this end to end: the Run **ignores the SuuntoPlus guide `fields` definition** that the Suunto 9 / Vertical / Race render.

## What I want to see during the work interval (one screen)

- **Remaining** — time or distance of the current step, counting down
- **Current pace** (/km)
- **Average pace of the current interval** (/km)
- **Heart rate**

> *(attach: `desired_screen.png`)*

## Why it does not work today

1. **The Run shows its own fixed guide pages, not my sport-mode screens.** During a structured workout it switches to a built-in page set (with TSS, interval averages, etc.) that I never configured. On the **Vertical and Race** you add an "interval" display to your sport mode and your own screens appear during the guide — the **Run does not offer this**.

2. **REMAINING is not a selectable data field, and there is no "Interval" category.** In the data-field list, interval metrics appear only as sub-entries under each metric ("Current interval: duration", etc.). There is no "remaining" field and no grouped Interval section.

3. **I built a valid custom SuuntoPlus guide and the Run ignored its fields.** Using the documented guide format, I defined exactly the four fields above and uploaded the guide to my account. The Run accepted the **structure** (step counter "2/22", the 400 m distance countdown, the phase names — all correct) but **threw away the `fields` array** and fell back to its standard guide pages. The very same guide format renders custom fields on the 9 / Vertical / Race.

> *(attach: `run_ignores_custom_fields.jpg` and `guide_vs_desired.png`)*

## What I'm asking Suunto to do

I am **not** asking you to change the cross-provider SuuntoPlus guide framework — that standard is fine. I'm asking for **parity** with your other watches and for the interval fields to be selectable:

1. **Render the SuuntoPlus guide `fields` on the Run** as the 9 / Vertical / Race do — and/or let a structured workout show the **selected sport mode's own data screens** after the guide page.
2. **Add a dedicated "Interval" category of data fields**, including **REMAINING** (the interval countdown, which already drives the guide page). Gather: REMAINING, interval distance, current & average pace, interval number, average/max HR.
3. **Let the lap button advance the phase from any data page**, not only the guide page.

Everything needed already exists in your firmware and on your other watches. This is a consistency gap, not a new feature.

## Related, existing requests

This keeps coming up:

- [Data fields exclusive to the Suunto Run](https://forum.suunto.com/topic/13980/data-fields-that-are-exclusive-to-suunto-run) — the interval / structured screens can't be edited on the Run.
- [Data screens for intervals](https://forum.suunto.com/topic/10709/data-screens-for-intervals) — interval average pace and repetition requested; custom fields stay empty.
- [Customised sport mode missing intervals](https://forum.suunto.com/topic/12232/customised-sport-mode-missing-intervals) — a moderator notes that making the fields variable would take significant work.
- [Suunto sportmode screens](https://forum.suunto.com/topic/9667/suunto-sportmodes-screens) — explains how guide screens are added separately and stay fixed.

*(Two earlier dedicated Run threads on this, topics 14177 and 14508, have since been deleted.)*

If you'd like this too, please **vote** and drop a one-line comment about how you run intervals. Thanks!
