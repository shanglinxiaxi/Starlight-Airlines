# Delta AimLab — Product Requirements (iOS First)

## Correct product definition
Build a standalone, offline, single-player tactical FPS training game for iPhone, modeled specifically around the handling, weapon ecosystem, map knowledge, and combat-training needs of Delta Force Mobile. The player launches the app and directly plays in first person. This is NOT a video-analysis companion, not a screen-overlay helper, and not a generic aim trainer.

The product is an original training game, not a modified or repackaged Delta Force client. Use verified Delta Force Mobile gameplay facts and data where lawfully available. Do not copy proprietary source code, extract game assets, redistribute protected models/audio/UI, or reproduce protected maps/assets wholesale without permission. Recreate training spaces and scenarios with original assets and legally usable references.

## Non-negotiable requirements
- Absolutely no ads: no ad SDK, sponsored placement, affiliate links, promotional banners, ad tracking, or advertising network requests.
- iOS first. Design for touch controls and current iPhone hardware. Keep the simulation architecture portable for Android later.
- Fully playable single-player experience; core training and saved progress work offline.
- Use Delta Force Mobile-specific weapon names, categories, attachments, optics, firing modes, maps, modes, and gameplay values only when verified for the correct mobile region/build/season. Never silently substitute PC values.
- Every sourced gameplay value records source URL, capture date, region, platform, game build/season, verification method, confidence, and status. Unverified values remain clearly marked; do not invent optimal values.
- No connection to live Delta Force matches, no game memory reading, code injection, anti-cheat bypass, or automation of the original game.
- Respect intellectual property, source terms, licenses, and rate limits. Do not redistribute proprietary game assets without permission.

## Player experience — direct play, not video upload
1. Launch directly into a playable first-person training environment.
2. Touch joystick movement, swipe-to-look, aim, fire, reload, weapon switch, optic/ADS, crouch, prone, jump/vault where appropriate, and left/right lean/peek.
3. Select a Delta Force Mobile weapon and verified attachment build before entering the range.
4. Train against stationary, moving, reactive, and timed targets; add controlled AI opponents/bots for tactical drills.
5. Run repeatable drills in original training spaces inspired by the tactical geometry and engagement distances of Delta Force Mobile maps.
6. The game itself records every shot, hit/miss, aim movement, stance transition, peek, exposure interval, range, and target response. No video upload is required.

## Real-time recoil and trajectory analysis
- Simulate each supported mobile weapon's verified recoil behavior, spread, rate of fire, projectile/impact behavior, and attachment effects.
- Record per-shot impact coordinates and time; compute vertical climb, horizontal drift, grouping ellipse, dispersion, first-shot deviation, burst variance, recovery, and player compensation.
- Display a live or post-drill trajectory trace and explain where player input diverged from the measured weapon pattern.
- Keep measured in-game observations distinct from sourced game stats and from simulation approximations.
- Calibrate simulated recoil against repeatable reference tests. Do not claim exact equivalence until validated.

## Real-time stance, peek, and exposure analysis
- Track the player's own stance (standing/crouching/prone), left/right peek, movement, cover relationship, visible body exposure, time exposed, and firing accuracy while exposed.
- Score cover discipline, peek duration, re-peek repetition, exposure-to-hit ratio, and target acquisition after a peek.
- Use the game's own geometry and character rig to calculate exposure in the simulation. Clearly label tactical scores as training metrics, not claims about the original game's hidden hitboxes.
- Include drills for shoulder/angle management, stance changes, cover transitions, and firing from cover.

## Delta Force Mobile-specific content
- Weapon library: actual mobile weapon catalogue, class, firing modes, verified stats, and version history.
- Gunsmith: actual mobile attachments, optics, ammunition and legal combinations, with build comparison.
- Maps: actual mobile map names, modes, named regions, routes, cover types, engagement lanes, and distance bands, with platform/season provenance.
- Scenarios: map-specific training exercises for close, medium, and long range; recoil control; burst discipline; tracking; target transition; peek timing; and movement-to-fire.
- Keep Warfare and Operations data separated where their balance/rules differ. Keep regional/mobile build differences explicit.

## iOS screen and controls
- Landscape-first first-person gameplay; responsive touch layout and adjustable HUD.
- Customizable joystick, fire/ADS/reload buttons, sensitivity, gyro, ADS multiplier, and button layout.
- Training pause panel, weapon/build selection, drill selector, and result panel.
- No webview ads or promotional content. Offline-first local profile and trial history.
- Use original, optimized assets and a rendering pipeline appropriate for iPhone thermal and memory limits.

## Data model
Weapon, Attachment, Optic, Ammo, WeaponBuild, Map, MapRegion, EngagementLane, CoverPoint, DrillScenario, AIProfile, RecoilProfile, DeviceProfile, ControlProfile, SensitivityProfile, ShotEvent, AimSample, StanceEvent, ExposureEvent, TrainingRun, SourceRecord.
All sourced gameplay data must include platform, region, game_build, season, source_record_id, observed_at, verification_state, and confidence where applicable. Preserve immutable source snapshots and versioned normalized records.

## Data sourcing and validation
- Prefer official mobile in-game inspection, official mobile patch notes, and publisher materials.
- Use community databases as secondary discovery/reference sources only. Verify mobile vs PC, region, season, and build before import.
- Initial discovery leads:
  - Official Delta Force mobile launch/content announcement: https://www.playdeltaforce.com/en/m_detail.html?content_id=398acb0aa0a65a4552a824eaf4b25e64fe1e&father_content_id=398acb0aa0a65a4552a824eaf4b25e64fe1e
  - Official mobile App Store listing: https://apps.apple.com/us/app/delta-force/id6451399877
  - DFTTK reference: https://dfttk.com/demolition/library and https://dfttk.com/demolition/builder
  - DFLoadout reference: https://dfloadout.gg/zh
- These are discovery leads, not proof that all data is current or mobile-specific. Validate each data record independently.

## First playable iOS beta acceptance criteria
- Installs and launches on iPhone; enters a playable first-person single-player range.
- Player can move, look, aim, fire, reload, change stance, and peek using touch controls.
- At least a small, verified set of Delta Force Mobile weapons and attachment combinations is implemented; no invented placeholder data presented as real.
- Targets react to hits; every shot is logged and a recoil/trajectory report is generated automatically.
- Player stance and exposure are tracked during play and shown in a drill score.
- One original training environment includes lanes, distance markers, and cover positions based on verified reference dimensions/relationships where available.
- No ad-related SDK, dependency, UI, network request, or monetization code.
- Offline play and history work in airplane mode.
- Automated tests cover recoil determinism, shot event recording, stance/exposure calculation, weapon-data version separation, and save/load.
- CI produces an iOS build artifact where signing permits; actual device testing is required before claiming release readiness.

## Implementation order
1. Replace companion-app assumptions with a playable iOS FPS game architecture and touch-control prototype.
2. Implement player controller, camera, weapon handling, firing, reload, targets, and shot-event recording.
3. Implement data-driven Delta Force Mobile weapon/attachment catalogue with provenance.
4. Implement deterministic recoil profiles and live trajectory analysis.
5. Implement stance, lean/peek, cover, and exposure scoring.
6. Build map-specific original training environments and AI drills.
7. Add sensitivity/device calibration, progression, and cross-version regression tests.
