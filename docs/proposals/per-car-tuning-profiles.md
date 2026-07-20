# Proposal: per-car lateral tuning profiles

**Status:** design review — not yet built
**Author:** @kevin-david
**Target:** BluePilot (`bp-dev`); possibly generalizable to sunnypilot

## Problem

BluePilot exposes user-tunable lateral knobs (e.g. the Ford angle-mode
factors `FordLowSpeedFactor_ang` / `FordHighSpeedFactor_ang` /
`lane_change_factor_high_ang`, and their curv-mode `_curv` counterparts).
These are stored as flat, global Params. Anyone who moves one device between
two cars (e.g. Mach-E ↔ F-150) has to hand-re-tune every knob on each swap.

Stock openpilot doesn't have this problem because it exposes zero user-facing
lateral tuning — per-platform behavior comes from opendbc platform configs.
The gap exists *because* BluePilot made tuning a user preference without
making it per-car.

## Goals / non-goals

- **Goal:** device swaps between cars apply the right tuning with zero
  interaction.
- **Goal:** no changes to any existing reader or writer of the tuning keys.
- **Non-goal (MVP):** per-car storage for anything beyond tuning params.
  The selected driving model is the obvious next candidate but has an apply-
  timing constraint the tuning keys don't — see "Extension: per-car driving
  model" below.
- **Non-goal:** distinguishing two cars of the *same* platform (see VIN
  discussion below).

## Design: profile applier over unchanged flat keys

The flat keys stay the single source of truth for "active right now";
a small applier copies values in and out per car. Nothing downstream changes.

1. **Store:** one new param in `common/params_keys.h` (next to the knobs):

   ```c
   {"CarTuningProfiles", {PERSISTENT | BACKUP, JSON, "{}"}},
   ```

   JSON maps `carFingerprint → {param: value}`, e.g.
   `{"FORD_MUSTANG_MACH_E_MK1": {"FordLowSpeedFactor_ang": 1.05, ...},
   "FORD_F_150_MK14": {...}}`. The applier is knob-agnostic — it copies
   whichever keys a profile names, so the mechanism generalizes beyond the
   Ford angle knobs.

2. **Applier:** on fingerprint (natural hook: the card process), copy the
   matching profile's values into the flat keys with ordinary `params.put`.
   Fingerprinting runs every ignition, so car swaps apply the right profile
   with zero interaction — the MVP needs no UI at all.

3. **Write-back:** after a knob changes (settings page or live debug
   adjuster), save the current flat values into the profile for the current
   fingerprint. Write back **immediately** on change (not at ignition-off) —
   the flat key changed anyway, so "what you drove is what's saved" is the
   least surprising rule.

4. **Migration:** on first run with an empty profiles param, seed the current
   car's profile from the existing flat values so nothing regresses.

Why this storage works with existing machinery for free: Params files in
`/data/params/d/` are atomic (tmp-write + fsync + rename — safe against
mid-write power cuts), `PERSISTENT` survives reboots/branch swaps/re-flashes,
the `JSON` type gives parsed dicts in Python, and `BACKUP` means profiles
ride along in sunnylink settings backup/restore.

## Forced / manual fingerprints

No special-casing needed. A manual platform selection (`CarPlatformBundle`
from the vehicle selector, or the `FINGERPRINT` env var) stamps
`fingerprintSource = fixed` but still lands a normal platform name in
`CP.carFingerprint`, so profile lookup and write-back key identically to
auto-detected cars. A stale forced fingerprint after a car swap applies the
wrong profile — but that drive is already running the wrong platform config
entirely; profiles follow the fingerprint rather than second-guessing it.
If fingerprinting fails outright the candidate is `MOCK`, which never appears
in the profiles dict, so the applier no-ops — and the car isn't
lateral-controlling anyway.

## Alternatives considered

### Namespaced keys (`FordLowSpeedFactor_ang_<fingerprint>` + global fallback)

Rejected. Forces edits in every reader AND writer (`lateral_angle_ext.py`,
lateral settings pages, `settings_ui.json`, params migration), and
sunnylink's static schema can't render dynamic keys. More rebase conflict
surface for no gain.

### Keying profiles by VIN instead of `carFingerprint`

Rejected as the primary key. Mechanically trivial (`CP.carVin` is available
at the same hook), but the guarantees are asymmetric:

- The fingerprint always resolves — worst case is `MOCK`, and then the car
  isn't lateral-controlling anyway.
- The VIN comes from an active OBD query (`opendbc/car/vin.py`, 0.1s
  timeout, 2 retries) that can transiently return `VIN_UNKNOWN` on a cold
  ignition while the car still fingerprints and drives fine. A VIN-keyed
  applier would silently apply nothing that drive, and immediate write-back
  would then save tuning under the `"000...0"` key, quietly forking the
  profile.
- `SKIP_FW_QUERY` / sim paths have no VIN at all.
- The FW-cache path refuses to cache an unknown VIN, so only cold-query
  ignitions are exposed — but those are exactly where the timeout race
  lives.

VIN only pays off when two same-platform cars share one device. If that need
ever materializes, the compatible extension is VIN-keyed *sub*-profiles under
the fingerprint key, with fingerprint-level values as fallback — a missed
VIN query then degrades to "right platform, shared tuning" rather than "no
profile".

## Extension: per-car driving model (v2, not MVP)

Different cars genuinely want different models (e.g. the BluePilot
recommended settings suggest legacy WD40 for smaller vehicles and WD40 /
Notre Dame for the large ones), so per-car model selection is a real use
case. Mechanically it fits the design as-is: the applier is knob-agnostic,
and `ModelManager_ActiveBundle` is just another param a profile could name
(a JSON bundle object rather than a scalar, which the copy doesn't care
about).

What keeps it out of the MVP is apply timing, not storage. The tuning keys
are re-read continuously while onroad (that's what live debug adjustment
relies on), so applying them at fingerprint time takes effect the same
drive. `modeld` instead reads the active bundle **once, in its constructor
at process start** (`sunnypilot/modeld_v2/modeld.py`), and modeld starts
onroad — concurrently with the card process fingerprinting. An applier
writing `ModelManager_ActiveBundle` at fingerprint time races that read,
and restarting modeld mid-drive to pick up the new value is not acceptable
(no model output until reinit). The honest behavior is: after a car swap,
the per-car model lands one ignition late; every subsequent ignition is
correct.

Two softeners:

- `validate_active_bundle()` already degrades safely — if a profile applies
  a bundle whose artifacts aren't on disk (cache cleared, never downloaded
  on this device), it resets to the stock model rather than wedging modeld.
- Both cars' bundles stay in the local model cache once downloaded, so in
  steady state the swap lag is the only cost, and only on the first drive
  after a swap.

Also worth noting: `ModelManager_ActiveBundle` is `PERSISTENT` but
deliberately **not** `BACKUP` (bundles reference locally downloaded
artifacts), so a profile that includes it would make model choice ride
sunnylink settings backup indirectly. That's probably fine — the
missing-artifacts path degrades to stock — but it's a behavior change to
call out if/when this extension lands.

## Testing

- Unit tests: applier (hit/miss/MOCK), write-back, empty-store migration
  seeding.
- On-device: tune car A, swap device to car B, tune, swap back — both cars
  retain their values with no manual steps.

## Estimated lift

~100–150 lines + tests (applier, write-back, migration).

## Open questions

- Exact hook point in the card process for the applier.
- Should the settings UI surface profiles at all in the MVP (e.g. a "reset
  this car's profile" action), or stay UI-less until requested?
