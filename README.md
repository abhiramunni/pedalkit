# PedalKit — Cycle to Work, Sorted

**Live:** https://abhiramunni.github.io/pedalkit/

Your office is closer by cycle than you think. PedalKit is a single-page
companion for cycle commuting in Indian cities: it costs your commute,
explains your gears, sets your tyre pressure and saddle height, logs your
rides, and watches your maintenance intervals — all in plain words, all
stored only on your device.

## What it does

1. **The commute, costed** — one-way distance, cruising speed and signal
   stops become door-to-door minutes, a leave-home-by time, rough calories,
   CO₂ avoided versus a car, and rupees saved every month instead of an
   auto, cab, car, metro or bus.
2. **Gears, without the jargon** — chainring, cog and wheel size become a
   gear ratio, metres travelled per pedal turn, and your speed at a gentle
   60, steady 80 and brisk 100 rpm. Presets for city hybrid, single-speed,
   road and hill gear included.
3. **Air & saddle, set right** — front/rear tyre pressure (PSI) from total
   weight and tyre width, plus the classic LeMond saddle height
   (inseam × 0.883).
4. **The ride log** — add rides with date, distance and minutes; see the
   last 7 days as bars, weekly/total kilometres, average speed and longest
   ride. Sample rides are marked and removable; copy a text summary.
5. **Care, before it breaks** — the daily ABC pre-ride check (air, brakes,
   chain, bolts, lights, pocket kit; ticks reset each morning) and a
   maintenance clock driven by your odometer: chain lube every 200 km,
   brake pads 500 km, full service 1,000 km, chain replacement 3,000 km.
6. **Guides for the road** — helmet fit, puncture repair, traffic, monsoon
   riding, locking up, and making the first month easy.

## Hand-checked examples

- 6 km at 16 km/h with 6 stops: 22.5 + 3 = 25.5 → **26 min** one way;
  leave by **8:24 AM** to reach by 9:00 with 10 minutes spare.
- Calories: MET 8 × 70 kg × 0.375 h = **≈210 kcal** one way.
- Instead of an auto at ₹25/km: 12 km × ₹25 = ₹300/day × 5 days × 4.33
  weeks = **₹6,495 saved a month**. Metro at ₹40 a trip: **₹1,732**.
- CO₂ avoided vs a car: 12 km × 0.17 kg/km × 21.65 days ≈ **44.2 kg/month**.
- Gears 42×16 on a 700×35 wheel (2.168 m circumference): ratio **2.63:1**,
  **5.69 m** per pedal turn, **27.3 km/h** at 80 rpm.
- Tyres: 85 kg total on 35 mm tyres → **61 PSI rear, 55 PSI front**.
- Saddle: 82 cm inseam × 0.883 = **72.4 cm** from bottom bracket to saddle top.

All figures are friendly estimates, labelled as such in the app. Always
respect the maximum pressure printed on your tyre's sidewall.

## Design

A broadsheet newspaper layout — masthead, index nav, numbered sections,
ledger tables — in a warm editorial palette (ivory paper, espresso ink,
bronze, amber, terracotta) with Fraunces + Inter. Full-screen cinematic
intro with a spinning wheel (tap to skip, quick on return visits), a
3-step guided tour, AI-generated warm-editorial photography with slow
Ken Burns drift, and scroll-reveal animations. No emojis; inline SVG icons.

## Tech

- One self-contained `index.html` (plus two WebP photos, favicon, 404,
  robots, manifest, licence). No backend, no signup, no tracking.
- State lives in `localStorage` under `pedalkit_v1` (rides, ABC ticks,
  maintenance odometer, intro/tour flags).
- QA: 59/59 headless jsdom assertions (`qa-test.js`), `node --check`
  clean, zero uncaught JS errors.

## Run it locally

Open `index.html` in any modern browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Licence

MIT — see `LICENSE`.
