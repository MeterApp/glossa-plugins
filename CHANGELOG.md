# Changelog

## 0.28.0 — 2026-12-25

- `glossa-billing` explains the shared Free allowance: the free AI words are one monthly allowance per person across the Free workspaces they created (`usage.ai_words.shared`).

## 0.27.0 — 2026-12-25

- Automatic translation is the starting point: the `glossa` skill leaves new projects in `ai` mode unless the person asks for an agent to translate.
- Existing translated files are imported before anything is translated (`translate: false`, then the files, then `translate`), so AI words go only to what is missing.
- At the monthly word limit the skills hand the person the `checkout_url` from the result first, and offer to translate the rest with the agent second.
- `glossa-billing` says members are unlimited on Free.

## 0.26.1 — 2026-12-23

- The `glossa` skill points apps whose text is still in the code to the new [Next.js guide](https://getglossa.dev/docs/nextjs?ref=plugin).

## 0.26.0 — 2026-12-20

- Google Antigravity: the plugin installs with `agy plugin install https://github.com/MeterApp/glossa-plugins`. A native `.antigravity-plugin/plugin.json` (display name, description, logo, suggested prompts) and `mcp_config.json` connect the same hosted `glossa` MCP server with the same browser sign-in. No skill, tool or sign-in change for other hosts.

## 0.25.0 — 2026-12-10

- The plugin connects only the `glossa` MCP server: the `glossa-catalog` server is gone (prices and checkout links come from the signed-in server or the pricing page).
- Skills use MCP tools only: no CLI (`npx @meterapp/glossa`), REST, API key or CI instructions. The `glossa-setup` skill now covers connecting the MCP server and sign-in problems; terminal and CI setup lives in the docs.

## 0.24.2 — 2026-12-05

- Clarify how plural edits work in the review queue and fix the store-listings skill's YAML description.

## 0.24.1 — 2026-12-05

- Move contributor instructions out of the published package to meet Claude directory file rules.

## 0.24.0 — 2026-12-03

- `glossa-review-queue`: a split can carry the wording you decided. `split_key` and the `merge_review` `split` decision take `translations: { locale: text }`; those locales are written as reviewed (checked like `submit_translations`) and file no `split` review, so only the locales you leave out come back to the queue.

## 0.23.0 — 2026-11-24

- `glossa-review-queue`: parallel agents claim their own slice of the queue. `claim_tasks` takes `locale` (only that locale's translation reviews and audit findings) and `ids` (only the tasks named, up to 50, e.g. picked from `list_tasks`). `list_tasks` takes `locale` too, and `status: open` now includes tasks whose 30-minute claim expired (they were invisible until someone called `claim_tasks`).

## 0.22.0 — 2026-11-21

- `glossa-fill-translations` records length limits from the code: `set_key_context` items take `max_length` (code points) for a meta title, a meta description or a narrow button. It only tightens the string's limit (a unit is shared, so the tightest wins; a store limit is never loosened). AI drafts already over it are translated again within it; reviewed, approved or imported translations over it are kept and get a `translation_review` task. `npx @meterapp/glossa context` (CLI 0.12.0) sends 60 for a page metadata title and 160 for a metadata description, also for keys whose context is already recorded (limit only, their context stays).

## 0.21.0 — 2026-11-17

- New `glossa-store-listings` skill for adapted files: content each locale writes for its own market (App Store and Play listings, search keywords, marketing copy). fastlane metadata is read as one string per file with its store limits and is adapted by default; `set_file_localization` adapts any other file. `get_file_strings` shows every locale side by side with lengths, limits and which locales are behind the source; `set_source_text` edits the source from a chat; `propagate_source_change` keeps each locale's text or lets Claude make the smallest edit that carries the change over. Store limits are enforced (`too_long`).

## 0.20.0 — 2026-11-11

- `glossa-setup` shows how to pull when translations are ready instead of on a schedule: a project webhook (`create_webhook`, CLI 0.11.0 `glossa webhooks create`) sends `translations.ready` to GitHub's `repository_dispatch`, and the sync workflow runs on `types: [glossa.translations.ready]`.

## 0.19.0 — 2026-11-10

- `glossa-setup`, `glossa-fill-translations` and `glossa-review-queue` use `npx @meterapp/glossa sync --context` (CLI 0.10.0): the push creates keys with `push_file` `translate: false`, `glossa context` records their call sites, then `translate` runs with that context in the prompt, so fewer strings come back for review.

## 0.18.0 — 2026-11-10

- `glossa-fill-translations` and `glossa-review-queue` record code context in bulk with the CLI's new `npx @meterapp/glossa context` (CLI 0.9.0): it scans a next-intl or i18next codebase for literal key call sites and sends them with `set_key_context` for the keys that have none, never redoing a translation. The new `list_keys` op (`without_context: true`) lists the keys still without context.

## 0.17.3 — 2026-11-09

- The billing skill says what now happens: a plan's AI-word allowance stops AI translation, and unfinished jobs wait for the 1st or an upgrade.

## 0.17.2 — 2026-11-08

- The plugin ships only file types the Claude plugin directory accepts from organizations that are not Verified: the SVG logo is gone, and Codex and Cursor show the same PNG logo as the directory listing. No skill, tool or sign-in change.

## 0.17.1 — 2026-11-05

- The listing icon is back in the plugin (a 1024 px square PNG rendered from the logo) and the Claude Code manifest names it with `icon`, together with `privacyPolicyUrl`, `termsOfServiceUrl` and `supportUrl`. Anthropic's directory reads those five fields from `plugin.json` for the listing and looks nowhere else; without them the listing had no icon and the directory warned about the missing privacy URL. Claude Code ignores the fields at load time and `claude plugin validate` accepts them. The directory's scan accepts complete PNG images, so the icon no longer counts as a gap in its inventory. 0.16.1 and 0.17.0 had removed them.

## 0.17.0 — 2026-11-05

- Sign-in is OAuth only on every host. The Claude Code plugin no longer has an API key option or sends a key header; its MCP servers are the same as `.mcp.json`. If you saved a key in the plugin before, Claude Code stops sending it: open `/mcp`, choose `plugin:glossa:glossa` and sign in with your browser. On a machine without a browser, run `npx @meterapp/glossa login --no-browser` or add the server yourself as the [MCP docs](https://getglossa.dev/docs/mcp?ref=plugin#manual) show. Keys for scripts and CI are unchanged.
- The Claude manifest drops the listing URLs Claude Code's plugin schema does not define; they stay in the Codex manifest and the directory listing.

## 0.16.1 — 2026-11-05

- The plugin ships no binary file. The Claude directory's scan cannot read a PNG, so the listing icon the plugin carried showed up as a gap in the scan's inventory of what the plugin ships (INVENTORY_GAPS); the directory took the icon at the first submission and ignores the file afterwards, so it is gone. Every file in the plugin is UTF-8 text.

## 0.16.0 — 2026-10-30

- AI audits (`run_audit`) have a monthly limit on every plan (Free 3, Cloud 30, Enterprise 300; `limits.ai_audits_per_month` in `get_pricing`, `usage.ai_audits` in `get_account`). Past it `run_audit` returns `402 audit_limit` with the reset date and the upgrade. `glossa-audit` prefers the inline agent audit, which is free and unlimited, and checks the count before a `run_audit`; `glossa-billing` explains the limit.

## 0.15.0 — 2026-10-28

- `glossa-billing` estimates a translation before it runs (`estimate_translation`: AI-translated words and strings per locale against this month's budget) and manages the workspace's AI budget (`get_ai_budget`, `set_ai_budget`: a monthly word cap, alerts at 50/80/100% and keep, queue or agent at the cap). A translate held by the budget returns `held`; a push returns `translate_held`.

## 0.14.0 — 2026-10-28

- New pricing: Free, Cloud and Enterprise, metered in AI-translated words (source words × locales, once per string and language). Hosting, edits, reviews, retries and reused strings are free. `glossa-billing` reads `included.ai_words_per_month` and `usage.ai_words`, and buys `cloud` (the old `pro` and `team` names still work).

## 0.13.2 — 2026-10-26

- The plugin ships no scripts: the structure validator runs in Glossa's own repository before every publish, and this repository's CI runs `claude plugin validate`, including the directory profile.
- No file names the variable a CI job keeps its Glossa key in any more; `glossa-setup` links the CLI docs for it.

## 0.13.1 — 2026-10-26

- The listing icon is found where the Claude directory looks for it by default, so no manifest names it any more.
- Author and marketplace owner read "Glossa by Meter". The plugin's install id stays `glossa`.
- `glossa-setup`: the CI section says in prose how the workflow gets its Glossa key from the CI's secret store and links the docs for the full mapping; no example interpolates a key.
- Skill wording: values are set, sent or included, a phrasing the Claude directory's scan no longer reads as a credential.

## 0.13.0 — 2026-10-23

- Exception-based merge review: the workspace's **merge_policy** (**exceptions** by default, **review_all**, **context_required**) decides when keys sharing a string need a person. Safe merges are accepted without a task; a `merge_review` names its `conflicting_key_ids`, and `split` without `key_ids` splits only those. `recheck_merge_reviews` re-applies the policy to the open queue. The `glossa-review-queue` skill settles reviews with code context.

## 0.12.0 — 2026-10-22

- Claude's translations read the keys' code context, and every AI translation stores the model's `confidence`, `context_quality` and, when context was weak, `context_needed` (the question that would settle it). `list_weak_context` lists those strings with their keys; `set_key_context` takes `retranslate: true` to redo the drafts with the new context. `glossa-fill-translations` works the weak-context list.

## 0.11.0 — 2026-10-22

- The marketplace is now named `glossa`, so it can be added next to other Meter marketplaces: install with `/plugin install glossa@glossa` (Codex: `codex plugin add glossa@glossa`), or in one step with `/plugin install glossa --marketplace MeterApp/glossa-plugins`.
- A square PNG listing icon for the plugin directory, and the README says what the plugin sends to and fetches from Glossa.

## 0.10.0 — 2026-10-21

- Source-code context: `set_key_context` records where keys are used (usages with path, line and code excerpt, UI role, screen, note) and rates each key strong, weak or missing. `glossa-fill-translations` records it for every key it translates; `list_missing_translations` and `get_unit` return `key_id` and the recorded `code_context`.

## 0.9.0 — 2026-10-21

- New `glossa-app-reviews` skill: store an app's App Store and Google Play reviews per language with `import_app_reviews` (idempotent by store review id), see which languages have them with `get_app_review_stats`, and read them with `list_app_reviews` (filter by locale, store, rating, text or date) before writing or translating store listings and marketing copy. `delete_app_reviews` removes them. `list_missing_translations` reports a project's review counts per locale in its first-page `context.app_reviews`.

## 0.8.0 — 2026-10-19

- `glossa-audit` audits inline when the codebase is in view: `list_translations_for_audit` returns a locale's existing translations with their keys, file paths, glossary, rules and flags (placeholder_mismatch, glossary_miss, same_as_source, short_label, fragment, no_context); the agent reads the call sites, fixes drafts with `submit_translations`, and adds rules and glossary terms only after the person approves the wording. It files no review tasks. `run_audit` remains for chats with no codebase.

## 0.7.0 — 2026-10-19

- Stale translations: when a push changes what a source string says, the key's old translations are stale. `push_file` reports them under `stale` (keys changed, translations being redone or kept for review, target-file entries refused because they still hold the old wording). The new `retranslate_stale` project setting (default on) translates them again; off keeps the old wording as `needs_review` with a `translation_review` task. `list_stale_translations` lists changed keys and each locale's state, and `list_missing_translations` shows a changed key's `previous_source_text`.

## 0.6.0 — 2026-10-19

- Cancel queued or running jobs with `cancel_job` or `glossa cancel <job-id>`. Completed work remains in place; the main skill includes the new terminal `cancelled` status.

## 0.5.0 — 2026-10-18

- Workspaces are shared: roles (viewer, member, admin, owner), teams and per-project sharing. The `glossa` skill explains `get_account`'s role, `list_members`, `list_teams`, `create_team`, `list_project_access`, `set_project_visibility`, `share_project` and `unshare_project`, and the new `403` cases (`required_role`, `dashboard_only`).

## 0.4.0 — 2026-10-17

- New `glossa-catalog` MCP server (no sign-in): `get_pricing` and `create_checkout_link`, so an agent can quote prices and hand a human a checkout link before anyone has an account.
- `glossa-billing` uses the pricing document every Meter product shares (`price {monthly, yearly}`, `included`, `limits`, `checkout_url`), `get_account` (usage against every limit and what the next plan adds), `get_billing_link`, and `claim_checkout` for a plan paid before signup.

## 0.3.0 — 2026-10-16

- New `glossa-fill-translations` skill: translate missing strings yourself with the codebase as context — `list_missing_translations` returns each missing string with its keys, file paths, glossary terms and rules; `submit_translations` writes up to 200 at once without using AI translation credits.
- Projects have a `translation_mode`: `ai` (Claude translates on push, the default) or `agent` (nothing runs automatically; an agent fills the missing strings). The `glossa` skill explains both.

## 0.2.0 — 2026-10-16

- New `glossa-billing` skill: read prices with `get_pricing`, check the plan and usage with `get_billing`, and buy or change a plan with `create_checkout_link` (a Stripe Checkout link for the human) or `subscribe` (the saved card, once the human approved the price). Invoices and cancellation through `create_billing_portal_link` and `cancel_subscription`.

## 0.1.0 — 2026-10-16

- First release: the hosted Glossa MCP server (browser sign-in) and five skills: `glossa`, `glossa-review-queue`, `glossa-audit`, `glossa-formats` and `glossa-setup`.
