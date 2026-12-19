# submitting-android

Google Play Console submission reference for Claude Code / AI agents: testing tracks, review timelines, in-app products, and Play policy compliance (kept current with Google Play policy updates).

> **Credit:** this skill was created by **[Rahul Keerthi](https://github.com/rahulkeerthi)** and is published in
> [`rahulkeerthi/expo-toolkit`](https://github.com/rahulkeerthi/expo-toolkit/tree/main/skills/submitting-android) under the MIT License.
> This repository is a maintained copy by [@thisisfaizi](https://github.com/thisisfaizi): it pulls the
> original author's changes every week and adds my own updates on top. All credit for the original
> work goes to Rahul Keerthi. If you like it, star the [original repo](https://github.com/rahulkeerthi/expo-toolkit).

## Install

Copy or symlink `skills/submitting-android` into your skills folder:

```bash
git clone https://github.com/thisisfaizi/submitting-android-skill.git
ln -s "$PWD/submitting-android-skill/skills/submitting-android" ~/.claude/skills/submitting-android
```

## How this repo stays up to date

- The `upstream` branch holds the original author's files, unchanged.
- `main` = upstream + my changes. A weekly job merges new upstream commits into `main`.
- The original source and path are recorded in [`.upstream`](.upstream).

## Changes from the original

- Added the **Oct 29, 2026 Google Play policy update**: deadline calendar, restricted-permission table
  (location, contacts, local network, AppFunctions…), target API 36, 16 KB page size, memory and
  code-optimization quality rules, trader status, Japan payments authorization, eligibility-discount
  subscriptions and AI/agentic purchases.
- New file [`skills/submitting-android/references/play-policy-2026.md`](skills/submitting-android/references/play-policy-2026.md)
  with full policy detail and a pre-submission checklist.
- New file [`skills/submitting-android/references/store-art-and-icons.md`](skills/submitting-android/references/store-art-and-icons.md):
  Play icon and feature-graphic specs, the adaptive-icon safe zone, and engine notes (Unity 6.6 adaptive-only icons, AAB).
- New file [`skills/submitting-android/references/game-engine-release-builds.md`](skills/submitting-android/references/game-engine-release-builds.md):
  Unity/engine AAB builds, upload key outside the project with the password in the OS keychain, symbols upload,
  stripping exported-activity test extras from store builds, and Data safety for kids' apps with no INTERNET permission.
- References to other skills/scripts in `expo-toolkit` (e.g. `npm run` tools) are kept as written by
  the original author; they work if you also install [expo-toolkit](https://github.com/rahulkeerthi/expo-toolkit).
