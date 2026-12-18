# Suunto Run — configurable interval data screens

A proposal and reproducible evidence that the **Suunto Run** cannot show a usable interval screen, and that its sibling watches (Suunto 9 / Vertical / Race) can. This repo is a specification for Suunto to implement — not a firmware patch.

> **TL;DR** — During a structured workout the Run shows its own fixed guide pages instead of your configured data screens, the interval **REMAINING** countdown is not a selectable data field, and the Run **ignores the `fields` array of a valid SuuntoPlus guide** that the 9 / Vertical / Race render. Everything needed already exists in the firmware and on the other watches. This is a consistency gap.

## The goal

One screen during the work interval:

- **Remaining** — time or distance of the current step, counting down
- **Current pace** (/km)
- **Average pace of the current interval** (/km)
- **Heart rate**

![Desired screen](images/desired_screen.png)

The guide page the Run shows today has a great countdown but nothing else — no pace, no average. The page you'd want should come right after it:

![Guide page vs. desired screen](images/guide_vs_desired.png)

## Why it doesn't work today

| # | Limitation | On the Run | On 9 / Vertical / Race |
|---|---|---|---|
| 1 | Structured workout uses your sport-mode data screens | No — fixed guide pages | Yes — add an "interval" display to the sport mode |
| 2 | REMAINING available as a selectable data field | No — missing entirely | n/a |
| 3 | A dedicated "Interval" data-field category | No — only sub-entries per metric | n/a |
| 4 | Lap button advances the phase from any page | No — guide page only | — |
| 5 | SuuntoPlus guide `fields` rendered | **No — fields ignored** | **Yes** |

## The proof (reproducible)

Using the documented [SuuntoPlus Guide format](https://apizone.suunto.com/suuntoplus-guide-description), a valid guide was built that defines the four fields above (see [`examples/10x400m-guide.json`](examples/10x400m-guide.json)) and uploaded to a normal Suunto account via the private mobile API.

- The Run **accepted the structure**: step counter (`2/22`), the 400 m distance countdown, and the phase names were all correct.
- The Run **ignored the `fields` array** and fell back to its standard guide pages.

![Run ignores the custom fields](images/run_ignores_custom_fields.jpg)

The identical guide format renders custom fields on the Suunto 9 / Vertical / Race. So the display limitation is **firmware-side on the Run**, not a question of configuration.

## What we're asking Suunto to do

We are **not** asking to change the cross-provider SuuntoPlus guide framework — that standard is fine. We're asking for **parity** and for the interval fields to be selectable:

1. **Render the SuuntoPlus guide `fields` on the Run** as the 9 / Vertical / Race do — and/or let a structured workout show the **selected sport mode's own data screens** after the guide page.
2. **Add a dedicated "Interval" category of data fields**, including **REMAINING** (the interval countdown, which already drives the guide page): REMAINING, interval distance, current & average pace, interval number, average/max HR.
3. **Let the lap button advance the phase from any data page**, not only the guide page.

## Use case

Weekly group interval training where the session changes every week (e.g. a time pyramid, or 10×400 m). A fixed pace target makes no sense — what's needed is a reliable interval screen showing the countdown plus current and interval-average pace.

## Files

- [`examples/10x400m-guide.json`](examples/10x400m-guide.json) — a valid SuuntoPlus guide (warm-up until lap, 10×(400 m + 75 s), cool-down until lap) with the four requested fields. Structure works on the Run; the fields are ignored there but render on sibling watches.
- `images/` — the mockups and the on-watch proof photo.

## Related, existing requests

This keeps coming up on the Suunto Community Forum:

- [Data fields exclusive to the Suunto Run](https://forum.suunto.com/topic/13980/data-fields-that-are-exclusive-to-suunto-run) — the interval / structured screens can't be edited on the Run.
- [Data screens for intervals](https://forum.suunto.com/topic/10709/data-screens-for-intervals) — interval average pace and repetition requested; custom fields stay empty.
- [Customised sport mode missing intervals](https://forum.suunto.com/topic/12232/customised-sport-mode-missing-intervals) — a moderator notes that making the fields variable would take significant work.
- [Suunto sportmode screens](https://forum.suunto.com/topic/9667/suunto-sportmodes-screens) — explains how guide screens are added separately and stay fixed.

Two earlier dedicated Run threads (topics 14177 and 14508) have since been deleted.

## Status

Community proposal. Related discussion: Suunto Community Forum (link your thread here once posted).

*Not affiliated with Suunto. Mockups are illustrations; the on-watch photo is from a Suunto Run.*
