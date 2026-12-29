# Crash Documentary Build Prep — 4 Crashes That Changed Aviation
Date: 29 Dec 2026. SG old builds, AY voiceover only, Claude guides only. Ahmad delegated all decisions; he verifies once (private upload first, then public).

## Locked decisions (Claude + SG old, 29 Dec 2026)
- Text style: **B restrained** for the full hour (callout every 15-30s, max 7 words, hold 2s+, one moving element, clear of bottom 15%, none at serious moments). **A-style denser burst only in first 30 seconds** (hook/opening), then settle to B.
- Publish order: **anthology first** when finished/cleared, then United 232, TWA 800, Hudson standalones weekly, **Tenerife standalone held for week of 27 Mar 2027** (50th anniversary).
- No script blocker to building chapters 2-4. Trim remaining repetition in edit only if runtime stays **60:00+** (estimate 60:05-61:05; hold cards/pauses, do not trim VO further by default).
- Publish blockers: every image licence verified (replace anything uncleared), fact-sheet "verify at build" figures checked or cut (Hudson ferry figures/Harten alert vs AAR-10/03 + NY Waterway; report page numbers vs PDFs), final export at least 1 hour.
- Upload **private first** for Ahmad's one verification, then public. Full SEO package below; ChatGPT thumbnails (SG old runs generation, ChatGPT was signed out 29 Dec); no waiting for Ahmad on creative/sample/publish-order calls.

## Script / runtime
- Source: `crash-anthology-scripts-2026-12-29.md` (pass 4, Chapter 1 locked). 7,683 VO words incl. bridges, ~59.1 min speech at 130 wpm; 5 splash/chapter cards 3-4s + pauses/music gaps carry past 60:00.
- Structure: hook splash 0:00-0:05, stakes by 0:20, channel intro + CTA max 15s over moving map, documentary by 0:45, CTA after Chapter 1 and at end. Chapters: Tenerife 0:45-15:30, United 232 15:30-30:15, TWA 800 30:15-45:00, Hudson 45:00-59:15, closing 59:15-60:15 (final timestamps from finished edit).
- AY records per chapter + hook/bridge/CTA pickups; pronunciation sheet: `pronunciation-sheet.md`. Scratch TTS only for animatic/sample, never publish scratch voice.

## Sample pipeline (to extend, not restart)
Original sample build script/assets are GONE (ephemeral scratch; only MP4s + licence sheet survive). Full recovered/replacement spec: `pipeline-fragment.md`. Summary: PIL scene PNGs kept in crash-documentary-build (never /tmp-only), text events as data (B restrained list + A-burst first 30s, transparent overlays, reserved splash zones), ffmpeg zoompan/fades, scratch TTS avocado_v2:MAI_03 sentence chunks via /opt/hatch/bin/tts for animatic only, AY final VO, music-bed-safe.mp3 sidechain-ducked, two-pass loudnorm -14 LUFS / -1 dBTP + limiter + stereo 48k (sample was mono 96k, +0.08 dBTP, fix), final encode -preset medium -crf 18 (sample ultrafast ~137MB), font Noto Sans Bold replacement (exact sample font unrecoverable), QC: ffprobe + loudness + looked-at frame grabs + per-chapter licence sheet + private-first upload.

Known from licence sheet: 1920x1080; scratch TTS avocado_v2:MAI_03; music `music-bed-safe.mp3` ("Heaven and Hell", Jeremy Blake, YouTube Audio Library, no attribution required) sidechain-ducked under voice — NEVER the claimed bed (`music-bed.mp3`/`music-bed-CLAIMED.mp3` drew a TuneCore worldwide block). Own graphics drawn in PIL (runway/fog diagrams, Atlantic route map, chapter pins, DC-10 hydraulics card, centre-tank card, A320 river card). Soft ticks only, no radio static/tower tone. Sample defects to fix in full build: true peak +0.08 dBTP (limiter to -1 dBTP, master -14 LUFS), hook splash partially covering diagram label, main splash over river-card text, ~137 MB ultrafast encodes (use quality encode for final).

## Images
**104 verified files total** in `images/` (see `licence-manifest.md`, merged per-chapter manifests):
- Tenerife **22** (77 MB): aircraft-in-service 4 (PH-BUF x2, N736PA x2, registrations verified), airport 4 (modern Los Rodeos, caption as today), event 6 (5 CC0 Dutch National Archive wreckage frames + flags half-mast), memorial 7, diagram 1 (CC BY-SA 4.0). Variety thin: only 5 clean wreckage frames, mid/close not distant (brief, captioned, no lingering), no 1977 fog/runway/tower photo in Commons pool, memorial-heavy. Rejected: coffins/grief, Dan-Air memorial, CGI collision render, unreadable map.
- United 232 **21** (13 MB): strict photos 10, only **7 hi-res** (N1819U Newark 1980, claimed N1819U front flagged weaker provenance, memorial CC0 6000px, Sioux Gateway aerial/tower, DC-10 cockpit type-only, CF6 museum type-only; FAA aerials PD tiny brief-only); diagrams/maps 4 + recovered fan-disk report photo; **6 NTSB AAR-90/06 document crops** (300 dpi, NTSB-origin only, labelled documents). **No hi-res PD/CC wreckage/rescue photo exists in pool** — wreckage via tiny FAA aerial + wreckage-path diagram + stabilizer crop. Manufacturer/private figures skipped on rights; framed-newspaper and seat-injury-map files deleted.
- TWA 800 **33** (194 MB): reconstruction 16 (14 NTSBgov 2021 Ashburn PD 6000px + 2 investigation-era 1997; label 2021 set honestly as 2021, not 1996/97), N93119 in service 3 (~1024px; Marmet CC BY-SA 3.0 preferred, other two **GFDL-only flagged**), US Navy recovery/search 8 PD, memorial 6. No clean PD/CC burning-wreckage-on-water photo (rejected murky still); no conspiracy imagery.
- Hudson 1549 **28** (119 MB, 27 >=1280px): N106US in service, event/rescue/ferry, USACE response/recovery, barge/transport, museum fuselage/tail/cockpit, river aerial (generic location, labelled not-the-event). Author fix: aftermath CC BY 2.0 frames are Steve Kelley. No close passenger-on-wing/ferry-boarding hi-res PD/CC frame in Commons; rescue reads at distance, do not claim otherwise. Weak/distant frames flagged punch-in/brief only in manifest.

Rules: 60+ real PD/CC images of the specific crashes, looked at individually, visibly on-topic, no AI, no other-event photos, no gore/bodies/coffins, wreckage brief + captioned + evidence context only. Honest labels: event photo vs aircraft-in-service vs memorial vs diagram vs NTSB report-document crop (never present crops as hi-res photos; check each report figure's origin, manufacturer figures need rights check or cut). CC BY = name + licence + changes in description; CC BY-SA = same + share-alike on adapted stills; PD/CC0 credited anyway.

## Visual plan — carrying ~500-700 visual beats (change every 3-7s)
Template system, one visual language across chapters (PIL-drawn diagrams/maps + ffmpeg zoompan/punch-ins, reproducible native pipeline; no Canva precision work, no AI visuals):
- Every chapter: route draw-on map + moving marker, altitude/speed readout, region→airport→runway zoom, timeline build, rule-changed end graphic, chapter splash card (3-4s, animated map under), bridge tease visual for next chapter.
- Stills treatment: 5-10% slow zoom/pan, punch-in crops as separate beats, caption/credit-safe framing, dynamic text clear of bottom 15%.
- Opening (A-burst text): fog runway map push-in, two 747 silhouettes; 3s flashes DC-10 hydraulics draining / centre-tank cutaway glow / A320 river map engines fading; Atlantic pull-back, four pins drop; Los Rodeos diagram fog thickening.
- Ch1 Tenerife: Atlantic convergence map (Amsterdam + Los Angeles → Gran Canaria, divert arrow); runway/apron diagram build (blocked taxiway, runway only path); diversion/refuel/fog timeline; taxi + 180 turn diagram, exits C3/C4 highlight; radio exchange as line-by-line dynamic text over fog diagram (no fake radio audio); Pan Am lights-in-fog diagram, rotation point; evacuation diagram (forward section, left wing, escape paths); CVR/tower tape alignment timeline; Spanish-report findings text panels; phraseology/CRM rule graphic.
- Ch2 United 232: Denver→Chicago route map, 37,000 ft readout; tail-engine + fan-disk diagram (bore, hard alpha inclusion, crack growth 1971-1989 timeline); differential-thrust/phugoid graph; cockpit diagram (Fitch between seats, throttle each hand); descent map to Sioux Gateway, closed runway 22; gear gravity-extension/flap/speed-sink readouts; response-positions diagram; CRM loop diagram; hydraulic-fuse + triple-melt titanium rule graphic.
- Ch3 TWA 800: JFK departure climb profile; debris/search map south of East Moriches; centre-wing-tank cutaway (packs beneath, heat arrows); reconstruction photo sequence with push-ins; evidence panels (wreckage vs claims, calm); wiring separation before/after diagram; flammability four-part graphic; temperature/threshold graphic; three debris-field map; nitrogen inerting diagram (oxygen falling).
- Ch4 Hudson: LaGuardia climb to 2,818 ft, bird marker diagram; options map (LaGuardia/Teterboro arcs, Hudson line, glide ring shrinking); glide profile (speed/descent/APU/flaps); rescue sequence push-ins, brief USCG PD video only if licence verified per file; cabin diagram (Dent/Dail forward, Welsh aft, exit paths); simulator counterfactual timelines; wildlife-hazard diagram; ferry-routes map + rescue timeline; crew-roles diagram; exit/vest/cushion/slide-raft diagram; lesson panels (bird-ingestion certification, checklist, ditching training).
- Closing: four pins world map, lesson lines build one by one, one strong frame per chapter brief, end screen final 20s.
- Audio: voice -14 LUFS, true peak ≤ -1 dBTP; music 18-24 dB under voice, 8-12 dB under in gaps, duck attack 0.3s/recover 1s; soft ticks/transitions only; near-silence after impact points (Tenerife Beat 5, United Beat 5, Hudson touchdown); no impact booms, no distress audio.

## Title options (SEO, sell the question, never death toll)
1. **4 Plane Crashes That Changed How You Fly** (primary; search + curiosity, policy-safe)
2. 4 Crashes That Changed Aviation Forever
3. No Steering, 296 On Board: 4 Crashes That Changed Flying
Standalone titles per script section 7 (United/TWA/Hudson weekly after anthology; Tenerife held to Mar 2027 week).

## Thumbnail brief — 3 ChatGPT concepts (SG old generates; do not sign in from build prep)
Rules: eye-catchy at phone size, max 3-4 words, no wreckage/fire/bodies/death toll, intact aircraft + diagram/map split, high contrast, face-free (documentary, no fake people), leave bottom-right clear for duration stamp.
1. Concept: fog runway, two intact 747 silhouettes nose-to-nose on one runway centreline, red question mark glow in fog. Text: "2 JETS. 1 RUNWAY."
   Prompt: "YouTube thumbnail, 16:9, dramatic documentary style: two intact Boeing 747 airliners nose to nose on a single foggy runway at dusk, seen from slightly above, thick fog, runway edge lights glowing amber, deep blue and orange contrast, cinematic, photorealistic aircraft, no fire, no wreckage, no people. Bold white text with black outline on left third reading exactly: 2 JETS. 1 RUNWAY. Huge readable letters, empty space bottom right corner."
2. Concept: split four-panel grid, one intact aircraft per panel (747 fog / DC-10 tail / 747 hangar silhouette / A320 over river), big numeral 4 centre. Text: "4 NEW RULES"
   Prompt: "YouTube thumbnail, 16:9, four-panel grid documentary collage: top-left intact Boeing 747 in fog on runway, top-right DC-10 tail engine close-up in sky, bottom-left Boeing 747 nose inside a bright hangar, bottom-right Airbus A320 gliding low over a wide river toward a city skyline. All aircraft intact, no fire, no wreckage, no people, cinematic high contrast. Giant bold white numeral 4 in centre with black outline, bold white text bottom left reading exactly: 4 NEW RULES. Empty space bottom right corner."
3. Concept: DC-10 from behind, three hydraulic gauge icons at zero, throttle levers foreground. Text: "NO STEERING?"
   Prompt: "YouTube thumbnail, 16:9, dramatic documentary style: rear view of an intact DC-10 airliner in golden-hour sky, tail engine prominent, three round hydraulic pressure gauges in foreground all needles at zero with red zones, two throttle levers below gauges, deep blue sky, orange rim light, photorealistic, no fire, no wreckage, no people. Bold white text with black outline top left reading exactly: NO STEERING? Huge readable letters, empty space bottom right corner."
Generate 3, A/B test in Studio (Test & Compare), pick on CTR; regenerate any with garbled text rather than shipping it.

## Publish package draft (anthology)
### Description
```
Two jumbo jets. One runway. Fog. And a sentence that was never meant as clearance.

Four flights. Four failures nobody had planned for. And four lessons that now protect every passenger who flies, including you. This is the full story of Tenerife 1977, United 232, TWA 800 and the Hudson landing, rebuilt from the official investigations: what happened, what the investigators found, and what changed because of it.

CHAPTERS
00:00 2 Jets. 1 Runway.
00:45 Tenerife 1977: the word that must never be misunderstood
15:30 United 232: steering with throttles
30:15 TWA 800: the tank in the middle
45:00 Hudson 1549: both engines gone
59:15 The four lessons
(final timestamps confirmed from finished edit before publish)

Grand Strategy Hub rebuilds the decisions that changed history. New documentaries and strategy breakdowns every week. Subscribe and tell us in the comments: which of the four lessons surprised you most?

Support the channel: https://www.patreon.com/c/GrandStrategyHub
More from Grand Strategy Hub: https://grand-strategy-hub.com

SOURCES
Spanish accident investigation reports A-102/1977 and A-103/1977 (Tenerife); NTSB/AAR-90/06 (United 232); NTSB/AAR-00/03 (TWA 800); NTSB/AAR-10/03 (US Airways 1549); FAA lessons learned and fuel-tank flammability rule 73 FR 42444 (2008). Full fact sheet in production notes.

IMAGE CREDITS
[per-image credit block from licence-manifest.md: author, licence, changes]
Music: "Heaven and Hell" by Jeremy Blake, YouTube Audio Library.

#aviation #aircrashinvestigation #documentary #tenerife #united232 #twa800 #hudson #flightsafety
```
### Tags
plane crash documentary, air crash investigation, tenerife disaster, klm 4805, pan am 1736, united 232, sioux city, twa 800, us airways 1549, miracle on the hudson, aviation history, flight safety, crm, crew resource management, ntsb, aviation documentary, crashes that changed aviation, grand strategy hub
### Pinned comment
"Four flights, four lessons. Which one surprised you most: the misunderstood word at Tenerife, steering with throttles over Iowa, the tank in the middle of TWA 800, or the glide to the Hudson? Tell us below, and subscribe for the standalone chapter films coming weekly."
### Playlist / end screen / cards / Related
- Playlist: create "Aviation Disasters That Changed Flying" (anthology first, standalones added weekly; Tenerife standalone joins Mar 2027). Also add anthology to existing long-video/documentary playlist if present.
- End screen (final 20s): subscribe element + best-for-viewer video + playlist element; keep closing visuals clear of elements.
- Cards: at each chapter bridge (~15:30, ~30:15, ~45:00) card to playlist; after Chapter 1 payoff card to a history long. No card over splash text.
- Related video (Studio, never empty): closest public long (history documentary long preferred); standalones later get Related = anthology. Verify picker shows several-minutes duration + landscape thumbnail + Public.
- Manual mid-rolls: at chapter resolutions only (~15:30, ~30:15, ~45:00), never inside impact/rescue beats. Confirm slots in Studio after upload; eligibility not guaranteed.
- Upload: private first, Ahmad verifies once, then public at best slot (internal timing only). Content ID check: if claimed, do not publish, rebuild clean audio, delete claimed draft. AI disclosure: no AI label on YouTube per channel rule; visuals are real photos + own diagrams, scratch TTS never published (AY final VO).
- After public: Dailymotion mirror leg (everything buddy uploads goes to Dailymotion, duplicate-check, shared cap), website /videos/ mirror + Facebook link post per long-video routine, retention check at 7/28 days (CTR, 30s retention, AVD, chapter-boundary cliffs, watch hours/1K views).

## Blockers / next steps
- Images: DONE, 104 verified (above). Remaining licence risks: 2 GFDL-only TWA in-service frames (use Marmet instead), claimed-N1819U front view weaker provenance (prefer Newark frame), United report crops must stay labelled documents.
- Pipeline: original sample script/assets gone; replacement pipeline specified in `pipeline-fragment.md`, build scene PNGs/text-event data fresh in crash-documentary-build.
- AY VO: send pronunciation sheet + locked script; AY free tokens reset 30 Dec 17:17 PKT, confirm record timing with AY (voiceover only, separate from AY's own longs). Animatic with scratch TTS first, swap AY takes per chapter.
- Fact-sheet verify-at-build: Hudson ferry figures/Harten alert vs AAR-10/03 + NY Waterway, report page numbers vs PDFs; check or cut before publish.
- Build order: animatic (scratch) -> Chapter 1 final build -> chapters 2-4 -> bridges/opening/closing -> full QC (runtime 60:00+, loudness -14 LUFS/-1 dBTP, frame grabs looked at, licence credits in description) -> ChatGPT thumbnails x3 + A/B -> private upload, Ahmad verifies once -> public anthology -> Dailymotion mirror + website/Facebook legs -> United/TWA/Hudson standalones weekly, Tenerife standalone week of 27 Mar 2027 -> retention checks 7/28 days.
