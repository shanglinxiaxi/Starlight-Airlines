# Delta AimLab — Product Requirements (iOS First)

## Product definition
A no-advertising, iOS-first, Delta Force Mobile-specific training and analysis companion. This is not a generic aim trainer and must not ship generic placeholder weapons, maps, recoil curves, or invented "optimal" settings.

## Non-negotiable requirements
- No advertisements, sponsored placements, affiliate links, ad SDKs, tracking-based monetization, or promotional banners. No ads in any screen, report, or notification.
- Use Delta Force Mobile's actual weapon, attachment, optic, ammunition, map, mode, and point-of-interest taxonomy. Keep PC data separate; never silently mix PC and mobile values.
- Data must be season/build/region/platform scoped. Every record carries source URL, capture date, game build/season, region, platform (iOS/Android), verification method, confidence, and review state.
- Never label community or inferred data as official. Show provenance and mark unverified values as pending.
- No game memory reading, code injection, anti-cheat bypass, input automation, or control of live matches. Analyze user-imported screenshots/videos or explicitly authorized capture only.
- Offline-first. Core practice, saved profiles, analysis, and history work without network.

## Core training capabilities
1. **Recoil / trajectory analysis**
   - Extract shot impacts from target-wall screenshots or video frames; calibrate target plane and scale where possible.
   - Plot per-shot impact coordinates, vertical climb, horizontal drift, grouping ellipse, dispersion, first-shot deviation, burst-to-burst variance, and recovery.
   - Separate weapon base behavior from attachment, ammo, optic, stance, distance, and firing-mode effects.
   - Compare measured player compensation against the weapon's observed recoil path. Do not claim exact hidden recoil values unless directly measured or sourced.
2. **Position / 身位 analysis**
   - From user-provided footage or stills, identify standing/crouching/prone state when visible, left/right peek, shoulder exposure, head/torso exposure, cover edge, distance to cover, angle to threat, and time exposed.
   - Provide a frame-by-frame exposure timeline and annotated review snapshots.
   - Distinguish measurable visual observations from tactical interpretation; give confidence and allow correction.
   - Avoid claiming exact hitbox or enemy line-of-sight where occluded or not inferable.
3. **Delta Force Mobile-specific practice**
   - Training presets mapped to actual game weapons, attachments, optics, firing modes, and ranges.
   - Scenario presets mapped to actual game maps and named locations/lanes/cover positions, versioned by season.
   - Practice drills: recoil control, burst discipline, tracking, target transition, peek timing, stance transitions, and distance-specific engagement.
4. **Personal optimization**
   - Store device model, refresh rate, touch sampling when known, control layout, sensitivity values, ADS/hip-fire settings, gyro settings, weapon build, and game version.
   - Compare repeated trials; rank settings only after minimum sample thresholds and repeatability checks. Report confidence intervals and avoid overfitting to one session.

## iOS UX priority
- First screen: choose mode (烽火地带 / 全面战场), weapon, build, map, location, range, and drill.
- Training screen: clean full-screen target range with no ads or unrelated content.
- Analysis screen: recoil path overlay, grouping map, body-position/exposure timeline, and before/after comparison.
- Library: actual Delta Force Mobile catalog with season/platform filters and source/verification badges.
- History: trials, settings snapshots, trend charts, export.
- Import: Photos/files video and screenshot import. Do not assume iOS can freely capture another app's screen in the background; validate ReplayKit/system constraints and provide import as the reliable path.

## Data model
Use separate entities for Weapon, Attachment, Optic, Ammo, WeaponBuild, Map, MapLocation, RangePreset, RecoilObservation, PositionObservation, DeviceProfile, SensitivityProfile, TrainingTrial, and SourceRecord.
All gameplay data must include platform, region, game_build, season, source_record_id, observed_at, verification_state, and confidence where applicable.
Keep raw source snapshots immutable; normalize into versioned records. Never overwrite a prior season's data.

## Data sourcing and validation
- Prefer official in-game inspection, official patch notes, and official publisher material.
- Community databases can be used as secondary references only, with explicit attribution and independent in-game verification before marking validated.
- Candidate reference sources identified during initial research:
  - DFTTK weapon/build/ballistics reference: https://dfttk.com/demolition/library and https://dfttk.com/demolition/builder
  - DFLoadout map points reference: https://dfloadout.gg/zh
  - Official App Store game listing: https://apps.apple.com/cn/app/id1642894547
  - TapTap training-range guide (stance and weapon testing context): https://www.taptap.cn/moment/555488055432054519?group_id=531928
- These sources are discovery leads, not blanket proof that all data is current or specific to the mobile build. Validate game version, region, and mobile/PC parity before import.
- Respect source terms, licenses, copyright, and rate limits. Do not redistribute proprietary game art or assets without permission.

## Acceptance criteria for first usable iOS beta
- No ad-related SDK, dependency, UI, network request, or monetization code.
- User can select an actual Delta Force Mobile weapon/build and run a controlled practice drill.
- User can import a screenshot/video and see a recoil trajectory/grouping analysis with confidence and limitations.
- User can review a clip and annotate stance/peek/exposure observations frame by frame.
- All records are versioned and traceable to sources; unsupported values remain visibly unverified.
- Offline practice and history work in airplane mode.
- Tests cover trajectory extraction, coordinate calibration, confidence scoring, data-version separation, and position-observation review.
- CI builds the iOS app; device testing is required before claiming iOS release readiness.

## Initial implementation order
1. iOS app shell and no-ad policy checks.
2. Delta Force Mobile catalog schema and source/provenance pipeline.
3. Recoil/trajectory screenshot analysis.
4. Video review and position/身位 annotation.
5. Practice drills tied to actual weapon/build/map/range records.
6. Repeatability scoring and personal optimization.
