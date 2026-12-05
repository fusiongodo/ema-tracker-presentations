# Rules for this repo

## veraltet/ is off limits

Everything under `veraltet/` is outdated (moved there on 5 Dec 2026). Do not read, list, search, link to or build on it. Only Alex looks at it and sorts it out; reading it is a waste of tokens.

The lock is enforced twice: `.claude/settings.json` denies reads there, and `.ignore` keeps searches out. Remove the lock only if Alex says so.

## Three presentations

| Folder | Presentation |
|---|---|
| `allgemein/` | The general presentation of the app and the project |
| `statistische-methodik/` | The statistical methods |
| `metaebene/` | The meta level: collaboration, the gUG, what contributors get out of it, funding |

Each folder has a `NOTIZEN.md`. It collects what Alex has said should go into that presentation, in his words, with the date. New material for a presentation goes there first. The form of the finished presentations is not decided yet.

## Concept first (Alex, 3 Dec 2026)

This repo is an outer ring. The concept lives in `../ema-ui-library/konzeption/` (start with its `README.md`); the prototype is `../ema-ui-library`. A presentation states nothing of its own about how the app works: it takes that from the concept and links to it. If a slide needs something the concept does not say, the concept is written first.

The meta level is organisational, not app concept. Its source is Alex himself, recorded in `metaebene/NOTIZEN.md`.

## Everything else

- Claude may commit and push in this repo.
