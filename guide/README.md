# User guide

How to use Magic Session Planner, with screenshots of the current app.

- [English](./en/README.md)
- [Italiano](./it/README.md)

## How the screenshots are made

Screenshots are not taken by hand. The app's Android device E2E job (Maestro on an emulator, against the real API and a PostGIS database) captures them while it drives the app, and uploads them as the `guide-screenshots` artifact of the `E2E Android` workflow. The job uses an E2E build in which only the Google account picker is replaced by a test token from the API E2E server; every screen shown is the real app. The data shown is test data (player "Jace").

To refresh them after a change to the app, download the artifact of the latest successful run on `dev` and replace the files in `images/` (`guide-NN-name.png` → `NN-name.png`). Update the guide together with each roadmap step that changes what users see.

Current screenshots: app `dev` after the discovery release (step 4, 3 December 2026), English UI. Screenshots 06-09 come from the hosting flow, with venue address lookups answered by the E2E server's fixture geocoder; 10 comes from the discovery flow, with the emulator at Milan. 03 shows Discover before a search (its flow has no published game yet).
