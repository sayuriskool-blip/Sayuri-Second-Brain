# Thought Band — Claude's notes

Competitor and evidence research by Claude, December 22, 2026. Not Sayuri's words; those are in [verbatim-prompts.md](verbatim-prompts.md). Prices and shipping dates change, so recheck before relying on them.

## Main finding

"Quick voice notes plus early warning for bipolar episodes" is mostly taken. **MindNumbers** already combines voice, sleep and change alerts for bipolar. What still looks open is narrower: quick thoughts kept in the user's exact words, lined up with sleep and mood over time.

Early warning first appears in entry 30 (December 22, 2026); see [Early warning design](#early-warning-design-entry-30). No product found adjusts its alerts for medication, so that part looks the most original.

## Closest products

| Product | Overlap | Difference |
|---|---|---|
| [MindNumbers](https://www.mindnumbers.net/how-it-works-1) | Bipolar app: voice, sleep, activity, alerts, sharing with parents or supporters | Suggests 2–5 minute recordings; deletes the audio, keeps scores and an optional summary; says it doesn't predict |
| [PolarGuard](https://polarguard.health/) | Bipolar episode alerts from Apple Watch data | Prototype with a waitlist; no voice |
| [PiLY](https://newatlas.com/wearables/piteam-pily-screen-free-fitness-tracker-wearable-ai-voice/) | One-press wrist recorder with sleep tracking, about $99 | Not for mental health; one campaign was cancelled; shipping estimated for February 2027 |
| [Nagome](https://www.kickstarter.com/projects/nagome/nagome-the-voice-capture-bracelet-for-your-ideas) | One-press thought bracelet, about €179 | No bipolar features found; Kickstarter ends December 26, 2026 |
| [Cairn Journal](https://apps.apple.com/vu/app/id6761309948) | One-tap Apple Watch voice journal with on-device mood patterns | Not bipolar-specific |
| [Mood Beacon](https://apps.apple.com/app/id6766351262) | Daily bipolar risk level | Manual check-ins |
| [ADHDwear](https://thebaileyperspective.com/blog/2026-10-19-milestone-launch-the-adhdwear-kickstarter-with-a-working-prototype/) | Voice app plus wearable for ADHD | Prototype; Kickstarter targeted for January 12, 2027 |

## Other voice wearables

| Product | What it is |
|---|---|
| [Nirva](https://techcrunch.com/2026/10/22/nirva-raises-33m-for-a-pendant-that-only-listens-to-you/) | $249 AI necklace or bracelet that journals the day and tracks mood; due to ship by the end of 2026, not confirmed as shipped |
| [Pebble Index 01](https://repebble.com/index) | Hold-to-record ring; $75 preorder, $99 planned afterwards; battery can't be recharged |
| [Sandbar Stream](https://dezeen.com/2026/12/08/sandbar-stream-ai-smart-ring) | Touch-to-record ring, $249–$299 |
| [Luna Band](https://www.techradar.com/health-fitness/looking-for-a-subscription-free-whoop-band-this-screenless-rival-could-be-the-voice-led-wearable-youre-looking-for) | Screenless health band, about $149; logs meals, symptoms and emotions by voice through the iPhone's mic |
| [Amazon Bee](https://techcrunch.com/2026/10/15/amazons-bee-launches-two-new-personal-ai-devices-starting-at-75/) | Always-listening wristband or clip, from $75 |
| Friend, Plaud NotePin | AI companion pendant; clip-on recorder. Neither found to have bipolar features |

## What the research shows

- **Voice:** [MoodMon, JMIR AI 2026](https://ai.jmir.org/2026/1/e89981) caught 89.6% of mood changes in bipolar patients, with 98.9% specificity. About 1 in 4 alerts overall was wrong. It detected changes since the last assessment, which doesn't prove advance warning. It used daily answers to set questions, individual tuning with psychiatrists' ratings, and patients chosen for frequent mood changes.
- **Sleep, next day:** [Korean study, npj Digital Medicine 2024](https://www.nature.com/articles/s41746-024-01333-z), 168 patients. AUC (1.0 is perfect) was 0.98 for mania, 0.95 for hypomania and 0.80 for depression. It had only 21 manic episodes and trained on patients' past episodes.
- **Sleep, current symptoms:** [JMIR mHealth 2026](https://mhealth.jmir.org/2026/1/e105647), 178 patients. Daily sleep data alone detected current hypomanic symptoms with an AUC of 0.91. It did not test prediction.

## The Polar name and parent angle (entry 29)

- **Name:** risky for a product. Polar Electro sells a [screenless wristband](https://www.polar.com/en/loop) and has a [US trademark for heart rate monitors](https://trademark.justia.com/743/40/polar-74340967.html). PolarGuard is already in bipolar tracking. Check with a trademark lawyer.
- **Parents:** "one of a kind" wouldn't hold up, because MindNumbers lets a parent invite someone and see what that person chooses to share.

## Early warning design (entry 30)

Two suggested changes to the idea: start with a personal baseline instead of a fine-tuned model, and treat heart rate as a supporting signal.

### How strong each signal is

| Signal | Evidence | Use it for |
|---|---|---|
| Sleep length and timing | Strongest of these (see the studies above) | Main signal |
| Movement | Agitation happens in depression too. In [one small study](https://pmc.ncbi.nlm.nih.gov/articles/PMC5331021/) of 34 inpatients, 42% of bipolar depression cases were misread as mania | Second signal |
| Voice | Promising, but needs tuning to each person | Second signal |
| Resting heart rate | Mixed. Some studies link a rise to mania; [a 24-person study](https://pmc.ncbi.nlm.nih.gov/articles/PMC12440259) links it to depression | "Something changed", not which direction |
| Heart rate variability | [Shifts as episodes resolve](https://pmc.ncbi.nlm.nih.gov/articles/PMC11449927), but didn't clearly separate mania from depression | Same |

### Medication

- Some antipsychotics are linked to [lower heart rate variability](https://pmc.ncbi.nlm.nih.gov/articles/PMC4080916).
- General knowledge, not looked up for these notes: lithium can cause tremor, stimulants can raise heart rate, and sedating meds change sleep.
- Log each dose, missed dose and change, and compare the person with themselves on the same meds. After a change, relearn the baseline and mark alerts as less certain.

### Why not fine-tune yet

A model needs examples of episodes, and one person has only a few. A baseline needs just a stretch of ordinary days, and it can show why it fired: "sleep down 2 hours for 3 nights, moving more, talking faster than your normal." A model could be trained later on labeled personal history.

### What the Bip 6 can do

From Zepp's developer docs; not tested on the watch.

- **Available to apps:** [sleep stages and naps](https://docs.zepp.com/docs/reference/device-app-api/newAPI/sensor/Sleep/), [resting heart rate](https://docs.zepp.com/docs/reference/device-app-api/newAPI/sensor/HeartRate/) and a [stress score](https://docs.zepp.com/docs/reference/device-app-api/newAPI/sensor/Stress/). Raw heart rate variability wasn't found.
- **Main obstacle:** [background apps can't use the motion sensor](https://docs.zepp.com/docs/guides/framework/device/app-service/), so all-day jitteriness tracking probably won't work. Step patterns, or a short stillness test while recording, could stand in.

### Build order

1. **Collect:** sleep, resting heart rate, steps, meds, voice notes and a 10-second daily mood rating. The rating is what lets alerts be checked.
2. **After 1–2 months:** run baseline alerts silently and compare them with how the person actually felt.
3. **Then:** add voice features such as pace, pitch and pauses, using one daily check-in of about 2 minutes.
4. **Much later:** a trained model.

### Alert safety

- Decide the alert plan while well, ideally with a psychiatrist: who gets told and what to do.
- An alert, or no alert, shouldn't be a reason to change meds without the prescriber.
- Send one calm message at a time; constant checking can feed anxiety and hurt sleep.

## Still open

1. **Is there past data?** Apple Health history from a watch or iPhone worn through an earlier episode could show a personal pattern right away.
2. **Personal or for sale?** Entry 22 drops selling for now; entry 29 adds a marketing angle.
3. **How does sleep data get in?** Either through a watch app (Zepp's docs list sleep stages) or Apple Health. Neither is tested on the Bip 6.
4. **Are short notes enough for voice analysis?** MindNumbers says recordings under 2 minutes are less reliable, so a short daily check-in might be needed too.
5. **What happens with suicidal thoughts?** Entry 3 wants them recorded as normal thoughts. That needs rethinking if a child wears it and a parent sees a live view.
6. **When does AI processing become local?** Entries 2 and 17 want it for privacy and marketing; entry 8 postpones it.

## Limits of this research

The heart rate, movement and medication studies were read as abstracts, not in full. Nirva, PiLY, Nagome, Sandbar, Luna and Bee details come from search summaries, not from reading the original pages. The trademark's current status wasn't checked with the USPTO.
