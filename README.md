# Color Memory

Simon-style sequence game published at `/color-memory/` on DopaBrain.

## Current product

- Four-color sequence recall with three forgiving lives
- Progressive rounds, speed tiers, local records, and onboarding
- Keyboard, pointer, touch, sound, theme, and PWA support
- 12 locale bundles and four focused related game routes

## Advertising status

Ad loading, manual placements, interstitials, and rewarded scores are disabled while the site is under an invalid-traffic review that began on 2026-09-03. Restoring them requires a separate policy review and verified release.

## Analytics contract

Each private stage fires at most once per page view:

`color_memory_view -> color_memory_start -> color_memory_progress -> color_memory_complete -> color_memory_share / color_memory_related_click`

The events contain no color, sequence, round, score, level, time, result, error description, or URL. A share is recorded only after the native share or clipboard operation succeeds. Historical `engagement`, `game_start`, `game_over`, `page_engage`, traffic-quality, exception, and generic cross-promo events are excluded.

## Local run

Serve the repository root over HTTP and open `/color-memory/?lang=en`. The repository-level `verify:color-memory-suspension` command is the release gate for source mutations and mobile/desktop browser journeys.
