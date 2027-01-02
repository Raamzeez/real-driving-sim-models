# real-driving-sim models

The trained self-driving models that real-driving-sim's **Our model** mode drives with, kept here so the game can load them quickly
from GitHub's servers. Each folder is one model: `model.onnx` (the network, run in the browser with onnxruntime-web), `model.onnx.gz` (the same,
gzipped: what the game downloads, since GitHub Pages sends a .gz as it is) and `model.json` (its settings: picture size, camera, plan
times, the metrics it was chosen on).

From 2026-11-19 each folder also has `vision.onnx` (a picture to the 512 numbers the network sees) and `window.onnx` (the memory run
from blank over the last 40 pictures, as training ran it), each with its .gz; `model.json` gives `window: 40`. The game runs those two:
carried on for minutes, the memory went where training never took it, and the car slowed to 10-20 mph after about a minute.
`model.onnx` is unchanged.

- `v0/`: ResNet-18 + GRU, trained on 60 expert drives of 3 minutes on the highway, with nudges. On 6 drives held back: 1.3 cm
  sideways at 1 s, 11 cm at 3 s.
- `v1/`: v0 trained 3 more passes on the same 60 drives, counting each picture more the harder the expert brakes or speeds up
  (1 + 4 for every m/s² past 0.5). On the 6 drives held back, in 2 s clips: it plans −0.78 m/s² where the expert brakes at −1.51
  (v0: −0.35), and lane keeping is as v0's. Driving for minutes it still slows to 10-20 mph after about a minute, as v0 does.
- `v2/`: v1 trained 3 more passes (counting braking and speeding up as v1 did) on the 60 drives plus braking data: 30 drives in busy and
  heavy traffic with nudges on the pedals (the car pushed up too close behind the car ahead, the expert braking to get its distance
  back) and 180 staged clips (a car stopped in the lane, a slow vehicle, the car ahead braking). Pictures where the expert brakes for a
  car the camera cannot show yet are not trained on. On the 6 drives v1 was checked on: −0.95 m/s² where the expert brakes at −1.51
  (v1: −0.78), no braking where it holds its speed (+0.04, as v1), 11 cm sideways at 3 s (v1: 11.4).
- `v3/`: v2 rewired so that the memory never sees the speed (`model.json` arch `speed-head`: the speed goes in only where the plan is
  made). v2 had learned to brake because the car was already slowing (in every training picture the expert had braked first), not
  because of what it saw: with the speed held at 65 mph its braking on a stopped car went from −1.61 to −0.02 m/s². v3 brakes for what it
  sees, but weakly. Brake test (80 braking runs, same for every model): 26 crashes (v1 31, v2 42); got back to 60 mph in 3 of 12.
- `v4/`: v3 trained on the same data plus its own mistakes (DAgger): 300 staged clips and 20 drives in heavy, reckless traffic driven
  by v3, with the expert saying what it should have done at every moment and taking over before a crash. Brake test: 18 crashes in 80
  (cut-ins 2 of 52, the car ahead braking 5 of 12, slow vehicles 3 of 8; stopped cars still 8 of 8: it brakes hard but late), hardest
  braking at 105% of the expert's; got back to 60 mph in 11 of 12. Drives of 3 minutes: holds 65 mph, 4 to 6 cm off the middle; crashes
  in the heaviest traffic, as v1 does.
- `v5/`: v4 trained on its own mistakes too (DAgger round 2: 160 staged clips aimed at stopped cars, slow vehicles and braking cars,
  and 10 drives in heavy traffic, all driven by v4) and on drives in the outer lanes (10 by the expert, 10 by v4): until then every long
  drive was in the middle lane. Brake test: 18 crashes in 80, as v4 (stopped cars still 8 of 8); back to 60 mph in 11 of 12 (median 8 s,
  v4 10). In the left lane 4 cm off the middle at 62 to 65 mph (v4 once crawled at 23 mph); 3-minute drives on worlds 0 and 1: 5 of 6
  without a crash (v4 4).
- `v6/`: v5 with a second training answer: how far the car ahead is and how fast we close on it (a head that only training uses; the
  files the game runs are the same shape as v5's). It learned the distance (15 to 30 m off at 50 to 200 m) but not the closing speed of
  a car 100 to 200 m off (13 m/s off): in the 256x144 picture a sedan that far is a few pixels wide. It still does not brake for a
  stopped car 70 to 150 m ahead (plans +0.5 m/s² where the expert brakes at −3.3); on the held-back drives it drives as v5 (11 to 13 cm
  sideways at 3 s, a little quicker to speed up, braking a little softer). Brake test to come.
- `v7/`: v6 with a zoomed view: the middle 256x144 of the camera's 640x360 picture at its own detail (`model.json` `zoom`), read by a
  second ResNet-18 that started as a copy of the first; the memory takes both views (`seen: 1024`). A car 100 m ahead is 13 pixels wide in
  it, against 5 in the whole picture. It did not fix stopped cars: the closing speed of a car 100 to 200 m off went from 13.0 to 12.2 m/s
  off, and it still plans no braking for a stopped car 70 to 150 m ahead (+0.6 to +0.8 m/s² where the expert brakes at −3.3). On the
  held-back drives it drives as v6. Twice the download of the others (vision.onnx 89 MB; no model.onnx). Brake test to come.
- `v8/`: v7 whose zoomed view also sees the zoomed picture from 2 s before (`model.json` `zoom.before: 40`; vision.onnx takes `before`,
  and the game keeps the last 41 zoomed views): one picture cannot show how fast a far car is closing, a car growing over 2 s can. But
  trained with the driving it never learned to read it (closing speed 3.0 / 7.9 / 12.6 m/s off at 0-50 / 50-100 / 100-200 m, as v7),
  and it still plans no braking for a stopped car 70 to 200 m ahead (+0.2 to +0.8 m/s² where the expert brakes at −2.3 to −3.2). On the
  held-back drives it drives as v7. Brake test to come.
- `v9/`: v8 whose zoomed view's ResNet was first taught on its own to judge the car ahead (distance and closing speed, from the zoomed
  picture now and 2 s before; train/eyes.py), then put in and held as it is while the rest learned to drive with it. It reads the car
  ahead best of any (closing speed 1.8 / 4.9 / 11.2 m/s off at 0-50 / 50-100 / 100-200 m, v8 3.0 / 7.9 / 12.6) and drives as v8 (12 cm
  sideways at 3 s, speeds up as v8, no braking for nothing), but it still plans no braking for a stopped car 70 to 200 m ahead (+0.15 to
  +0.48 m/s² where the expert brakes at −2.3 to −3.2; v8 up to +0.76). Brake test to come.
- `v10/`: v9's model and recipe (the zoomed view with the picture from 2 s before, its eyes held as eyes.py taught them) trained on
  v9's data plus a new round of drives: stopped cars, wrecks turned 30 to 90°, queues of stopped and braking traffic, pull-aways, at night
  and past bridges, and a later safety driver so the expert brakes hard close behind the car ahead. Data was the one change. It is the
  first to plan braking for a stopped car 70 to 200 m ahead (−0.14 / −0.35 / −0.71 m/s² at 150-200 / 100-150 / 70-100 m, where the
  expert brakes at −2.3 / −2.9 / −3.2 and v9 plans +0.15 / +0.45 / +0.48), though far softer than the expert, and no braking for nothing
  beyond 200 m. On the held-back drives: 14 cm sideways at 3 s, braking −1.56 where the expert brakes at −2.49 (v9 softer), speeding up
  as v9. The weights of its second pass (the third did worse on the checking drives). Brake test to come.
- `v11/`: v10's model and recipe, taught the expert of 2026-11-21 (brisker acceleration, keeping up with traffic, no braking for a
  faster car cutting in, braking that builds as it closes in, braking for a stopped car it sees over the car ahead): its speed is learned
  only from the drives recorded with that expert (4 new rounds: DAgger with v10 driving and the expert taking over late, hard stops,
  sudden stops behind a car that swerves out), its steering from all of them. Three passes, from v10's weights; the last pass's weights.
  Brake test (the game's eased pedals), against v10: it still runs into every stopped or suddenly stopping car (12 of 12, as v10), but
  far slower (1 to 17 mph, 8 of 12 under 8; v10 6 to 29 mph; corrected 2026-11-23: those were read one picture after the hit, already
  stopped by it; at the moment of the hit v11 was doing 11 to 61 mph), braking at up to −4.8 to −5.2 m/s² (v10 −3.3); it starts braking too late
  for a car stopped far ahead (about 70 m in one, where the expert begins at 190 m). Back up to 60 mph in 6 to 10 s once the car ahead
  changes out (v10 10 to 12), 11 to 16 s once it speeds away (v10 mostly never; the expert 7.6). Cut-ins: 4 of 51 crashes (v10 3 of 52),
  the hardest (0.4 to 0.6 s ahead, 10 to 20 mph slower). No braking for nothing on an empty road (−0.2 m/s² at most, v10 −0.4); 3
  drives of 3 minutes without a crash. On the held-back drives: braking −2.29 where the expert brakes at −3.04, speeding up 1.38 (2.08).
- `v12/`: v11's model and recipe trained 2 more passes on everything v11 had plus 450 clips driven by v11 with the expert saying what it
  should have done: a car stopped behind one that swerves out, the same clips with nobody behind it (hold your speed), and faster cars
  cutting in 5 to 25 m ahead (hold your speed). It came from user flags of v11 braking for nothing. Brake test (112 runs, the same for
  expert, v11, v12): 16 crashes (v11 17; the expert 0). When the car ahead swerves onto an empty lane at 65 mph it slows to 34 to 65 mph
  (v11 27 to 59; the expert 57). Faster cut-ins 0 of 16 crashes, as v11, slowing to 45 to 65 mph (v11 43 to 65; the expert 62 to 65).
  Other cut-ins 0 of 48 (v11 1). Worse: it still runs into every stopped or suddenly stopping car (12 of 12, as v11) and harder, at 8 to 61 mph
  (median 41; v11 7 to 61, median 30), braking up to -5.2 m/s² but late. It also crashes into every car cutting in 0.6 s ahead at 20 mph slower
  (4 of 4; v11 3). 3 drives of 3 minutes: 2 with no crash (4 cm off the middle); in the heaviest traffic at dusk it ran into the car ahead after 21 s
  (v11 left its lane there after 34 s).
- `v12b/` and `v12c/` (experiments, 2026-11-23): v12 trained 1 more pass on v12's own data with two training changes, to see what
  they do before v13's new recordings. Each training clip's pictures were made brighter or darker, flatter or harsher, and tinted, one
  look per clip (v12 braked for stopped cars on clips it had trained on and not on new ones: it knew them by their look). Where the
  expert brakes, planning too little braking within 1 s cost 3 times as much as too much. v12c's zoomed-view ResNet also learned;
  v12b's was held as it was, as in v12. On held-out staged clips, its share of the expert's braking for a stopped car at 100-120 /
  80-100 / 60-80 m: v12b 16 / 46 / 61%, v12c 39 / 52 / 77% (v12 13 / 29 / 51%); nothing yet past 120 m. Where the expert plans
  harder than -6 m/s²: v12b -4.5, v12c -4.6 (v12 -3.9). Brake test (186 runs, also in the pickup and the sports car): 31 crashes
  each (v12 35; the expert 0). Stopped cars still 11 of 12 (v12 12), braking from 61 m (v12b) and 78 m (v12c) away, the expert from
  170 m. A car ahead braking to a stop from 45 mph: v12b 1 crash in 6, v12c 2 (v12 3); from 25 mph: v12b 4, v12c 5 (v12 3). Worse:
  more braking for nothing: the car ahead swerving onto an empty lane at 65 mph, down to 22 to 24 mph on straight and right-hand
  roads (v12 30 to 33; the expert 57), and hanging back at 28 to 34 mph behind a car pulling away to 50 (v12 36). Still about 40 cm
  off the middle in the pickup (v12b 34 cm, v12c 43). 3 drives of 3 minutes each without a crash, including the heaviest traffic at
  dusk where v12 crashed after 21 s.
- `v13-p1/` and `v13-p2/` (experiments, 2026-11-25): v12c trained 2 passes on v11-v12's recordings plus v13's (1,190 new: stopped and
  braking traffic, a car cutting in or swerving out, drives in dense traffic, lane drives; v12c driving with the expert taking over once it
  would brake harder than 3-4 m/s²; our car any of 5 body styles; 35% at dusk or night). Training changes: pictures varied (brightness,
  contrast, tint, lens distortion, raindrops on the lens, blur, haze, grain); the plan's first second as hard as the braking the expert
  would command right then; braking too little cost 1.5 times. p1 and p2 are the model after each pass. Held-out stopped-car clips,
  share of the expert's braking at 120-150 / 100-120 / 80-100 m: p1 21 / 51 / 66%, p2 22 / 67 / 77% (v12c on the same clips 4 / 23 / 43%).
  World 1, a highway no model trained on: p1 35 / 34 / 57%, p2 60 / 40 / 59% (v12c 1 / 1 / 22%); where the expert plans harder than
  -6 m/s² there, p1 and p2 plan -3.5 (v12c -0.6). Brake test (186 runs): p1 19 crashes, p2 23 (v12c 30, the expert 0). Still into
  11 of 12 stopped cars, from about 85 m (v12c 75, the expert 150-190), slower at the hit (27-38 mph, v12c 40). The car ahead braking hard
  (6 m/s²) to a stop: p1 1 crash in 6, p2 5 (v12c 6); from 25 mph gently: p1 6, p2 5 (v12c 4). Pickup 5-7 cm off the middle
  (v12c 48). More braking for nothing than v12c: a car ahead swerving out at 65 mph, down to 33 mph (v12c 44, the expert 57); p1 crawls
  at 17-21 mph behind a car slowing to 45 or speeding away.

- `v14-p1/` and `v14-p2/` (experiments, 2026-11-26, published before their tests): v13-p2 trained 2 passes on v13's recordings plus
  v14's: stopped cars with twins of the same scene where the car drives on at 55-80 mph or isn't there, v13-p2 in heavy traffic with the
  expert labelling, and the expert in stop-and-go jams (it now follows close and brakes gently at low speed). Braking too little no
  longer costs extra, and pictures where the expert slows for a car the camera can't show yet are left out. On recorded pictures after
  pass 1: far less braking where the expert holds speed, a little softer braking for stopped cars. Phantom-braking and brake tests to come.

**2026-11-26: vision.onnx of v8 to v14-p2 replaced (same weights, fixed export).** From v8 on, the zoomed view's network starts with a
convolution of 6 channels (the picture now and how it changed over 2 s). onnxruntime-web's WebGPU, which the game uses where the browser
has it, worked that convolution out wrong, so in the game the zoomed view's numbers were not the trained model's: on the same pictures
v14-p2's plans in the game matched its own only 0.2-0.4 (correlation), and it braked for nothing far more. The new files do the same sum
as two 3-channel convolutions added together, which WebGPU gets right (checked: the same numbers on WebGPU, on the CPU and in PyTorch,
for all 11 models). Every brake test and phantom test of v8 to v14 so far drove with the faulty view and has to be run again.

- `v15/` (experiment, 2026-11-27, published before its tests): v14-p2 retaught by a calmer expert (it gives no gas while closing on
  a slower car, matches the speed of the car ahead more gently, and is loose about the exact gap), its old recordings relabelled to
  that pace, plus its own mistakes in stop-and-go and cut-ins with a late safety driver. One fine-tuning pass of 4500 steps. The zoomed
  view's first convolution is split for WebGPU (see the note above).

- `v16a-p1/` (experiment, 2026-11-28, published before its tests): v15 fine-tuned 4500 steps with its zoomed view taken from the same camera through a lens twice as narrow (model.json zoom.tele = 2; the game films that view beside the usual one), world 4's drives (its 40 mph bend held out) and DAgger rounds of v15 on world 4's bends, in heavy traffic and on staged cut-ins, lane changes and stopped cars. Recordings without the narrow view gave the middle half of their zoomed view blown up.

- `v16b-p1/` (experiment, 2026-11-28, published before its tests): v16a-p1 fine-tuned 4000 more steps on the same data with training clips that turn tighter than 500 m drawn 8 times as often (21% of what was drawn).

- `v17-p1/` v17, first pass: trained from v16b-p1 on everything v16 had with every plan's speeds as the gliding expert (glide.js) plans them, plus bend worlds 101-152 and new drives labelled by the gliding expert. Published before its tests.

- `v17b-p1/` v17b, first pass: v17-p1 fine-tuned 12000 steps on v17's data plus v17-p1's own drives into braking, stopping and stop-and-go traffic with a safety driver who stepped in only once stopping would take 5.5-7 m/s² (so it got late, and learned the expert's hard braking there), those moments drawn twice as often. Published before its tests.

- `v18-p1/` v18, first pass: v17b-p1 fine-tuned 10000 steps on v17b's data plus v17b-p1's own drives (DAgger: braking, stopped and stop-and-go traffic, reveals, faster cut-ins, a late safety driver), with labels that brake at least as hard as stopping short of the car ahead takes once that passes 2.5 m/s² (the car ahead's own hard braking counted), urgent moments drawn 3 times as often, and the lead head taught hardest on them. From the diagnosis of v17b-p1 (it under-read how urgent a stop was: the car ahead twice as far as it was close up, its closing speed 0.5-1 s late when the car ahead brakes hard). Published before its tests.

- `v18b-p1/` v18b, first pass: v18-p1 fine-tuned 3000 steps without drawing urgent clips more often, and the phantom-braking sets (faster cut-ins, braking for nothing in heavy traffic) drawn twice more: v18-p1 reacted twice as fast as v17b-p1 (1.2 s vs 2.45 in heavy traffic) but braked for nothing twice as often (8.7% vs 4.3%). Published before its tests.

- `v19-p1/` v19, first pass: v18-p1 fine-tuned 8000 steps on v18's data plus v18-p1's own drives (DAgger: slow cars signalling and coming over slowly, faster cut-ins, cars braking ahead, stopped traffic, reveals, heavy and stop-and-go traffic), labelled by the gliding expert that now takes a car plainly coming over into its lane as the car ahead before its side is over the line (not for a blinker alone; a faster one only takes it off the gas). Urgent moments drawn twice as often (v18: three times). From the user's flags of 2026-12-02 on v18-p1. Published before its tests.

- `v20-p1/` v20, first pass: v18-p1 given a second motion input (the zoomed view's change over 0.25 s, beside the 2 s one), trained 8000 steps on v19's data (with its DAgger drives and the expert that notices cars coming over) with the 2 s after the car ahead changes counted more. v18-p1/v19-p1 read the old car's closing speed for 1-2 s after a cut-in or reveal: phantom braking for faster cars coming over, crashes into slow ones (the user's flags of 2026-12-03). Published before its tests.

- `v21-p1/` v21, first pass: v20-p1 (the fast 0.25 s motion input) fine-tuned 4000 steps with fixed car-ahead answers (the staged car was named even behind a nearer one: taught phantom braking), the 2 s after the car ahead starts braking counted more, and its own drives added (DAgger: faster and slower cut-ins, cars leaving the lane or speeding away, reveals, stopped cars, a car ahead braking), labelled by the gliding expert. Published before its tests.

- `v22-p1/` v22, first pass: v21-p1 fine-tuned 4000 steps with every older picture turned as the camera would have tilted on the car's springs under braking, acceleration and cornering (the game has had body tilt since 64a1f81; v21-p1 read its own braking as the car ahead moving: the bouncy throttle), its own drives added (DAgger: cut-ins at and above our speed with the gliding expert now letting a car pulling away pull away, reveals, stopped traffic, braking cars, slow cut-ins, a queue; sharp-bend worlds and world 4), labelled by the gliding expert. Published before its tests.

- `v23-arch-p1/` v23 architecture upgrade (12 s sliding multi-rate Attention Transformer + K=8 speed-relative Template Paths, initialized from v22-p1 vision on v22 data: 2500 steps frozen-vision warmup + 4500 steps end-to-end polish). Same 19.8 plans/s browser speed; gas/brake switches 7.4/min (v22-p1 13.4), heavy-traffic phantom 4.3% (11.4%), switch-on brake eliminated (-0.3 vs -5.3 m/s²), 0/5 real-time crashes; 1/12 stopped-car 2 mph tap and 1/12 crashes each in heavy-traffic/stop-and-go lockstep.

- `v23-p1/` First full 7-camera 10-view highway model: 12 s sliding multi-rate Attention + K=12 structured Template Paths with same-lane smooth blending, 4-output lead head (gap, closing, decel, brake lights), blinker head, stalk request conditioning, and surround occupancy aux head (trained on 429 multiview runs; held-out val braking -2.85 vs expert -2.90 m/s², holding -0.074 m/s², side 1s 6.1 cm).

- `v23-p2/` 7-camera model retrained on the causal teacher (no braking on brake lights alone, stalk-only lane changes): v23-arch-p1 trained 1800 steps with its front eyes frozen, then 2500 with them at 0.05x, on ~420 new 7-camera runs plus steering-only replay of v13-v17 front-camera drives. Held-out: holding -0.02 m/s², side 1 s 5.3 cm, braking -1.74 where the expert brakes at -2.11 m/s². The stalk still moves its 3 s plan only -0.28 / +0.40 m. Closed-loop evals to come.

- `v24/` v23-p2 fine-tuned on new drives from the fixed teacher (believes a braking car sooner, no brake stabs). Braking is trained on the blended plan the car drives, the lead head reads closing speed on every drive, bend lane centring, stalk onsets. Published before its closed-loop evals.

- `v25-p4/` v23-arch-p1 retrained on its own mistakes (DAgger) from the v25 recordings, 4 passes; this is pass 4, the last. Held-out: braking -2.64 m/s² where the expert brakes at -2.58, holding -0.04 m/s², val loss 0.428 (pass 2 0.489, pass 3 0.446). Published while its closed-loop evals run.

- `v26-s3/` (7-camera, tested, experiment, not recommended): v25-p4 grown to all 7 cameras (10 views) with K=12 structured Template Paths (`pure_blend: true`), 4-output lead head, neural blinker head, stalk request conditioning, and surround occupancy aux head, trained in 3 stages (`s1` frozen front vision, `s2` unfrozen, `s3` + 60-run DAgger). Held-out: val loss 0.804, side 1 s 4.46 cm (best-of-12 1.57 cm), braking -3.16 vs expert -2.29 m/s², holding +0.068 m/s², stalk flip/tap dy3 -0.38/+0.74 and -0.26/+0.51 m. Closed-loop & live driving: braking semi 55 m 6/6, stopped car 27 m 6/6, close ABS 18 m 2/6, smooth ease 45 m 3/6; heavy traffic 9.7% phantom braking, 17.6 brakes/10 min, 11.2% harsh, 0.98 s react, 0 crashes (44.3 mph). Still significantly worse than single-camera models in daily driving, fast cut-ins, sharp bends, and close stopped-car braking (starved emergency mode + 2 s pixel-diff bias). Published on request for testing; `v23-arch-p1` remains the default.

- `v28-p1/` (7-camera, preview, Clean Generalization): `v27-p7` retrained cleanly with `--lead-cal --skip-crashed`, flat balanced weights (`1.0-2.6x`), and 96 newly audited multi-world 7-cam Glide runs (Worlds 6 & 7, 6 procedural `worldgen` seeds, World 4/6 curve-traffic, and multi-world cut-in twins). Heavy-traffic phantom braking slashed `8.5% -> 3.6%` and `15.1 -> 3.5` brakes/10 min (all-time record), World 6 `0/4` exits & `-72%` brakes/10 min, unseen procedural seed `4299` `3.5%` phantom (`-60%`), `jam-` `30/30` stopped, `v23-` `18/18` stopped, `stopgo` `0/6` crashes, `bends` `0/6` exits (`0.81/0.31 m`). Trade-offs: 1/6 `phantom` crash (`seed 7002`), 2/36 `tr-` pickup misses, 1/14 `lc_noexit` drift. `v23-arch-p1` stays the default.

- `v28-p2/` (7-camera, preview, Social Cut-Ins & Real-Life/Rain — full 10-suite eval complete): `v28-p1` retrained with `--social-gate`, capped balanced `--lead-cal` target-switch/unlit-taillight losses, social fast-cut-in Glide relaxation, and 114 new audited 7-cam runs (slow/half-in cut-ins, very-close fast cut-in twins, 40 Real-life HDR rain/fog/overcast/night runs, World 4 bend/LC DAgger). Full 10-suite results vs `v28-p1`: Real-Life Night+Rain `0` crashes, flips/min `46.7 -> 6.9 (-85%)`, jerk `3.39 -> 0.76 (-78%)`, harsh `36.9% -> 1.8% (-95%)`, unlit brake-light FP `15.0% -> 6.2% (-59%)`; `phantom` `0/6` crashes (fixes `seed 7002`), all-time best jerk `1.12` & harsh `5.2%`; multi-world `0/12` crashes/exits (World 7 jerk `0.88`, unseen `s4299` `0.17 s` react / `100% <0.5 s`); `jam-` `29/30` stopped (`0` crashes, 1 pickup lane drift @ 102 m) & `jam-adj-stopped-calm` `5/6` (vs `p1` `2/6`); `tr-` `34/36` stopped & all-time calmest `tr-cuttap-calm` (`6/6`) / `tr-cutfast-calm` (`5/6`); `v23-` `18/18` stopped & `smooth-ease` `4/6`; `cut-slow-unlit-25m` `6/6`; `bends` `0/6` exits; `lc-ramps` `14/14` (`0` crashes, `0` exits). Trade-offs: heavy-traffic phantom rose `3.6% -> 10.1%` (`17.6` brakes/10 min), `stopgo` `1/6` low-speed dusk creep bump (`7104` @ 107 s), `2/36` `tr-` pickup misses, and both `p1`/`p2` miss `cut-slow-stop-40m` half-in-lane stopped pickup. `v23-arch-p1` stays the default.

- `v28-p3/` (7-camera, preview, Night/Fog Generalization, Blind-Spot Safety & Curve/Slam Precision — full 11-suite eval complete): `v28-p2` retrained with blocked-stalk safety weighting (`4.5x` blocked wait + `2.5x` active-stalk occ), foggy half-distance & ABS-slam/creep lead calibration, stronger curve centering (`lat 4.8x / bend 3.8x`), anti-phantom smoothing (`3.0x`), and 109 new audited 7-cam runs (`95/109` night/dusk; companion site fix `347cf65` fixes low-Hz curved stalk LC aborts). Full 11-suite results: Real-Life Night+Rain `0` crashes, phantom `12.3% -> 4.0%`, flips/min `6.9 -> 2.6`, unlit brake FP `6.2% -> 0.9%` (`-94%` vs `p1`), lane RMS `14.3 -> 5.3 cm`; World 4 Real-Life Night+Fog `0.0` phantom brakes/10 min, jerk `0.57`, harsh `1.1%`, brake FP `2.3%`; World 6 Night Curves phantom `9.1% -> 2.9%`, brakes/10 min `20.1 -> 2.5 (-88%)`, `53.5 mph`; heavy traffic `phantom` `0/6` crashes, phantom `10.1% -> 3.7%`, all-time lowest flips/min `5.7`; `stopgo` `0/6` crashes (fixes `p2` `7104`); multi-world `0/12` crashes/exits with all-time bests on World 6 (`5.1%` phantom), World 7 (`0.0` brakes/10 min, `1.6%` phantom), and unseen `s4299` (`3.0%` phantom, `2.5` brakes/10 min); `lc-ramps` `14/14` done (`0` crashes, `0` exits, `2/2` clear/fastrear/offramp); `bends` `0/6` exits; `v23-` `18/18`; `jam-` `29/30` (`0` crashes) & `jam-adj-stopped-calm` `5/6`. Trade-offs: `tr-` `32/36` (`30/30` non-pickup; `4` misses exclusively in heavy pickup), `cut-slow-stop-40m` half-in-lane `0/6` (target for `v29`). `v23-arch-p1` stays the default.

- `v29-p1/` (7-camera, experiment, Evasive Swerving/Shoulder & Stalk LC pass 1): `v28-p3` retrained with 18-d `req_gate_v2`, unmasked fast-rear waits, and 279 new audited 7-cam Glide runs (`--random-stalk` live traffic, blind-spot/fast-rear/abort LCs, `evade_slam` + shoulder escapes + blocked counterfactuals). `v29-evade` crashes slashed `8/18 -> 2/18 (-75%)` with real open-lane swerves and paved shoulder escapes (`0/8` crashes on `evade_slam*`), Gate-1 `lc_clear` `57.5% -> 94.2%`, `evade_open` `25.1% -> 95.2%`, `blindspot_f1` `96.0%`. Known rough edges (published on request for live flagging before `v29-p2`): over-weighted LC/evade sampling causes eager merges into occupied/fast-rear lanes (`v29-lc-live` 7/8 crashes, `v29-lc-safety` 2/14 crashes, `lc_blocked` 79.1%, fast-rear closing MAE `5.7 m/s`) and loosens `v28-p3`'s calm floor (`phantom` 6.5% / 1 crash, W4 Night+Fog 11.7%, bends 1/6 exit). `v23-arch-p1` stays the default.

- `v29-p2/` (7-camera, preview, 0.5 s Side-Rear Motion & Balanced LC/Evade Safety — `minRuntime: 2`, final two eval suites finishing): `v28-p3` retrained with 0.5 s side-rear `mv_motion` (`RUNTIME_VERSION=2`) and balanced blocked-wait/evade safety losses on the 279-run `v29` dataset. Clean 14/14 sweep on `v29-lc-safety` (`0` crashes; `4/4` blindspot and `3/3` fastrear waited safely then changed, `2/2` clear, `2/2` cancel), `v29-lc-live` improved `1/8 -> 6/8` done (`6` runs with lane changes vs `v28-p3`'s `0`), `v29-evade` `4/18` crashes (halved vs `v28-p3`'s `8/18`), and restores `v28-p3`'s calm floor (`phantom` `0/6` crashes, `4.1%` phantom, `5.0` brakes/10 min, `0.7%` missed; `stopgo` `6/6`; `bends` `6/6` with Bend 0 `1.29 -> 0.60 m`; `v23-` `35/36`). Trade-offs: `tr-brakes` `42/48` (`6` crashes), `jam-brakes` `35/36` (`1` crash), `v29-lc-live` `2/8` crashes. `v23-arch-p1` stays the default.

- `v29-p3/` (7-camera, preview, Curves, Ramps & Live-Flag Precision — `minRuntime: 2`, final 3 eval suites finishing): `v29-p2` warm-started with gentle LR (`5.5e-5`, preserving `v29-p2`'s brisk, non-panicky character), 206 new audited 7-cam Glide runs (60 curves, 55 ramps incl. stopped exit-ramp cars, 54 LC guardrails/target-lead, 37 brake-check/slam), and surgical LC overshoot/no-surge/target-lead losses. 14/17 suites in: `v29-lc-live` `8/8` (`0` crashes), `v29-lc-safety` `14/14` (`0` crashes), `v29-evade` `2/18` crashes (halved vs `p2`), `jam-brakes` `36/36` (`0` crashes, `0` exits), `flag-slam` `12/12` (`0` crashes), `phantom` `0/6` crashes with all-time record `2.5` brakes/10 min & `47.9 mph`, `stopgo` `6/6`, `curves-center` curve RMS `22.6 -> 14.5 cm` (`-36%`, max `151.2 -> 43.5 cm`, `0` exits), `flag-lc` `lc_noexit_left` barrier drift `2.89 -> 1.06 m` & overshoot `0.36 -> 0.17 m`, `ramps-full` `10/10` (`0` crashes; `lc_offramp_stopped` `0/4 -> 2/4`, `lc_onramp` `0/4 -> 1/4`), `tr-brakes` `43/48`. Trade-offs: 1 crash in W4 `bends` and 1 in W6 `curves-center`, 2/6 `lc_into_slow_lead` crashes. `v23-arch-p1` stays the default.
- `v29-p4/` — 7-camera v29-p4 preview (proactive & thread-the-needle evade, fast slam reaction, snappy stalk LC, unseen loopty curves; `minRuntime: 2`)
- `v29-p5/` — 7-camera v29-p5 tested preview (21 suites: v29-lc-live 8/8 0 crashes, ramps-full 10/10 0 crashes, phantom 1.8% / 0.0 brakes/10m @ 48.7 mph, real-rain 2.0% / 0.0 brakes/10m, jam-brakes 36/36, tr-brakes 46/48, Gate-1 fast-rear recall 77.4% & blindspot F1 97.1%; `minRuntime: 2`)
- `v29-p6/` — 7-camera v29-p6 preview (crisp evasive swerves, mid-LC abort/braking, 85+ mph fast-rear safety, curved LC centering, snow/blizzard & unmarked-road driving; `minRuntime: 2`)
- `v29-p7/` — 7-camera v29-p7 preview (zero-cutoff long-wait LC safety, agentic blinker auto-cancel, full-grip crisp evasive swerves, silky low-speed steering & calm gentle-tap/curve braking; `minRuntime: 2`)
- `v29-p8/` — 7-camera v29-p8 (24-suite tested: FIRST-EVER `tr-brakes 48/48`, `flag-p7 25/26` record, `flag-p6 19/28` [`evade_slam_fast 4/6`, `w4_blizzard 2/2`], `flag-p5 14/20` [`lc_mid_slam 3/6`], `stopgo 6/6` [`6.4% gap<1s`], `real-rain 0.5%` phantom, `flag-far-slam` & `flag-slam 0 cr`, `v29-lc-live 7/8`; eager `mode 3/4` lane-exit trade-off on calm slowing twins/curves; `minRuntime: 2`)
- `v29-p8/` — 7-camera v29-p8 (24-suite tested: FIRST-EVER `tr-brakes 48/48`, `flag-p7 25/26` record, `flag-p6 19/28` [`evade_slam_fast 4/6`, `w4_blizzard 2/2`], `flag-p5 14/20` [`lc_mid_slam 3/6`], `stopgo 6/6` [`6.4% gap<1s`], `real-rain 0.5%` phantom, `flag-far-slam` & `flag-slam 0 cr`, `v29-lc-live 7/8`; eager `mode 3/4` lane-exit trade-off on calm slowing twins/curves; `minRuntime: 2`)
- `v29-p9/` — 7-camera v29-p9 tested preview (record Gate-1 perception 96.4% blindspot F1 / 90.6% evade_open, record cut-brakes 5 cr, curves-center W6 2/2 & p95 57 cm, flag-p9 1 cr / W6 phantom 4/4, v29-lc-safety 14/14, stopgo 6/6 0.17 s react; `minRuntime: 2`)
- `v29-p10/` — 7-camera v29-p10 tested preview (27 suites: comfort restored with phantom force `198%->113%`, V4 `seed=210731` `0 cr 0 ex` `175%->92%` / `5.7%` harsh, `real-rain` jerk `1.44->0.72` / `1.9%` harsh, `stopgo 12/12 min 0 cr 0.05 s` react; ALL 4 curve suites `20/20 0 cr 0 ex` [`bends`, `curves-center`, `loopty-unseen`, V4 `210731`]; records on `v29-evade 17/18`, `flag-p9 29/32 0 cr 0 ex`, `flag-p8 19/32`, `flag-slam 12/12`, `v23- 34/36 0 cr`, `flag-p10 30/32`, `ramps-full 10/10`, `lc-ramps 14/14`; trade-offs: `lc_blocked 76.4%`, `v29-lc-live 5/8`, `v29-lc-safety 13/14`, `phantom 1/6` `<2 m` roll-in, `tr-brakes 40/48`; `minRuntime: 3`)
- `v30-p3/` — 7-camera clean-base v30-p3 (counterfactual rare-evade teacher, low-Hz async training, odometry single-LC completion, continuous steering smoothing, 100% W4 curves & Real-life weather pass; `minRuntime: 4`)
- `v30-p4/` — 7-camera calm-distilled v30-p4 (0/24 crashes on unseen brakes-fresh24 vs 11/24 in v30-p3, 100% PASS on W4 curves, unseen V4 Terra & Real-life rain/fog; `minRuntime: 4`)
- `v30-p5/` — 7-camera v30-p5 (`pass2.pt`: sawtooth-free glide teacher, rear-TTC LC DAgger, symmetric fresh-cutin lead calibration, brisk accel recovery, close-stop & multi-car r8/mazda3/ev diversity; `minRuntime: 4`)
- `v31-p2/` — 7-camera v31-p2 (car-agnostic calib[6] + zero-init decoupled residual branches on v30-p5 base; `minRuntime: 5`)
- `v31-p2/` — 7-camera v31-p2 (car-agnostic calib[6] + zero-init decoupled residual branches on v30-p5 base; `minRuntime: 5`)
- `v32-p2/` — 7-camera v32-p2 (multi-road highway + ramps + 1-lane yellow-line & city streets, parallel 4L×384d tower, cond[7], dedicated arc-length/heading street decoder on frozen v31-p2 base; `minRuntime: 6`)
- `v32-p2/` — 7-camera v32-p2 (multi-road highway + ramps + 1-lane yellow-line & city streets, parallel 4L×384d tower, cond[7], dedicated arc-length/heading street decoder on frozen v31-p2 base; `minRuntime: 6`)
