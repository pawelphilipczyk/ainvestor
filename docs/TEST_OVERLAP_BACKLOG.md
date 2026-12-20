# Test overlap backlog

Worked by the **Test health sweep** Routine (weekly, Wednesdays 22:00 UTC),
alongside the gap backlog in the same run. Process, statuses and the rules a
run must obey: `docs/TEST_HEALTH.md`.

**Next area to sweep:** 5 — `app/lib`
**Last swept:** 2026-12-21 (`app/features/portfolio` — two items proposed, one weak)

---

## Open items

### OV-007 — `formatEtfTypeLabel`'s Polish mapping pinned twice
**Status:** `done` · **Proposed:** 2026-09-26 · **Approved:** 2026-10-08 · **Acted:** 2026-10-29 · **Area:** `app/lib` · **PR:** https://github.com/pawelphilipczyk/ainvestor/pull/276

**Action taken:** dropped the two `formatEtfTypeLabel` assertions (and the import) from `ui-locale.test.ts`, renamed the case to "t() and format() resolve Polish copy inside runWithUiCopyContext"; `guidelines.test.ts` keeps the pin.

`app/lib/guidelines.test.ts:24-28` ("formatEtfTypeLabel uses Polish labels when
UI locale is pl") and `app/lib/ui-locale.test.ts:17-19` ("formatEtfTypeLabel
uses Polish asset-class labels when UI is Polish") both call the same
`formatEtfTypeLabel` (imported from `guidelines.ts`) inside
`runWithUiCopyContext({ locale: 'pl', ... })` and assert the identical
input→output pairs: `formatEtfTypeLabel('equity') === 'Akcje'` and
`formatEtfTypeLabel('real_estate') === 'Nieruchomości'`
(`guidelines.test.ts:26,28`; `ui-locale.test.ts:18-19`). `guidelines.test.ts`'s
version is the more complete pin — it also covers `'bond'` → `'Obligacje'`
and the English-default case. `ui-locale.test.ts`'s own distinct value is its
other two assertions in the same case (`t('catalog.table.name')`,
`format(t('guidelines.list.deleteAria.instrument'), { name: 'VWCE' })`),
which use `formatEtfTypeLabel` as one example consumer of
`runWithUiCopyContext` alongside two unrelated ones — those two lines add no
new coverage on top of `guidelines.test.ts`.

**Triage question:** is `ui-locale.test.ts`'s job to prove
`runWithUiCopyContext` propagates locale into *any* locale-aware consumer (in
which case the `formatEtfTypeLabel`-specific lines are redundant with
`guidelines.test.ts` and could be dropped, since the `t()`/`format()`
assertions in the same case already prove propagation), or is it
intentionally re-checking `formatEtfTypeLabel` specifically because it's
imported from another module (`guidelines.ts`) rather than `i18n.ts` itself —
i.e. deliberate cross-module propagation coverage? If the latter, reject as
intentional.

**Note:** the sweep found 14 test files under `app/lib/*.test.ts`, two more
than the baseline count (12) recorded in `docs/TEST_HEALTH.md`. Not acted on
— that doc states baseline counts are a drift signal, not something to
maintain every run.

---

### OV-008 — `generate_advice` accepted-model tests assert one rule twice
**Status:** `done` · **Proposed:** 2026-10-29 · **Approved:** 2026-10-31 (evidence re-checked) · **Acted:** 2026-11-22 · **Area:** `mcp/tools` · **PR:** https://github.com/pawelphilipczyk/ainvestor/pull/280

**Action taken:** evidence re-checked (both cases unchanged). Merged rather than deleted, per the triage question: one case, "passes each accepted named model through to the completion call", loops over `gpt-5.6-luna` and `gpt-6.1-sol` against a single stub, so both models stay guarded as accepted.

`mcp/tools/generate-advice.test.ts:190` ("passes a named model through to the completion call", `gpt-5.6-luna`) and `:200` ("accepts the newer flagship gpt-6.1-sol") share setup and both assert `payload.model` and `completions[0].model` equal the input. Both pin "an accepted model is forwarded". **Triage question:** is `:200` deliberately guarding that this model stays on the accepted list? If so, merge into one loop over accepted models rather than deleting.

### OV-009 — save assertions repeated in the default-path test (weak)
**Status:** `approved` · **Proposed:** 2026-10-29 · **Approved:** 2026-11-22 (evidence re-checked) · **Area:** `mcp/tools`

`generate-advice.test.ts:120-122` (`saved === true`, `savedAt` is a number, `writes.length === 1`) are a strict subset of `:217-219` in "saves to the mode-specific file". Only those three lines are redundant; the rest of `:108` is unique. Trimming them is a tidy-up, low value.

### OV-010 — accepted-model forwarding pinned twice in the advice route test (weak)
**Status:** `done` · **Proposed:** 2026-10-30 · **Approved:** 2026-10-31 (evidence re-checked) · **Acted:** 2026-12-21 · **Area:** `app/features/advice` · **PR:** https://github.com/pawelphilipczyk/ainvestor/pull/281

**Action taken:** evidence re-checked (both cases unchanged, at `advice.test.ts:914` and `:947`). Merged rather than deleted, the same way as OV-008: one case, "passes each accepted advice model to the OpenAI client and lists the newest flagship first", loops over `gpt-5.6-luna` and `gpt-6.1-sol` with one stub and keeps the option-ordering assertion.

`advice.test.ts:914` (gpt-5.6-luna) and `:947` (gpt-6.1-sol) have identical setup (stub client capturing `params.model`, POST `buy_next`, `cashAmount=100`) and assert status 200, captured model equals input, and `value="<model>"` in the body. `:947` adds only the option-ordering assertion. Same shape as OV-008. **Triage question:** does `:947` deliberately guard that gpt-6.1-sol stays accepted? If so, merge into a loop over accepted models plus the ordering assertion. (`advice-openai.test.ts:66` is the unit-layer pin; judged layered, not proposed.)

### OV-011 — first-duplicate-in-paste rule pinned twice in catalog `lib.test.ts` (weak)
**Status:** `approved` · **Proposed:** 2026-10-31 · **Approved:** 2026-11-22 (evidence re-checked) · **Area:** `app/features/catalog`

`app/features/catalog/lib.test.ts:851` ("parseBankJsonForImport merges first duplicate in paste and skips later duplicate") asserts `entries.length === 1`, `skippedRowDiagnostics.length === 1` and `skippedRowDiagnostics[0].index === 2` for `{data:[row,row]}`. `lib.test.ts:755` ("import parse keeps first duplicate merge key in paste and skips later row") asserts the same three things for two rows sharing a merge key, plus that the first description wins. `:851` is a strict subset. **Triage question:** is `:851` deliberately the identical-row case (vs. same key, different fields)? If not, delete it.

### OV-012 — pending-approval guideline writes pinned in two files
**Status:** `approved` · **Proposed:** 2026-11-22 · **Approved:** 2026-12-21 (evidence re-checked; lib block is now `require-approved-session.test.ts:122-162`, cases at `:144`/`:153`; its comment at `:123-124` leans towards the "deliberate `addInstrument`" fork of the triage question, so prefer moving it over deleting it) · **Area:** `app/features/guidelines`

`app/lib/require-approved-session.test.ts:122-167` ("guideline writes from a session pending approval", added for GAP-031 in PR #276) repeats what `app/features/guidelines/guidelines.test.ts:974-1045` already pinned (PR #269). Both reach the same guard (`persistGuideline` → `!sessionHasDataRepo` → `guidelinesRequiresApprovalResponse`, `app/features/guidelines/index.ts:286-307,354-359`). `require-approved-session.test.ts:143` (422 JSON, `error` matches `/approv/i`) is a strict subset of `guidelines.test.ts:995` (422, exact message); `:152` (302 to `/guidelines`) is a strict subset of `guidelines.test.ts:1011` (which also checks the flash). The lib copy goes through `addInstrument` (needs a catalog seed) rather than `addAssetClass`. **Triage question:** is the lib copy deliberately guarding that `addInstrument` passes its catalog check before hitting the approval guard? If yes, move it into the guidelines block as one `addInstrument` JSON case; if not, delete the lib block.

### OV-013 — guidelines delete-dialog markup asserted twice
**Status:** `approved` · **Proposed:** 2026-11-22 · **Approved:** 2026-12-21 (evidence re-checked; now `:839-853` vs `:505-510`) · **Area:** `app/features/guidelines`

`guidelines.test.ts:839-851` ("guidelines list delete uses dialog confirmation pattern") runs three regexes (`<dialog…id="guideline-delete-dialog-`, `data-dialog-id=…`, the remove button with `value="delete"`) identical to `:503-508` inside `:475` ("guidelines list fragment shows read-only target, hidden edit form, and delete dialog"). `:839` fetches `/guidelines` (which renders the same list fragment) instead of `/fragments/guidelines-list`, and asserts nothing else. **Triage question:** is `:839` meant to prove the dialog survives the full-page render path? If not, delete it.

### OV-014 — `addInstrument` redirect case is a subset of the save case (weak)
**Status:** `approved` · **Proposed:** 2026-11-22 · **Approved:** 2026-12-21 (evidence re-checked; `:446` now uses the comma-decimal `'12,5'` input, still a strict superset of `:193`'s checks) · **Area:** `app/features/guidelines`

`guidelines.test.ts:193` ("addInstrument adds a guideline and redirects") asserts only 302 and `location: /guidelines?tab=instrument`; `:446` makes the same two checks (`:450-454`) and then confirms the value was saved. Strict subset, but it is the plain happy path — low-value tidy-up.

**Compared this run, not overlap:** flash vs JSON vs HTML variants of the duplicate/over-cap/schema errors (different response shapes); `:463` vs `:627` (page after redirect vs fragment); `:817` vs `:567`; the three Frame-markup cases `:936,:943,:953`; `:170` vs `number-input.test.ts`; browser form/dialog/tab cases (client-only behaviour). The no-JS `?tab=` browser case stays out per RJ-004.

### OV-015 — sell-validation 422 cases repeat the buy-validation 422 cases
**Status:** `proposed` · **Proposed:** 2026-12-21 · **Area:** `app/features/portfolio`

`portfolio.test.ts:611` ("returns 422 JSON when sell validation fails with Accept: application/json") and `:576` ("returns 422 HTML list fragment when sell validation fails with Accept: text/html") reach the same `parseSafe(PortfolioOperationSchema)` failure → `portfolioValidationFailureResponse(context, t('errors.portfolio.addInvalid'))` (`portfolio-operation-form/index.ts:199-205`) as the buy cases `:702` and `:723`, before any sell-specific logic runs. `:611` asserts 422 plus `/operation \(Buy or Sell\)/` (a strict subset of `:702`'s longer regex); `:576` and `:723` assert the identical four things (422, text/html, `/operation \(Buy or Sell\)/`, `/Your Holdings/`). The sell cases seed a VTI holding but never assert it appears; the "non-positive sell is rejected" rule is the unit pin at `app/lib/portfolio-operations.test.ts:49`. **Triage question:** should the sell cases prove the 422 fragment still lists the seeded holding? If yes, add `/VTI/` to `:576` (and keep both); if not, delete `:576` and `:611`.

### OV-016 — "adds ETF with PLN currency" is nearly a subset of the list-fragment case (weak)
**Status:** `proposed` · **Proposed:** 2026-12-21 · **Area:** `app/features/portfolio`

`portfolio.test.ts:181` (buy VTI/1000/PLN, POST 302, then `/fragments/portfolio-list` 200 with `/VTI/` and `/PLN/`) uses the same input and fetch as `:766` ("GET /fragments/portfolio-list returns ETF list HTML fragment"), which asserts 200, VTI, PLN plus the trade-focus attributes. The POST 302 check is pinned at `:246-247`. **Triage question:** is `:181` meant to pin PLN specifically rather than "currency round-trips"? If not, delete it.

**Compared this run, not overlap:** `:392`/`:543` vs `portfolio-operations.test.ts:82,152` (route vs unit layer); `:215` vs `:234` (`:215` pins the catalog ticker→name lookup); `:257`/`:279`/`:309` (paste vs upload vs HTML response); `:331`/`:351`/`:368` and `:680`/`:702`/`:723` (different response shapes); `:163` vs `:812`, `:789` vs `:801`, `:812` vs `:833`; all five `portfolio-forms.browser.ts` cases (client-only frame/no-navigation/reset behaviour).

## Rejected

Runs **must** read this list before proposing, and must never re-propose an
item that appears here.

### RJ-005 — `OV-006`, guideline text in the advice prompt asserted twice
**Rejected:** 2026-10-19 · **Reason:** re-checked before acting. The route case
(`advice.test.ts`, "passes guidelines into the advice prompt when they exist
(repo-backed)") feeds the guideline through `setPrivateDataTestStore` and the
route, so it pins the repo → session → prompt wiring; `advice-openai.test.ts`
("includes guidelines as target allocation in the user message") feeds
`getInvestmentAdvice` directly and pins the phrasing. Different contracts, and
the proposal itself called the call a values judgment. Its test name and line
numbers had also drifted. Layered coverage, kept.

### RJ-004 — the `?tab=` no-JS browser test in advice vs. guidelines
**Rejected:** 2026-09-20 · **Reason:** re-verified against a full read of both
pages' render paths; each resolves `?tab=` through a completely separate
mechanism, so this was never overlap.

Previously `OV-003`: `no-JS: the initial tab from ?tab= still renders
correctly server-side` appears in both `app/features/advice/advice.browser.ts:273-303`
and `app/features/guidelines/guidelines.browser.ts:324-341`. Traced both:

- **Advice:** `?tab=` is parsed by `parseAdviceTabParam`
  (`app/features/advice/index.ts:61-64`) →
  `renderAdvicePageResponse` (`:181-216`) wires a `Frame` whose `resolveFrame`
  calls `resolveAdviceResultFrame` (`:164-179`), which server-renders the
  `AdviceModePanel` component (`advice-page.tsx:640`, containing
  `#adviceModel-review` at `:737-741`) via
  `renderFragmentToStream(jsx(AdviceModePanel, …))`.
- **Guidelines:** `?tab=` is parsed by `normalizeGuidelinesAddTab`
  (`app/features/guidelines/index.ts:642-644`) → `renderGuidelinesPage`
  (`:696-730`) passes `activeAddTab` straight into `GuidelinesPage`'s body
  props (`:709-713`) — **not** through `resolveFrame` (guidelines'
  `resolveFrame` at `:721-728` only handles the unrelated guidelines-list
  Frame). Tab-content visibility instead comes from `GuidelinesTabs`
  (`guidelines-tabs.component.ts`), which sets `defaultActiveTab` on the
  shared `remix/ui/tabs/primitives` `Context` (`:22-26`); both panels render
  into the SSR'd HTML and the primitives library marks the inactive one
  hidden at render time.

Two structurally different mechanisms (Frame/fragment-stream indirection vs.
dual-render-with-hidden-attribute). The only shared import is the
framework-level `remix/ui/tabs/primitives`, and even that's used differently
(advice never calls its `panel()`; guidelines does). Per this item's own
stated triage fork ("if each page resolves `?tab=` itself, keep both and
reject"), the evidence lands on reject.

### RJ-001 — catalog TTL cache vs. MCP private-data cache
**Rejected:** 2026-09-16 · **Reason:** deliberate parallel coverage, not overlap.

`hits GitHub once and returns independent clones while the cache entry is valid`
appears in both `app/features/catalog/lib.test.ts` and
`mcp/private-data-cache.test.ts`. They cover **two separate cache
implementations**: the shared-catalog TTL cache in
`app/features/catalog/lib.ts:11`, and the private-data cache in
`mcp/private-data-cache.ts`, whose header comment states it deliberately
follows the former's shape and is *"kept inside mcp/ only … the web app must
not see this caching behaviour."* Two implementations need two tests. The
matching names reflect matching design, not copied coverage.

### RJ-002 — `app/lib/guidelines.test.ts` vs. `mcp/tools/guidelines.test.ts`
**Rejected:** 2026-09-16 · **Reason:** different layers, no shared assertions.

The `app/lib` file tests pure functions (`parseGuidelinesFromFile`,
`sumGuidelineTargetPercent`, `findGuidelineDuplicateOf`,
`serializeGuidelines`). The `mcp/tools` file tests tool contracts
(argument validation, catalog cross-checks, the 100% cap surfaced as a tool
error, rejected writes). Same domain, disjoint assertions.

### RJ-003 — `OV-004`, `catalog.test.ts` vs. `lib.test.ts`
**Rejected:** 2026-09-17 · **Reason:** re-verified against a full read of both
files and the claim doesn't hold.

Re-checked every one of `catalog.test.ts`'s 39 HTTP cases against all 36
`lib.test.ts` unit cases, focused on the ~15 import-flow cases
(`catalog.test.ts:347-938`) that most resemble the pure
`parseBankJsonToCatalog`/`mergeBankIntoCatalog`/`catalogMergeKey` tests
(`lib.test.ts:250-712`). Found zero genuine strict-subset duplicate pairs:

- The JSON-parse try/catch, empty-paste-after-trim check, and the
  "0 rows extracted" branch (`catalog.test.ts:606,642,676`) all live inline
  in `app/features/catalog/index.ts`, not in `lib.ts` — `lib.test.ts` has no
  counterpart for any of them.
- `formatCatalogImportOutcomeFlash` (`index.ts:109`), the function that turns
  parse diagnostics into the flash text the HTTP cases actually assert
  (`catalog.test.ts:710,757,807,857,905`), has no direct unit test anywhere —
  even where a case's *input* shape matches a `lib.test.ts` scenario, the
  HTTP case's *assertions* are about the rendered strings, while
  `lib.test.ts`'s assertions are about the structural parse result. Different
  rule, different function, no existing pin for the former.
- The Accept:`application/json` vs. Accept:`text/html` cases
  (`catalog.test.ts:347,399` vs. `:565,606`) reuse the same input but assert a
  different response format — a distinct route branch, not overlap.
- The filter/search/risk-band HTTP cases (`catalog.test.ts:1096,1117,1156,1192`)
  look adjacent to `lib.test.ts`'s pure `riskBandFromRiskKid`/
  `parseCatalogRiskFilterParam`, but the actual "filter entries by band" logic
  lives inline in `catalog-list-fragment.tsx`, which `lib.test.ts` never
  exercises — not a duplicate.

The original proposal was speculative ("likely differ … only in parsed
input") and doesn't survive a full read. Note:
`formatCatalogImportOutcomeFlash`'s total lack of direct unit coverage is a
**gap**, not overlap — worth a future gap-backlog item, since right now it's
only exercised indirectly through ~8 expensive HTTP round-trips in
`catalog.test.ts`.

---

## Done

### OV-005 — colliding test names across MCP tools
**Status:** `done` · **Proposed:** 2026-09-16 · **Approved:** 2026-09-20 ·
**Acted:** 2026-09-26 · **Area:** mcp/tools · **PR:** https://github.com/pawelphilipczyk/ainvestor/pull/232

`reads the pinned gist and returns the summary as JSON text` named a case in
both `mcp/tools/portfolio.test.ts:237` and `mcp/tools/guidelines.test.ts:178`.
These test different tools, so it was **not** duplicated coverage — but
identical names made a failure report ambiguous about which tool broke.

**Re-verified 2026-09-26:** confirmed, no drift; the exact name still appeared
verbatim at both locations.

**Action taken:** renamed to name the tool —
`get_portfolio reads the pinned gist and returns the summary as JSON text`
(`mcp/tools/portfolio.test.ts:237`) and
`get_guidelines reads the pinned gist and returns the summary as JSON text`
(`mcp/tools/guidelines.test.ts:178`). No assertion changes.

### OV-001 — `parseAdviceCashAmount` tests re-test `parseLocaleDecimalString`
**Status:** `done` · **Proposed:** 2026-09-16 · **Acted:** 2026-09-16 · **Area:** advice · **PR:** https://github.com/pawelphilipczyk/ainvestor/pull/203

`app/features/advice/advice-openai.ts:301` is
`export const parseAdviceCashAmount = parseLocaleDecimalString` — a plain
re-export alias, no wrapping logic. Its two tests in
`app/features/advice/advice-openai.test.ts:688` and `:696` asserted the same
behaviour as `app/lib/locale-decimal-input.test.ts:9` and `:20`, with the same
input vectors — a strict subset: the lib test also covers `'12,5'` and
malformed separators.

**Action taken:** deleted both cases from `advice-openai.test.ts`; replaced
with one assertion that the alias is the same function reference
(`assert.equal(parseAdviceCashAmount, parseLocaleDecimalString)`), so the day
someone gives the advice path its own parsing rules, the alias test fails and
the behaviour tests get written where they belong.

### OV-002 — compact-height classes asserted through two components
**Status:** `done` · **Proposed:** 2026-09-16 · **Approved:** 2026-09-17 ·
**Acted:** 2026-09-19 · **Area:** components · **PR:** https://github.com/pawelphilipczyk/ainvestor/pull/215

`applies compact height classes when compact is true` existed identically in
`app/components/forms/submit-button.test.ts` and
`app/components/forms/select-input.test.ts`, both asserting the literal
`h-9`/`min-h-9` content of the shared `formControlHeightCompact` constant
(`app/components/forms/form-control-classes.ts`) through each component's
one-line `compact` ternary (`submit-button.tsx:39-41`,
`select-input.tsx:43-45`) — a real, if small, duplicate of the constant's
value at two extra sites, on top of the direct pin added in
`app/components/forms/form-control-classes.test.ts` by `GAP-004`.

**Action taken:** rewrote both `it('applies compact height classes when
compact is true', …)` cases as `it('switches from the default to the compact
height tier when compact is true', …)`: each now renders both the
default-prop and `compact: true` variants and asserts, via the imported
`formControlHeightDefault`/`formControlHeightCompact` constants (not
hardcoded `h-9`/`h-10` literals), that the rendered classes flip from one
tier to the other. The literal height values stay pinned solely in
`form-control-classes.test.ts`; these two tests now only prove each
component *uses* the shared helper and reacts to `compact`.
