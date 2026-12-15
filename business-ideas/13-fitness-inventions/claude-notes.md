# Fitness Inventions — Claude's notes (not Sayuri's ideas)

These are Claude's replies and research from the December 14, 2026 conversation, kept here because Sayuri asked to save "all the stuff we just talked about." They are suggestions to check, not decisions. Sayuri's own words are in [verbatim-prompts.md](verbatim-prompts.md).

## Sizing with the laser and camera
- A tiny time-of-flight distance sensor (like the ones next to phone cameras) can measure distance to the plate to within millimeters.
- Lens distortion is usually calibrated once at the factory; the distance is what turns pixels into real sizes.
- Projecting a grid of dots (the way Face ID does) gives a depth map with height and volume, and could replace the finger reference.
- The hardest problem is what's hidden in the food: oil, butter, sauce and anything under the top layer can change calories more than portion size.

## Fold-out scale and 3D scan
- Weighing is far more accurate than estimating size from a camera. Lifting each food works: the drop in the reading, matched to the video by time, gives each item's weight.
- An easier flow: put the empty plate on the scale, then add each food one at a time.
- The hardest hardware part is a scale thin enough to live in a band and strong enough to hold a plate.
- Moving the wrist slowly over the plate gives several angles for a 3D model.
- Logging effort is the main risk; a pitch could be "accurate when you want it, quick photo-only the rest of the time."

## Food density "waves"
- Ultrasound needs contact with the food. Near-infrared spectroscopy is closer to the idea: it can estimate fat, sugar and water from reflected light.
- Pocket scanners SCiO and TellSpec tried this around 2015 to 2018 and struggled with sauces and mixed dishes, since light only reads the surface. Useful only as a check on top of the 3D scan.
- Avoid claims of reading calories through the skin; Healbe GoBe was widely criticized for inaccurate numbers.

## Business ideas
- Competitive bodybuilders fit well: many already weigh food and track protein, carbs and fat, and discretion at restaurants is a real selling point.
- Restaurant dish database built from scans, mainly for places that post no nutrition info; useful to people without the band and for comparing dishes before ordering. Hundreds of scans of the same dish, checked against weigh-ins, could learn its hidden calories.
- Coach dashboard for bodybuilding coaches.
- Correct estimates against weekly weigh-ins (MacroFactor does this with typed logs; doing it with scans would be new).
- Glucose monitor (CGM) pairing.
- Sell the band near cost plus a monthly subscription, like Whoop.
- Lab-testing every restaurant isn't practical (a few hundred dollars per dish, unverified figure), but lab-testing a few hundred dishes would give true answers to check scans against and back up a "most accurate" claim.

## Tablecloth, mat or plate scale (unverified)
- SmartPlate (around 2015) was a divided plate with weight sensors and cameras; unclear whether it's still sold.
- Thin pressure mats drift and read poorly at food weights; only concept designs were found for an ultra-thin food scale.
- A rigid plate can hold a normal, accurate weight sensor, but it's a separate thing to carry, so it's less discreet than the band.

## Has it been done? (Dec 14 search; check before relying on it)
- Patent filings exist for a smartwatch with a food-imaging part and a wrist sensor that reads food with light; no product found. A 2016 paper argued for watch-based diet tracking.
- SnapCalorie uses a phone's depth sensor for portion size (not verified in depth).
- Qalzy is a countertop kitchen scale with a camera for AI logging; not portable.
- No product found combining a portable, discreet scale with a 3D scan, and none sold as a discreet food scale for bodybuilders. Pocket travel scales, compact diet scales and app-connected kitchen scales exist but look like scales. A patent search is worth doing before building.

Sources (search results from Dec 14):
- https://patents.justia.com/patent/20140347491
- https://patents.google.com/patent/US20160073886A1/en
- https://www.researchgate.net/publication/308814282_The_case_for_smartwatch-based_diet_monitoring
- https://techcrunch.com/?p=2561037
- https://www.notebookcheck.net/New-Qalzy-AI-kitchen-scale-makes-food-tracking-automatic-with-camera-calorie-logging-and-app-sync.1010973.0.html
- https://fitnessvolt.com/best-food-scales-for-macros/
