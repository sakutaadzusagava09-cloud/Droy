# REZE — Development Roadmap

This roadmap separates the work into independent categories. It is intentionally ordered by dependency and effort: finish safe, visible changes first; do not start a large character or architecture rewrite before the app has a stable baseline.

## 1. Quick wins — do first

- [x] Establish a dedicated `reze-redesign` branch.
- [x] Set the product branding defaults and sidebar label to REZE.
- [x] Set the companion's displayed identity to REZE.
- [x] Add an idle reaction: after 60 seconds without interaction, the on-screen pet can briefly react and return to its docked position.
- [ ] Audit all user-visible Droy/Droy Agent labels and replace only product-facing labels with REZE. Keep package IDs, namespaces, attribution, license notices and upstream technical identifiers unchanged.
- [ ] Check app name, launcher label, notification labels and setup welcome text for consistency.
- [ ] Add a REZE-specific color/theme preset using existing theme infrastructure; do not rewrite the whole UI.
- [ ] Run the existing unit tests and Android build; fix only reproducible regressions.

## 2. Visual identity and interface

- [ ] Agree on the final REZE visual direction: dark/light palettes, typography, accent color, icon and spacing.
- [ ] Redesign the home/chat surface in small, testable screens.
- [ ] Redesign settings and onboarding to match the same visual system.
- [ ] Check layouts on narrow phones, large phones and system font scaling.

## 3. REZE character (2D first)

- [ ] Confirm the exact user-approved REZE reference image.
- [ ] Prepare a consistent 2D character asset set: idle, blink, happy, curious, thinking, working and interaction states.
- [ ] Preserve transparent backgrounds and consistent canvas/anchor positions.
- [ ] Integrate the character through the existing pet package/animation system.
- [ ] Verify that touch, dragging, docking and overlay permissions still work.

## 4. Animation and behavior

- [x] Existing idle reaction mechanism is present in the current branch (60-second idle threshold).
- [ ] Tune idle timing and prevent repetitive or intrusive reactions.
- [ ] Add distinct, non-looping reactions for tap, long inactivity, task start, task completion and error.
- [ ] Add reduced-motion and battery-friendly behavior.
- [ ] Test overlay behavior when the keyboard opens, the screen locks, an app is foregrounded and permissions are revoked.

## 5. Voice and personality

- [ ] Define REZE's tone, boundaries and response style.
- [ ] Configure the chosen TTS voice and language options.
- [ ] Test speech recognition, spoken replies and interruption behavior.
- [ ] Keep model/provider selection configurable; do not hard-code paid APIs or secrets.

## 6. Core assistant and integrations

- [ ] Preserve the upstream Droy agent/runtime capabilities.
- [ ] Verify chat, task execution, attachments, memory and Android accessibility flows.
- [ ] Verify permission explanations and privacy controls.
- [ ] Document known upstream limitations separately from REZE-specific issues.

## 7. Quality, packaging and release

- [ ] Build a debug APK and install it on a real Android device.
- [ ] Run smoke tests for first launch, chat, voice, pet overlay, background behavior and settings.
- [ ] Fix crashes and blockers before cosmetic polish.
- [ ] Produce a signed release APK only after the signing configuration is explicitly set up.
- [ ] Publish release notes, checksums and installation instructions.

## Working rules

1. Make changes on `reze-redesign`, never directly on the upstream/default branch.
2. One small change per commit where practical.
3. Do not claim a feature is complete until it is implemented and tested.
4. Do not replace the existing pet skeleton or animation system until the new REZE assets are ready.
5. Preserve upstream notices and comply with the repository's AGPL-3.0-only license and third-party licenses.

## Current focus

**First batch:** user-visible branding audit, app/launcher naming consistency, theme preset, then build and smoke-test. The custom REZE character and full interface redesign come after this baseline.
