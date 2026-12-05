---
name: glossa-store-listings
description: "Work on App Store and Google Play listings, search keywords and other marketing copy that each locale adapts for its own market instead of translating — Glossa's adapted files (fastlane metadata by default): see every locale side by side with get_file_strings, edit the source with set_source_text, keep, rewrite or let Claude carry a change into each locale with propagate_source_change, write per-market keywords with submit_translations, and mark which files are adapted with set_file_localization. Use for \"update the English description and keep the others\", \"change a sentence in every locale's listing\", \"rework the Japanese keywords\", \"make our marketing pages localized per market\"; do not use for ordinary UI strings (glossa, glossa-fill-translations) or unknown file formats (glossa-formats)."
---

# Store listings and keywords: adapted files

App Store keywords should differ by country, because people search for
different words. A listing's description leads with what that market cares
about. So these texts are **adapted**, not translated: the source locale
(usually English) is the baseline everyone iterates on, and each locale keeps
its own wording.

In Glossa each file has a `localization`:

- `translate` (default): strings are shared by source text across the
  workspace and translated again when the source changes.
- `adapt`: every locale is written for its market. Each key has a string of
  its own, a source change **never** replaces a locale's text (the locale is
  marked **behind** the source instead), AI only fills locales that have
  nothing yet and writes for the market, and store limits (`max_length`) are
  enforced on every write (`too_long`).

fastlane metadata (`fastlane/metadata/<locale>/*.txt`, one file per field) is
adapted by default and read as one string per file. Store limits come with it:
name and subtitle 30, keywords 100, promotional text 170, description and
release notes 4000; Play title 30, short description 80, changelogs 500. URL
and category files are skipped.

## Set up (once)

1. `list_files` for the project. Adapted files show `localization: "adapt"`.
2. Not pushed yet? Push the source locale's folder first, then the rest, so
   each market's existing text is imported as its own:
   `glossa push fastlane/metadata/en-US` then `glossa push fastlane/metadata`.
   Fastlane spells locales like `de-DE` and `ja`; if the project's target
   locales differ (`de`), add `locale_aliases` with `update_project` (the push
   warning names the mapping).
3. Any other file to adapt (a marketing page, a promo strings file):
   `set_file_localization` with `paths` (patterns from `list_files`, or globs
   like `web/content/**`) and `localization: "adapt"`. Its keys move onto
   strings of their own and keep their translations. Ask the person first:
   the setting changes how every future push treats the file. In
   `.glossa.json`, an entry `{"source": "…", "localization": "adapt"}` does the
   same on push.

## Look before editing

`get_file_strings` (no `paths`: every adapted file of the project) returns each
string with the source text, its length and `max_length`, and per locale the
text, length, status, `over_limit`, and `behind` with `written_for` (the source
that locale was written for). Use `include_text: false` for a quick overview,
`keys` (`["keywords"]`) or `locales` to narrow it, `only_behind: true` for what
still needs a decision. Read it before proposing changes, so every locale is
edited with the others in view.

## Change the source, keep or carry it

1. **Edit the source** with `set_source_text`: `edits` of `{path, key, text}`
   (path is the file's pattern or its source path). Show the person the new
   text first; it is their listing. Every locale keeps its text and becomes
   behind. The repo is not changed yet.
2. **Decide per locale**, after showing the person what you plan:
   - The change doesn't matter for that market: `propagate_source_change` with
     `action: "keep"` (scope with `locales`, `keys`, `paths`).
   - You write the new texts (best when you know the market or the person
     gave wording): `submit_translations` with `overwrite: "all"`. A new text is
     up to date by itself. Stay within `max_length`.
   - Let Claude make the smallest matching edit in each locale:
     `propagate_source_change` with `action: "ai"` and optional
     `instructions`. It runs as a job (`get_job`), uses AI translation credits
     (say how many translations first), keeps each market's own wording and
     keywords, and flags anything unsure or over the limit as `needs_review`
     with a task.
3. **Write it to the repo**: `glossa pull` writes the edited source file and
   every locale (`pull_file` per locale over MCP), then commit. Until the
   source is pulled, pushing the old source fails with
   `source_edited_in_glossa`; pull first rather than passing
   `overwrite_source_edits`, which would discard the edit.

## Keywords

A keywords field is a comma-separated list of search terms for that store and
market, up to 100 characters. Don't translate the English list term by term:
propose what people in that country search for (local words for the
category, common spellings, competitor-adjacent terms the person approves),
and check the length in `get_file_strings`. Write them with
`submit_translations` (`overwrite: "all"`).

## Things to know

- Pushing a locale's file that still holds its old text leaves it behind; a
  file with new wording (a hand edit in the repo) is imported, even over
  reviewed text, but an older copy of the file never undoes newer work.
- `list_stale_translations` shows adapted keys with `behind` per locale;
  `pending` stays true until each one is settled.
- Release gate: `glossa check` counts missing adapted strings like any other.
