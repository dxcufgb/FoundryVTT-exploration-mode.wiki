# Debug Recorder integration

[Dxcufgb's Debug Recorder](https://github.com/dxcufgb/FoundryVTT-debug-recorder) is a GM tool that records debug data into one file you can attach to a bug report. This page lists what this module adds to that file.

This integration is optional. When Dxcufgb's Debug Recorder is installed and the GM is recording, Exploration Mode adds a snapshot and breadcrumbs to the recording. They contain only counts, true/false values and the module's own fixed values. They never include token, actor, user, scene or feature names.

**Snapshot**

- `dnd5e`, `libWrapper`, `responsibleGM`, `isGM`
- `patches`: `libWrapper`, `manual`, `missing`, `movingNow`
- `activeScenes`
- `viewedScene` (null when no scene is viewed): `active`, `round`, `paused`, `phase` (`inactive` / `combat` / `paused` / `limited`), `combatRunning`, `participants`, dashes taken this round (`action`, `bonus`), `bonusAvailable`, `outOfMovement`, `spent` (flagged out of movement), `unknownSpeed`
- `dashPromptsPending`, `panelOpen`, `autoOpenPanel`

**Breadcrumbs:** `mode.start`, `mode.end`, `mode.pause`, `round.next`, `limit.cut`, `limit.error`, `dash.prompt`, `dash.choice`, `dash.take`, `movement.spent`, `combat.resume`, `app.render`

`limit.cut` fires on the moving player's client, so it only appears once the recorder collects from player clients (planned for v0.2).
