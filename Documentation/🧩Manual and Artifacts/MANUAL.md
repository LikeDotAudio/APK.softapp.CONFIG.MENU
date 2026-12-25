# CONFIG.MENU user manual

## Purpose
This repository is a pointer. It held a launcher tile named **Config Menu**. The retirement date of the tile is 2026-10-30.
No program runs from this repository.

## Before you start
- You need nothing from this repository to use the Scanalyzer.

## Start the Scanalyzer
1. Open the Launch Pad.
2. Select the **Scanalyzer** application.
3. Wait for the screen to show.

The name "Config Menu" did not describe a configuration screen. It opened the Scanalyzer.

## The screen you reach
![Scanalyzer application](../📸Shots/scanalyzer-app.png)

The picture shows the Scanalyzer with its public demo sample pack. This repository draws no screen of its own.

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| There is no **Config Menu** tile under this folder | The alias is retired | Open the Scanalyzer application tile. |
| An old bookmark to this folder gives a 404 page | The redirect page was removed | Bookmark the Scanalyzer page. |
| The Scanalyzer page gives a 404 page | The web front is not built on this server | Ask the operator to build the web front. |

## Restore the tile
CAUTION: A restore brings back a redirect to a build folder that is not in git. The redirect fails where the build did not run.

1. Read commit `38c457f` of this repository.
2. Restore `display.json` and `index.html` from that commit, if you accept the risk.

## Limits
- This repository has no code, no manifest and no page.
