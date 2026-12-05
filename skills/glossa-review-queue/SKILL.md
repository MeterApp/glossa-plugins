---
name: glossa-review-queue
description: Work through Glossa's review task queue quickly and with good judgment — list_tasks, claim_tasks, then resolve_tasks (batch) or resolve_task for each kind (merge_review, merge_suggestion, translation_review, glossary_suggestion, rule_suggestion, audit_finding, learn_format), including the heuristics for keeping units merged versus splitting a key. Use for "work my Glossa tasks", "clear the review queue", "should these strings be merged"; do not use for pushing or pulling files (glossa) or running audits (glossa-audit).
---

# Ripping through the Glossa review queue

Glossa's AI decides most things alone and asks only when it is unsure. Each
question is a **task**. An agent with context about the product can resolve
most of them in seconds; the queue is designed for that.

## Loop

1. `list_tasks` (filter by `kind`, `locale`, `reason` ("split", "draft_check" or
   "pull_validation") or `status: open`, which includes
   tasks whose claim expired; highest priority first). Summarise the queue for the person: counts by kind.
2. `claim_tasks` for a batch (10–25) so no one else works the same ones.
   Several agents in parallel each claim their own slice: `locale: "de"` for
   one locale's translation reviews, `reason: "split"` for split reviews, or
   `ids` for tasks picked from `list_tasks`. Claims expire after 30 minutes;
   `release_tasks { ids }` hands back the ones you will not decide. `audit_finding` and
   `translation_review` tasks whose translation changed since they were filed
   are closed as stale on claim (`stale_closed`), so you only see live ones.
3. For each task read its `payload` and `keys` (the project, key and file
   path where a task's string is used, so you can open that code) and decide
   with the rules below; `get_unit` only when you need the other locales or
   the history. `get_unit` returns each key's original `source_text` alongside
   the unit's canonical `source_text`; `get_file_strings` calls the key's
   original text `key_source_text`. Check these for case or placeholder-name
   differences before splitting or keeping a merge. A null key source is a
   legacy key without its original text stored. Send the batch's decisions in one
   `resolve_tasks` call (up to 50: `{ decisions: [{ task, action, note, … }] }`;
   `resolve_task` for a single one). Each `note` says what you decided and
   **why in one sentence**. A failing decision does not stop the others: check
   `results` for `ok: false` and retry or report only those. Use `dismiss` only for tasks
   that are wrong or obsolete, not to skip hard ones.
4. When unsure after reading the evidence, leave the task open and list it for
   the person with the specific question. A wrong merge or rule is worse than a
   slow one.
5. Finish with a summary: resolved by kind, left for the person and why.

## Merge or split: the core judgment

A **unit** is one source string shared by every key that uses it. Ask: *would a
good translator ever translate these occurrences differently in any of the
workspace's locales?*

Keep merged / merge when:
- The source text and meaning are the same (same UI role: both buttons, both titles), even if keys differ (`common.save`, `settings.save_button`).
- Differences are only whitespace, trailing punctuation or capitalisation that the UI applies anyway — and the person's style allows it.
- The strings are long sentences with identical wording: context rarely changes their translation.

Split (`split_key`) / do not merge when:
- The same word plays a different part of speech or meaning: "Open" (verb, button) vs "Open" (adjective, status); "Post", "Order", "Share", "Back", "Free".
- Gender, number or case agreement differs by context: "New" for a feminine vs masculine noun in Spanish or French; "All" with different nouns in German.
- Length constraints differ (a tab label with `max_length` vs a sentence).
- One occurrence has placeholders, plural forms or markup the other lacks.
- The key's file comment or description says the context differs.

### What reaches the queue: merge_policy

The workspace's **merge_policy** (`get_workspace`) decides when a shared string
becomes a `merge_review`. With **exceptions** (default), clearly safe merges are
accepted silently, and a review opens only for a suspected conflict: code
context with different UI roles (priority 3), comments that describe different things or differently named placeholders (2), or an
ambiguous short label like "Charge", "Pending" or "Stop" (1). The payload's
`conflicting_key_ids` names the keys that differ, and `hint` says why.

- Settle a review with evidence: read each key's call site in the code (or
  its `code_context` in the payload). If they play the same role, record it
  with `set_key_context` and `keep_merged`. If they differ, `split` with no
  `key_ids`: only the conflicting keys get their own string, and the rest stay
  merged and keep sharing one translation. Every translation is copied to the
  split-off string. AI drafts are redone with its own context (AI credits in
  ai projects; agent projects get `retranslate_units` to translate with
  `submit_translations`); add `retranslate: false` to keep them as copied.
  Imported, reviewed, approved and human or agent translations are never
  overwritten by AI: each gets a `translation_review` task (reason `split`,
  counted in the result's review_tasks) to approve if it fits the split-off key or edit
  if it was only right for the other keys. If you already know the right
  wording for the split-off key (you just read its call site), pass it with
  the decision as `translations: { "de": "…", "fr": "…" }` (in the key's own
  placeholder names; `split_key` takes the same input): those locales are
  written as reviewed and file no split review, so only the locales you leave
  out come back to the queue. One invalid text (placeholders, max_length)
  refuses the decision with nothing split. When the split-off keys mean
  the same thing as each other (the iOS and Android twins of one fragment),
  add `together: true` so they move to one shared string instead of one each.
- Many reviews from one push of a web app's messages file usually mean its
  keys have no code context at all: run `npx @meterapp/glossa context` in the
  repository (next-intl and i18next call sites, no AI work), then
  `recheck_merge_reviews`. To stop it at the source, make the push workflow
  run `npx @meterapp/glossa sync --context`: new keys get their context before
  they are translated.
- After changing **merge_policy** or recording context for many keys, run
  `recheck_merge_reviews` (dry run first, then `dry_run: false`) to close the
  reviews the policy no longer files.
- Never change **merge_policy** without the person: **context_required** keeps
  new keys apart (more strings to translate), and **review_all** brings back
  every shared short label.

`merge_review` asks whether keys **already auto-merged** should stay together;
`merge_suggestion` proposes merging **near-duplicate** units. For
`merge_suggestion`, choose the better source wording as the survivor and check
that the translations you keep are the reviewed ones.

## Other kinds

- `translation_review`: compare source, translation, glossary and rules. Fix
  with `set_translation` and resolve, or mark it fine with `review_translations`
  and resolve. Check placeholders (`{name}`, `%@`, `%1$s`, ICU plurals), length
  and tone exactly. `payload.reason: "pull_validation"` means pull kept this
  translation out of a locale file; `payload.reasons` says why. Fix it with
  `edit` (or `retranslate`). `approve` only when the check is wrong about a
  number, URL or length; placeholder, ICU and format problems stay out of the
  file until the text changes, so `approve` is not among the task's `actions`
  and is refused (`not_waivable`). `retranslate` replaces only an AI
  draft: for an imported, reviewed, approved or human translation it is
  refused (`translation_protected`) and the task stays open; use `edit`.
  New tasks list only the actions that can work in `payload.actions`.
  A task about a plural string has `plural { categories, forms, missing }`:
  the CLDR categories the locale needs, the forms stored now and the ones it
  lacks ("plural needs the few, many forms for ru"). Resolve it with `edit`
  and `plural` holding the missing forms (`{ "few": "…", "many": "…" }`); the
  stored forms of the categories the locale needs are kept, and any form you
  do pass replaces the stored one. A stored form outside those categories (an
  imported `zero`) is kept only if you pass it again.
- `glossary_suggestion`: accept with `upsert_glossary_term` when the term is a
  product name, brand or domain term that must be consistent; reject generic words.
- `rule_suggestion`: accept with `add_rule` only when the rule is general,
  correct for the locale and backed by the examples in the payload; edit the
  wording first if needed. Rules change every future translation: when in doubt,
  leave it for the person.
- `audit_finding`: apply the proposed fix (`set_translation`, a rule or a
  glossary term) when the evidence is right; see `glossa-audit`.
- `learn_format`: see `glossa-formats` (`approve_format` after checking the template).

## Etiquette

- Resolve with reasons; they are the audit trail (`list_activity`).
- Never bulk-approve translations you have not read.
- Ask before accepting a rule or glossary term that changes the person's brand voice.
