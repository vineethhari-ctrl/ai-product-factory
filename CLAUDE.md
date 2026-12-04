# AI Product Factory

Express + Vite + React app. The browser calls `/api/*`; the Express server (`server.ts`)
routes LLM work through `server/llmRouter.ts`. No provider is called from the browser and no
provider key is exposed to it.

## Start of every new session (owner's standing instruction)

Do this first, before any other work, unless `docs/PROJECT-NOTES.md` already exists in this folder:
1. Add the repo `vineethhari-ctrl/ai-product-factory-notes` (`add_repo`, access `push`) and clone it.
2. Read its `docs/PROJECT-NOTES.md` first.
3. Restore `docs/` and `CLAUDE.local.md` from it into this product repo folder, as section 17 of those notes says (they are git-excluded here: add
   `docs/` and `CLAUDE.local.md` to `.git/info/exclude`, never commit them to this repo).
At the end of a session, copy `docs/` and `CLAUDE.local.md` back into the notes repo, scan for keys, commit and push, and say so. Never store keys.

## Commands
- `npm run dev` – start Express + Vite (port 3000)
- `npm run lint` – `tsc --noEmit`
- `npm run build` – Vite build + server bundle
- `npm install` works plainly: `.npmrc` sets `legacy-peer-deps=true` (existing esbuild/vite peer conflict)

## Environment (server-side only, never `VITE_`-prefixed)
- **Gemini service** (`geminiBackend` / `geminiAuth`, routing.ts): the regular Gemini API with `GEMINI_API_KEY`, or
  **Vertex AI** when `GOOGLE_GENAI_USE_VERTEXAI=true` (Google's own variable, also read from the PC environment):
  `GOOGLE_API_KEY` (a Vertex key) is used, else `GOOGLE_CLOUD_PROJECT` + `GOOGLE_CLOUD_LOCATION` (default `global`)
  with the machine's Google sign-in. `AI_GEMINI_BACKEND=api|vertex` overrides the switch. `geminiClientOptions`
  always passes `vertexai` explicitly, because the SDK would otherwise follow a PC-wide Google variable and send a
  regular Gemini key to Vertex. Default Gemini model for the heavy steps is **gemini-4-argon** (released Oct 2026;
  intro price $2/$10 per million tokens, estimated in `usage.ts`); a key without access to it fails over to Pro.
- `GEMINI_API_KEY` – Gemini provider. If unset, Gemini is skipped.
- `ANTHROPIC_API_KEY` – Claude provider. If unset, Claude is skipped.
- With neither key, every endpoint serves the deterministic local engine.

## Model Routing Architecture Matrix

> **Current setting (4 Dec 2026):** the heavy Gemini steps run on **gemini-4-argon** (`GEMINI_HEAVY` in `server/routing.ts`), with Pro as the built-in fallback (Argon -> Pro -> Flash).
> MEASURED 4 Dec on the owner's free-trial Vertex project with a service-account key: Argon answered in `global`, `us` and `eu`; Hydrogen answered in `global` and `eu` (429 once in `us`).
> Carbon and Neon need a paid account (403 on the trial, as measured 26 Nov). The earlier 429s on 26 Nov were a quota/capacity condition, not discontinuation; the 30 Nov removal applied to
> Antigravity and consumer apps, not the Vertex API (per a file the owner supplied, now consistent with the probe). Between 1 and 4 Dec the setting was Pro; to use Pro again set `GEMINI_HEAVY = GEMINI_PRO`.

Source of truth: `server/routing.ts` (`ROUTING_MATRIX`, `TASK_ROUTE`, `TASK_PROVIDER_ORDER`). The clients read
`geminiRoute(task)` / `claudeRoute(task)` from it; edit only that file (or override in `.env`).

- Each task has its own provider order: the provider suited to the task first, the other as failover, then the
  local deterministic engine. A provider without a key is skipped, so one key alone runs every task on it.
- Per-task overrides in `.env`, no code change: `AI_ORDER_<TASK>=claude,gemini`, `AI_CLAUDE_MODEL_<TASK>=…`,
  `AI_GEMINI_MODEL_<TASK>=…`, `AI_GEMINI_FALLBACK_<TASK>=…|none` (`<TASK>` = task name upper-cased, `-` -> `_`). `claudeRoute` sets parameters by model
  family (Haiku: temperature, no effort, max 64k output; Sonnet/Opus 5.5: effort, no temperature), so a swap never
  sends a rejected parameter.
- The server logs the resolved chain per task at start-up (`[AI Routing] …`). `npm run check:routing` covers it.

| Task (button) | Endpoint | First | Failover | Why | Max tokens (applied) |
|---|---|---|---|---|---|
| `analyze-material` (Understand Business) | `/api/analyze-material` | gemini-4-argon (temp 0.2) | claude-sonnet-5-5 (effort medium) | Gemini reads large mixed material well | 24,576 Gemini / 16,384 Claude |
| `generate-definition` (Generate BRD) | `/api/generate-definition` | claude-sonnet-5-5 (effort high) | gemini-4-argon (temp 0.4) | Most quality-critical; long structured reasoning | 65,536 Gemini / 32,768 Claude |
| `generate-prototype-ui` (Build Prototype) | `/api/generate-prototype` | claude-sonnet-5-5 (effort high) | gemini-4-argon (temp 0.4) | Schema-enforced output: fewer unusable, still-billed answers | 65,536 Gemini / 32,768 Claude |
| `analyze-change` (Change Impact) | `/api/analyze-change` | claude-haiku-4-5 (temp 0.5) | gemini-3.6-flash (temp 0.5) | Small and frequent: cheapest model with guaranteed valid output | 2,048 |
| `research-prototype` (first half of Build Prototype) | `/api/generate-prototype` | gemini-4-argon + Google Search (temp 0.4) | claude-sonnet-5-5 + web search (effort medium) | Web research on comparable apps; Gemini searches natively | 16,384 / 16,000 |
| `generate-test-suite` (Use Cases & QA, opens once per BRD, or Generate with AI) | `/api/generate-tests` | gemini-4-argon (temp 0.3) | claude-sonnet-5-5 (effort high) | Long structured document from a finished BRD; Gemini first so one Vertex setup runs everything | 65,536 / 32,768 |
| `generate-engineering` (Engineering Package) | `/api/generate-engineering` | gemini-4-argon (temp 0.3) | claude-sonnet-5-5 (effort high) | Same | 65,536 / 32,768 |
| `generate-proposal` (Proposal & SOW, Write with AI) | `/api/generate-proposal` | gemini-4-argon (temp 0.3) | claude-sonnet-5-5 (effort high) | The words of the proposal for the approved scope; numbers come from the estimate engine | 65,536 / 32,768 |
| `reconcile-scope` (Upload final BRD) | `/api/reconcile-scope` | gemini-4-argon (temp 0.2) | claude-sonnet-5-5 (effort medium) | Reads a large document and matches it to the draft's items | 24,576 / 16,384 |
| `generate-fit-gap` (Fit-Gap tab, package implementations only, opens once per BRD + platform, or Assess with AI) | `/api/generate-fit-gap` | gemini-4-argon (temp 0.3) | claude-sonnet-5-5 (effort high) | Matches every requirement to the chosen platform's standard; the model's platform knowledge, flagged where unsure | 65,536 / 32,768 |
| `generate-approach-note` (Approach Note tab, opens once per BRD, or Write with AI) | `/api/generate-approach` | gemini-4-argon (temp 0.3) | claude-sonnet-5-5 (effort high) | The leadership note from a finished BRD: reasoning (problems, options, phases, risks, proposed answers), not a template | 65,536 / 32,768 |

`/api/apply-change`, `/api/export-package` and `/api/export-engineering` make no model call (`export-package` is the rules-based package).

### Deviations from the matrix as written (and why)
| Spec | Applied | Reason |
|---|---|---|
| `gemini-1.5-pro` | `gemini-3.1-pro-preview` | 1.5 and 2.5 models return 404 for this key |
| `gemini-1.5-flash` | `gemini-3.6-flash` | same |
| `claude-3-5-sonnet` | `claude-sonnet-5-5` | retired 2025-10-28; not callable |
| `claude-3-haiku` | `claude-haiku-4-5` | retired 2026-04-19; not callable |
| Temperature 0.2 / 0.4 on Claude | not sent | Claude Sonnet 5.5 rejects any temperature (HTTP 400); Gemini and Haiku honor it |
| Max tokens 4,096 (rule 1) | 16,384 | Estimated too small for the analysis JSON; would be cut off |
| Max tokens 8,192 (rule 2) | 32,768 | Estimated too small for a definition with per-screen UI blueprints |

Gemini ceilings were re-set from the first live check with Argon (BRD 31k of 32k used, once cut off; analysis 10-11k; prototype 9-15k; research 2-3k; the same BRD took 15-17k on Pro). Other max-token changes are estimates, not measurements (the Gemini key was quota-limited when this
was written). Logs print `output N of ceiling` per call and warn when a response hits the ceiling, so
the numbers can be tightened toward the spec once real usage is visible.

### Failure handling
- Gemini: 429/503 and dropped connections retried 3x per model (`retryDelay`: a 429 waits 10 s then 25 s, because the fallback model is weaker;
  503 / network 1.5 s, 3 s; `AI_RETRY_SCALE` scales the waits). A retry or failure logs the error and the stream timing (first / last data).
  **Request allowance** (`geminiTimeoutMs`, default 15 min, `AI_GEMINI_TIMEOUT_MS`): passed as `httpOptions.timeout`, which makes the SDK
  lift Node's 300 s first-byte wait (a thinking model sent nothing for 300 s on a big design prompt: `fetch failed`) and send
  `X-Server-Timeout` to Google (without it long answers were cut at about 370 s).
  **A dropped stream keeps a complete answer** (`completeAnswer`): long answers were seen to arrive in full and lose the connection before
  the stream's final message (cut at ~370 s in the cloud test environment). If the delivered text parses strictly as one whole JSON document
  (a cut-off one never does) and fits the schema with no field invented, it is used and tokens are estimated; otherwise the attempt is
  retried as before. `npm run check:stream` covers it. Then, or on a 404, a cut-off (`MAX_TOKENS`), empty or
  schema-invalid response, the **second Gemini model** is tried (`geminiModels`: Argon -> Pro, Pro -> Flash, Flash -> Pro, also when `AI_GEMINI_MODEL_<TASK>` is set;
  `AI_GEMINI_FALLBACK_<TASK>` overrides, `none` turns it off), then the task's next provider. A rejected key
  skips the second model.
- Claude: SDK retries 429/5xx/529 (3x); refusal, `max_tokens` truncation or schema-invalid output ends
  the attempt and passes to the next provider.
- **Repair, don't reject** (`server/answerRepair.ts`, both clients): an answer that fails the schema is first repaired
  from the validation errors (closest allowed label, type conversion, leave out an optional value or use a neutral
  default, trim, drop only the one list item that cannot be fixed) and used if that makes it valid. Every fix is logged
  (`answer used after N small fix(es)`) and kept on the AI status (`repairs`; the header carries only `repairCount`).
  Gemini only: if the answer is still unusable (or not JSON), the same model is shown its errors once
  (`askForCorrection`, a 3-turn request) and the corrected answer is repaired and used (`corrected: true`); then the
  second model / next provider as before. `npm run check:repair` covers it.
- **Connection probe** (`npm run check:gemini`, `scripts/gemini.probe.ts`): one tiny request per way of connecting to Gemini (Vertex
  with key / key + project / project sign-in, regular API) and model (`gemini-4-argon`, Flash); prints what Google answered,
  never a key. Use it when Gemini refuses a key or a model.
- **Live check** (`npm run check:live [-- N | -- "Product name"]`, `scripts/live.check.ts`): runs name-only sample
  products through Understand Business, BRD and Build Prototype with the real keys from `.env` (limits off, separate
  usage log) and writes `live-check-report.md` (gitignored): per step the outcome, model, time, fixes, failures and
  simple output checks. Use it to find all real-model problems in one pass. The BRD is still one request; split it
  only if the report shows cut-offs or repeated unrepairable answers (splitting triples the AI calls per click).
- **Quality bar** (`Refinement`, llmRouter.ts; `callModel`, geminiClient.ts): an answer that is valid but has weak items is held to a bar by an
  optional `refine: { check, ask, merge }`. Gemini asks the SAME model once, in the same click (no extra button count), to rewrite only the
  weak items (a small follow-up, not the whole document), `merge` puts them in, and the first answer is kept if the rewrite is unusable,
  fails the schema or is not better. Used for test cases (`testCaseRefinement`, testSuiteService.ts): 3 to 7 steps and a measurable expected
  result (`weakTestCases`, src/services/testSuite.ts; the prompt also demands both and tells the model to self-check). Claude has no
  follow-up path, so a Claude-written suite is not refined. `npm run check:quality` covers it.
- **Streaming** (`generate` in geminiClient.ts): Gemini answers are read as a stream. A long answer from a thinking model
  (minutes) otherwise exceeds the HTTP client's 5-minute wait for the first byte and fails with `fetch failed`. A dropped
  connection (`fetch failed`, reset, socket) is retried like a busy model; a missing Google sign-in is not. The live check
  saves a partial `live-check-report.md` after each product and on Ctrl+C.
- **The AI drives; offline only without a key.** When keys are set and every provider fails, `callLLMJSON` throws
  `AIUnavailableError`; the endpoint answers 503 `{error, aiUnavailable}`, the browser keeps the previous result and
  the banner offers Retry. The local engine answers only when no key is set (or a usage limit applies).
  `AI_OFFLINE_ON_FAILURE=true` restores the old fall-back-to-offline behaviour.
- A missing key skips that provider. A key still set to the `.env.example` placeholder (`MY_GEMINI_API_KEY`) counts
  as missing (`providerKey`, routing.ts).
- **AI status** (`setAIStatus`, usage.ts): every AI call records who answered (`ai` + model, `cache`,
  `offline-no-key`, `offline-limit`, `failed` (nothing produced) or `offline-failed` (opt-in) + each model's failure in plain words: busy, quota, model
  not available, key rejected, cut off, bad answer, refused, network). Sent as the `X-AI-Status` header; the
  browser shows `AIStatusBanner` under the header with the reasons, advice and **Retry with AI** (re-runs
  Understand Business, the BRD or Build Prototype).

## Industry-benchmark inference (thin BU input)

When the BU does not specify enough, the system predicts requirements from how comparable
organisations/OEMs build such products, and builds the prototype from that. Logic: `server/benchmark.ts`.
- **Thin** = fewer than 2 materials or under 2,500 characters of content (analysis), or under 30%
  CONFIRMED items (definition). Rich input is left alone.
- A benchmark directive is added to the analyze/generate prompts; the industry is inferred from the BU.
- Everything predicted is `INFERRED` with a first evidence entry `Industry benchmark: <pattern>`. The
  server adds the tag if the model forgets, and always adds a validation gap (analysis) and a blocking
  open question (definition), so nothing inferred passes as confirmed.
- `benchmark: { applied, industry, reason }` on `BusinessUnderstanding` / `ProductDefinition` drives the
  banners. Never claim facts about a named company; patterns stay generic.
- Materials are optional: a product name alone is accepted (`/api/analyze-material` returns 400 only when both
  are missing) and is treated as thin input.
- Without an LLM, the local engine applies the **product blueprint** (`server/blueprint.ts`): the product's
  subject is derived from the head of its name, before any preposition ("Service Requests Portal" -> "Service
  Request", "Bay planning for Job Controller in ..." -> "Bay Plan"); a "for <role>" qualifier ending in a generic
  job-role word becomes the operator persona ("Job Controller"). The subject is wrapped in the common
  operational shape: 5 roles (incl. a read-only auditor), 3 modules, 6 screens covering all five layouts, a
  lifecycle entity with rules plus an activity entity, 4 journeys, 7 rules and 4 integrations. It fills only
  sections the keyword extractor found nothing for, and it tops screens up to at least 4. Everything is
  INFERRED and tagged, with the same validation gap and blocking question as the LLM path; the banner industry
  is "cross-industry operational software". The blueprint has no domain knowledge: every noun comes from the
  BU input.
- **Brief-driven blueprint** (`server/briefParser.ts`, `server/processBlueprint.ts`): before falling back to the
  generic shape, the local engine reads the BU's own words (notes plus material text) for writing patterns, not
  domain words: an arrow chain `A → B → C` gives the lifecycle stages; `X 360` (or the noun shared by the stages)
  gives the subject; acronyms defined as groups (`ABCs (… Partners)`), lowercase role plurals and slash groups
  give the parties; a `<things> such as a, b, c` list gives a child entity with a type list. Without an arrow
  chain, 3+ "who does what" clauses (`clerks register books, volunteers shelve returns, members approve fees`) give
  the stages in order, each with its owner (`stageOwners`), and the first object is the subject. A name written as a
  request ("Build an app for X") takes its subject from X; a relative clause ("where ...") never becomes a role. With 3+ stages the
  product is built around the process: lifecycle states = stages + On Hold/Cancelled (in-order transitions), an
  intake form for the first stage, one work screen per stage group (max 8), a 360 view with the stage timeline
  and parts by serial, per-stage performance, a stage-record (proof of record) entity, one module per phase
  and parties as personas. The parsed brief is stored as `blueprintBrief` on the understanding and definition
  so later steps rebuild the same blueprint. `buildBlueprint` picks process or generic.
- Saved sessions from before the blueprint are upgraded on Build Prototype: the client does not reuse UI whose
  note starts "Generic enterprise workbench pattern" or placeholder (MISSING) screens, and
  `generatePrototypeUI` drops that legacy UI and rebuilds a placeholder-only definition from the blueprint.
- `ensureScreenUI` gives every screen without a `ui` a full blueprint from its entity. Sample data comes from
  a seeded PRNG (stable across renders), filter chips are taken from the sample rows so they really filter,
  and status is always the last column.
- `npm run check:thin` runs a name-only pipeline for three unlike products and a brief with a process chain, and
  checks parsing, screens, UI, lifecycle order, form validation, tagging, determinism and domain neutrality.

## The BU's own words reach the BRD on every path (`server/briefParser.ts`, `src/components/BrdDocument.tsx`)

`parseBrief` also reads labelled paragraphs (`Goal:`, `Journey:`, `Who does what:`, `Stakeholders / parties:`, `Pain points:`,
`Rules:`, `KPIs:`, `Integrations:`) into `goal`, `painPoints`, `rules` (split on `;`, one item each), `kpis`, `integrations`,
`parties`, per-party `partyDuties` and `stageOwners`. These are the BU's words, so rules and integrations are CONFIRMED.
- Offline: a structured brief replaces the keyword extractor's guesses in every section (`withLocalBlueprint`).
- AI path: the parsed brief is attached to the understanding and the definition (`blueprintBrief`), so stage owners reach the
  prototype prompt; `problemStatement` / `successMetrics` are asked of the model and filled from the brief when it omits them
  (`briefFacts`). `npm run check:brief` covers it with a model stand-in.
- The BRD tab renders the whole document (`BrdBody`): problem statement and KPIs, process and lifecycle with owners, personas,
  journeys, requirements per screen, rules, data dictionary with field validation, validations, notifications, integrations,
  standard non-functional requirements, assumptions and open questions per team.

## Test suite and engineering plan (AI-written, with a rules-based baseline)

Use Cases & QA and the Engineering Package are no longer fixed templates. Each is written by a model from the finished BRD
when one is configured (Gemini first, Claude as backup, same router, cache, limits and Retry banner as the other steps) and
derived from the BRD by rules otherwise. The screen says which (`origin`: "Written by the AI" / "Derived by rules").
- **Digest** (`server/definitionDigest.ts`): one compact reading of the BRD (roles and access, rules with codes, journeys, records
  with field constraints and lifecycle, screens, integrations, validations, open questions) shared by both prompts.
- **Test suite** (`server/testPrompt.ts`, `server/testSuiteService.ts`, `src/services/testSuite.ts`): use cases, a scenario matrix,
  executable test cases with payloads in the product's real field names, and a Gherkin feature. `ensureCoverage` guarantees every
  business rule has a scenario and a test case: a rule the model left out gets one added by the server, and the suite lists them
  (`addedForCoverage`); an invented rule code is not evidence (`GENERAL`); a payload that is not JSON is repaired. The rules-based
  suite (`buildTestSuite`) derives scenarios from each rule (holds / is violated), each lifecycle (valid path, skipped status), field
  limits, roles, integrations and the audit trail; a rule test tells the tester to arrange the rule-breaking condition (the engine
  cannot know how to break a business rule). The suite is stored on `definition.testSuite` with `basedOn` (fingerprint of the BRD);
  a changed BRD makes it stale and it is rewritten when the QA stage is opened. The BRD's "Use Cases & Tests" tab shows the same suite.
- **Engineering plan** (`server/engineeringPrompt.ts`, `server/engineeringPlan.ts`): architecture, services, per-record API contracts
  (list, create, read, change, status change that rejects a forbidden change, one endpoint per integration; roles and 403/404/409/422
  cases), events, quality targets with numbers and how each is verified, security controls, integration contracts, backlog with
  acceptance lines, deployment, risks, test strategy. `buildApiContracts` always gives the package real contracts (the package no longer
  lists one placeholder endpoint per module). Sections a model leaves empty are filled from `buildEngineeringPlan`; too few contracts are
  replaced. Shown by `EngineeringPlanPanel`.
- **BRD**: the definition prompt also asks for `nonFunctionalRequirements` and `risks` written for the product; the BRD tab shows
  them instead of the standard list when present.
- `npm run check:docs` covers it with model stand-ins (omitted rules, invented codes, bad JSON, empty answers, all providers failed).
  `npm run check:live` now also runs both steps and checks coverage, payload field names, contracts per record and quality targets.
  Nothing here has been run against a real model yet: run `npm run check:live` and read the report.

## Solution Approach Note (AI-written, with a rules-based baseline)

The Approach Note tab is written by a model from the finished BRD (Gemini first, Claude as backup; same router, cache, limits and
Retry banner), and derived by rules when no model answers. The tab says which (`origin`).
- **Prompt** (`server/approachPrompt.ts`, reads `definitionDigest`): executive summary, problems (stated first, inferred ones start with
  "Inferred:"), unconfirmed assumptions, solution per module, 2-4 real design options with a proposed pick, three phases covering every
  module with exit criteria, specific risks, and a proposed answer for every open question (`recommendations`, by Q-number).
- **Service** (`server/approachNoteService.ts`): the server sets the owning team and date of each decision (`decisionsFor`, from the
  question's audience and urgency), adds any module the model left out of the roadmap (`addedForCoverage`), ignores unknown question refs,
  and falls back to the rules-based note when the model wrote no phases and no solution.
- **Rules-based note** (`src/services/approachNote.ts`, `buildApproachNote`): problems from the BRD's problem statement, every module in
  the roadmap, the BRD's own AI-written risks first, then risks implied by the definition's state. No fixed boilerplate wording.
- Stored on `definition.approachNote` with `basedOn` (BRD fingerprint); a changed BRD makes it stale and it is rewritten when the tab is
  opened. `npm run check:approach` covers it with model stand-ins.

## Hash-chained ledger (generic; `server/proofChain.ts`, `src/services/proofChain.ts`, `src/components/ProofChain.tsx`)

When the BRD says records are hash-chained, tamper-evident, Merkle-anchored or an append-only ledger, the prototype gets ONE ledger
screen the user can try: blocks linked by a real SHA-256 (`src/services/sha256.ts`, computed in the browser), **Verify chain**,
**Edit this record** (tamper), **Recompute all hashes (hide it)** and **Add record**. Editing a block breaks it and every block after
it (hashes are recomputed forward from the genesis); recomputing every hash looks consistent but the published anchor (head hash of the
records sealed first) no longer matches; a record appended later is a valid extension.
- **Trigger** (`needsChain`): a record with a previous-hash field and its own hash field (`chainEntity`), or BRD text (objective, modules,
  rules, screens, record descriptions, integrations) matching hash chain / tamper-evident / cryptographically chained / Merkle /
  blockchain / an append-only ledger. A plain "append-only audit log" is boilerplate and does NOT trigger; the engine's own generic
  blueprint wording (`br-bp-<n>`, `scr-bp-*`, `ent-bp*`, `mod-bp*`) is ignored.
- **Who builds it**: the design prompt (`LEDGER_RULES`, only when `needsChain`) asks the AI to mark one screen `ui.chain` with its table
  as the records in sealed order and never to write hashes; `withProofChain` (end of `withDocuments`, so after the BRD, after the design
  and offline) guarantees it: an AI-marked screen is kept, a screen bound to the chain record gets the marker, otherwise one dedicated
  `scr-chain-1` screen is added (columns from the chain record's business fields, or one row per lifecycle step). Idempotent; a later design that
  drops the marker gets it back on the same screen.
- **Who did what is always shown.** `ui.chain.by` is 'AI' (the design marked its own ledger screen) or 'FACTORY' (`withProofChain` attached it),
  and `ui.addedBy = 'FACTORY'` marks a whole screen the factory added. The panel prints one of three labels (`PROVENANCE_TEXT`): screen designed by
  the AI (hashing is the factory's), added by the factory (not designed by the AI), or ledger added by the factory to an AI screen. A factory screen
  is never counted as the AI's (`designedScreenCount`, `factoryScreenCount`, `isPrototypeDesigned` in `src/services/prototypeState.ts`); the design bar
  and the toast say "+ N added by the factory". If the AI marks its own ledger, the factory's earlier ledger screen is removed.
- `ui.chain = { title, note?, ledgerOnly?, by? }` (`ledgerOnly` hides the plain table). `npm run check:chain` (SHA-256 vs Node, chain logic, trigger,
  screen, prompt, the real panel in jsdom, domain neutrality; needs jsdom like `check:ui`).

## AI usage control (`server/usage.ts`)

Who spent what, per BA and project, with limits, a monthly budget and a response cache. Settings in `.env.example`.
- **Identity**: the browser asks the BA's name once (`IdentityPrompt`) and creates a project id on New Initiative
  (`src/services/aiSession.ts`); every `/api` call carries `X-User` and `X-Project-Id`. Self-declared: team
  accountability, not security.
- **Router order** (`llmRouter.ts`): no key for the task's providers -> local engine (not metered); cache hit (same
  task + prompt) -> saved result, free and not counted; over a limit -> local engine with a notice; else the task's
  providers in order.
- **Click** = one AI button press that reached a provider. Tokens come from the provider responses
  (`recordTokens` in both clients, including unusable answers and Gemini thinking tokens). Calls with no tokens
  (network failure) are not counted.
- **Limits** (rolling 24 h): per project per button (3), per BA per button (3), BA daily tokens (300k); team monthly
  budget in USD ($50). Over a limit the request is answered offline, never refused.
- **Notices**: `X-AI-Notice` response header (tokens used and cost, cache reuse, limit reached) -> toast.
  `GET /api/usage` -> the BA's tokens and per-button counts, the project's counts, and the team's month by BA/day,
  shown by `UsagePanel` in the header.
- Prompts must not embed timestamps or random ids, or the cache never hits (the server sets identity fields).
- Storage: `DATA_DIR/ai-usage.json` and `DATA_DIR/ai-cache/` (gitignored). Costs are estimates from list prices
  (`AI_PRICE_<MODEL>` overrides). `npm run check:usage` covers limits, budget, cache, metering and the router.

## Reading uploaded files (`src/services/materialExtractor.ts`)

Files are read in the browser at upload; the text becomes `contentSnippet`, which the AI prompts, the offline
engine and the brief parser already use.
- Word (.docx: paragraphs, tables as `a | b | c` rows), PowerPoint (.pptx: slide text in order plus speaker
  notes), Excel (.xlsx/.xlsm: every sheet by name, rows as `a | b`, up to 500 rows a sheet) via JSZip; PDF via
  pdf.js (`pdfjsBrowser.ts`, loaded only when a PDF is uploaded; its worker is a separate build asset); text, CSV,
  Markdown, JSON as written.
- Not read, with a plain-language note to the BA: images and audio (asks for a description or transcript), old
  .doc/.ppt/.xls (asks to Save As the new format), scanned PDFs (almost no text per page), damaged or
  password-protected files. Unread files still tell the AI they exist.
- Each file is capped at 40,000 characters (about 10k tokens); a cut is stated in the text and the note.
- `UploadedMaterial.extraction` holds the result (`read` / `partial` / `not-read` / `error`), shown as a badge per
  file; the eye icon shows exactly the text the AI will read. Understand Business waits until every file is read.
- `npm run check:materials` reads real Word, PowerPoint, Excel, PDF and text fixtures (`scripts/fixtures/materials`)
  plus the unreadable cases.

## Questions for two audiences (`src/services/questionAudience.ts`)

Every clarification, gap, conflict and open question carries `audience`: `BU` (BU Team) or `TECH` (BA & Tech Team).
- **BU Team**: business flows, rules, user journeys, KPIs, in plain language. **BA & Tech Team**: data design,
  interfaces, architecture, security, system limits.
- The AI is told the rule (`QUESTION_AUDIENCE_RULES`, `server/questions.ts`) and must label each question. The server
  then checks: a question with technical vocabulary (`technicalTerms`) goes to TECH whatever the model said; a BU
  question whose "impact" text has jargon gets a plain impact line. Words that are also business language in some
  industries (server, tenant, protocol, container, queue, polling) count only inside a technical phrase.
- When a team has no questions, standard ones are added: 6 plain BU questions built from the BU's own nouns
  (approval, timings, KPIs, skipping steps, who sees what, today's problems) and 5 tech ones.
- Screens show "1. BU Team" and "2. BA & Tech Team" as separate sections, each with its own count and its own
  copy-for-email; the engineering package lists open questions per team. Old saved projects are sorted on the fly
  (`forAudience`, `labelOpenQuestion`).
- `npm run check:questions` covers the classifier, the standard questions, the offline pipeline, the LLM path
  (a jargon BU question is moved) and domain neutrality.

## Field constraints & validation (domain-neutral)

The factory infers each entity's compulsory fields and validation rules for ANY domain; the code has
no domain knowledge. Nothing in the engine, the prompt rules or the form may name a business domain.
- **Model** (`src/types.ts`): `DataFieldDefinition` gains optional `constraints` (format, length, pattern,
  range/step/precision, enumValues, unique, immutable, sensitivity), `origin` (BU / INFERRED / SYSTEM) and
  `source` (user / system / derived). `DataEntityDefinition` gains `lifecycle`, `rules` and
  `crossRecordRules`. All optional, so old sessions still load. Legacy `type` strings such as
  `string(17)` or `enum(A, B)` are parsed into constraints.
- **Engine** (`src/services/validationEngine.ts`): pure TypeScript, imported by both the browser and
  Express. `validateRecord`, `evaluateRules`, `canTransition`, `withSystemFields`, `entityToSQL`.
  Rule vocabulary: conditional, compare, requiredTogether, mutuallyExclusive. Edit rules here once, both
  sides change.
- **System fields**: `id` (unless a business key exists), `createdAt/By`, `updatedAt/By`, `rowVersion`, plus
  the lifecycle status field. Injected by the server for every entity; clients may not send them.
  Existing fields with alias names (`created_at`) keep their name but take the system constraints.
- **Untrusted patterns**: model- and client-supplied regexes go through `isSafePattern` (length cap, no
  backreferences, no quantified group with an unbounded quantifier or alternation). Unsafe ones are dropped
  with a warning in `definition.constraintWarnings`.
- **Inference**: `FIELD_INFERENCE_RULES` (server/constraints.ts) is added to the definition prompt.
  `normalizeDefinitionConstraints` sanitises the result, drops rules that reference unknown fields, marks
  provenance, and `finalizeConstraints` adds the BU review question `oq-constraint-validation`. Fields the
  local engine invents are marked INFERRED even when the entity is confirmed.
- **API**: `POST /api/validate-record` `{ entity, record, mode, existing? }` -> 200 `{valid:true}`,
  422 `{valid:false, issues[{path,code,message}]}`, 400 malformed, 413 over 1 MB. Stateless: nothing is
  stored. Rules that need storage (uniqueness, capacity, references) are NOT checked; they are listed as
  `crossRecordRules` and written into the engineering package for the real backend.
- **Engineering package**: SQL now has NOT NULL / UNIQUE / CHECK / enum constraints and section 8 of the
  requirements document lists fields, lifecycle and rules.
- **UI**: a `form-wizard` screen renders `EntityForm` (real inputs, blur validation, conditional
  fields, stable steps, no double submit, server verdict) for `ui.entity`, else an entity whose name
  appears in the screen text. The Data Entities tab shows constraints and provenance; the BU can Confirm
  an inferred field or toggle Required in edit mode. Editing the other constraints is not built yet.
- **Checks**: `npm run check:transactions` (business documents), `npm run check:repair` (repairing AI answers, corrective retry), `npm run check:live` (real AI, needs a key; not part of the offline set), `npm run check:prototype` (AI-designed prototype, reference screen), `npm run check:materials` (reading uploaded files), `npm run check:questions` (BU / BA & Tech question split), `npm run check:thin` (name-only pipeline), `npm run check:usage` (AI usage control), `npm run check:routing` (per-task model routing), `npm run check:depth` (deep-dive directive on every AI click), `npm run check:quality` (test-case quality bar, readable choice lists), `npm run check:export` (stand-alone prototype file), `npm run check:pack` (BU demo pack), `npm run check:package` (package implementation mode), `npm run check:word` (Word documents and the all-documents pack), `npm run check:stream` (dropped Gemini streams), `npm run check:validation` (engine, three unlike domains, route, SQL, pipeline) and
  `npm run check:ui` (drives the real form in jsdom; needs `npm install --no-save jsdom --legacy-peer-deps`).

## Prototype UI

**Build Prototype = research, then design.** Without a reference screen, `research-prototype` runs first
(`buildResearchPrompt`, web search: Gemini Google Search grounding / Claude `web_search_20260209`; JSON in text, validated
by `DesignResearchSchema`, pages read become `sources`): the AI finds 3-4 real, well-regarded apps doing the same kind of
work, what to borrow from each, the visual direction and a pattern per screen. The brief goes into the design prompt and
is kept as `definition.designResearch`, shown under the app as "How the AI designed this prototype". If research fails
the design still runs from the definition alone. With a reference screen there is no research: the screenshot wins.
Research may name real comparable products it found (owner's decision, 17 Oct 2026); the prompt code itself names
none, and only layout and interaction patterns are borrowed, never names, logos, wording or data.

The design returns `theme` (`uiTheme`: primary/accent hex, sidebar dark/light/brand, density) and per screen `device`
(`phone` for a screen an outside party uses on their own phone), optional `chart` (bar/line/donut), `board` (cards in
stage/status columns) and `timeline` (record history), cleaned by `cleanTheme` / `cleanUIBlocks`. The offline engine
fills the same blocks (trend and per-stage charts, status board, record history, phone screen for a stage owned by an
outside-party role word) and a colour picked from the product name (`themeFor`).

**The app frame** (`AppShell.tsx`): the prototype is shown as the finished application: left menu (screens grouped by
module), top bar (search, bell, signed-in sample user for the selected role), page header with the main action, in the
product's theme (CSS variables `--brand`, `--brand-accent`). Factory controls live in one slim bar above it ("Design
tools" opens the reference-screen bar and the instant customizer); notes, rules and the research sit below it.
Blocks are in `UIBlocks.tsx` (status chips, chart, board, timeline, phone frame).

**Build Prototype is AI-designed** (`server/prototypePrompt.ts`): the AI gets the BU's process (stages in order and
who does each, from `blueprintBrief`), users, journeys, records with status values (system fields hidden), rules and
every screen's job, and designs each screen for that job in the BU's own words. Optional **reference screen**
(`PrototypeDesignBar`: upload, shrunk to 1400 px JPEG in the browser, `referenceImage` on `/api/generate-prototype`,
checked by `server/referenceImage.ts`, max 4 MB, part of the cache key): the AI copies its layout, never its words or
data. The prompt names no company, product or industry; `inspiredBy` is a generic pattern name.
- `ui.origin = 'AI'` marks AI designs (definition and prototype). Build Prototype reuses a prototype only when every
  screen is AI-designed, so offline designs (from an AI outage or no key) always go back to the AI. "Design / Redesign
  with AI" forces a new design. Screens the AI skips keep an offline design. `npm run check:prototype` covers it.

Each screen carries a `ui` blueprint (`ScreenUISpec`: kpis, filters, sample table, detailPanels,
primaryActions, benchmarkNote) generated on every run, not only in benchmark mode.
**The BRD asks for each screen's skeleton only** (`UI_SKELETON_RULES`, benchmark.ts: layout, KPI names, filters, table title and
columns, actions, `entity`; no sample rows, KPI values or panels). Measured: Google ends one Gemini answer stream at about 370 s whatever
is flowing (the cloud test proxy kept a Google download open 460 s), and Argon writes about 104 tokens/s, so a BRD with sample data plus
the depth rule (37-40k tokens) could not finish. The sample data was thrown away by Build Prototype anyway. `completeScreenSkeleton`
(blueprint.ts) fills what the skeleton leaves empty, deterministically and keeping every name the model chose: rows for its columns (the
column's own field from any record, the lifecycle's states for a status column, values guessed from the column's words otherwise), KPI
values that fit each label, filter chips that really match the rows, detail panels. A model that does write sample data keeps it.
`npm run check:skeleton` covers it. `ScreenCanvas.tsx`
renders it per `layoutType` (dashboard, table-detail, split-view, form-wizard, profile-360, transaction) with row
selection, filters, search, read-only role locking and a badge on benchmark-derived screens. Sample
values are illustrative. Screens without `ui` (older definitions, the demo pack) fall back to the
hand-built canvases in `PrototypeScreen.tsx`. Table rows are forced to the column count on the server.

### Business documents (transaction screens)

The core of every prototype: the documents users create and move through the process (whatever the BU calls them).
- **Model** (`src/types.ts`): `ui.document: TransactionDocument` on a `transaction` screen: `name`, `numberPrefix`,
  header `sections` of typed `fields` (text, long-text, number, money, percent, date, select, lookup, email, phone,
  checkbox; `required`, `readOnly`, `sample`), optional `lines` (columns + quantity/price/discount/amount column
  names), `totals` (currency, header discount %, tax label/%), `states`, `actions` (`from`, `to`, `role`,
  `needsReason`, `creates` = convert to the next document) and `related` (`from`, `next`).
- **Maths and workflow** (`src/services/documentMath.ts`, browser and server): line amount = qty x price less
  discount %, totals, money format, `actionsFor`, `missingRequired`.
- **AI**: `DOCUMENT_RULES` (`server/prototypePrompt.ts`) and the BRD's "BUSINESS DOCUMENTS FIRST" rule: list the
  documents per process, one transaction screen each; the AI may add up to 4 `scr-doc-…` screens (name, module,
  purpose), added with nav and module by `addDocumentScreen`. `cleanDocument` (`server/documents.ts`) repairs the
  document (kind synonyms, a select needs 2+ options, unique labels, rows fitted to columns, amount column added,
  real states only, step actions when none).
- **Offline / guarantee**: `withDocuments` (called by `ensureScreenUI` and after the AI BRD) builds a document from the
  screen's record (`documentFromEntity`: business fields only, never system/status/id fields; lines from the brief's
  parts; states and actions from the lifecycle) and turns the first register screen into a transaction screen when
  there is none (its KPI tiles are dropped). The first action is "New <document>".
- **Readable choices**: a model copies the record's codes into choice lists (`CRITICAL_SAFETY_HAZARD`, `EQUIPMENT_ASSET - Reciprocating Compressor`).
  `readableOption` (documentMath.ts) writes the code part as words (acronyms stay: `SLA_BREACH` -> `SLA Breach`) and keeps a descriptive tail;
  `humanizeDocumentStates` applies it to statuses, the options and samples of select fields, line-column options and the sample lines under
  them, on the server (`cleanDocument`) and again when a document is shown, so projects saved earlier are fixed too. Option and sample
  share one length limit so a sample is always one of its options.
- **UI** (`TransactionScreen.tsx`): document list with status chips and search -> New / open -> header fields, line
  grid with Add line and live totals, workflow buttons (reason when needed; required fields checked before leaving
  the first status; fields lock after it), status stepper, document chain, history. Transaction screens come first.
- `npm run check:transactions` (maths, cleaning, offline pipeline, AI stub, neutrality, the real screen in jsdom);
  `check:live` reports each product's business documents.

## Export prototype (stand-alone HTML; `src/viewer`, `server/prototypeExport.ts`, `src/services/prototypeModel.ts`)

The **Export prototype** button (Interactive Prototype step) saves the finished application as ONE `.html` file that opens in any browser by
double-click: no install, no server, no key, no network (system fonts, nothing external), view only, sample data. Meant for showing the BU.
- **Viewer** (`src/viewer/`): `PrototypeViewer` = the same `AppShell` + `ScreenCanvas` as the in-app prototype, a slim "PROTOTYPE · view only"
  bar and the role switcher; none of the factory's controls. `main.tsx` reads the definition from `<script id="prototype-data" type="application/json">`.
  `validateShim.ts` answers the form's `/api/validate-record` call inside the page with the same engine and sanitising as the server
  (`validateRecord`, `normalizeDefinitionConstraints`); every other `/api/` call gets 404, so the file never reaches a network.
- **Shared logic** (`src/services/prototypeModel.ts`): `prototypeScreens` (documents first), `prototypeRoles`, `isReadOnlyRole`, `sampleUserFor`,
  `shellActionFor`, used by both `PrototypeScreen` and the viewer so they cannot drift apart.
- **Build**: `vite.viewer.config.ts` makes `dist-viewer/viewer.js` + `viewer.css` (IIFE, about 330 KB + 74 KB; `npm run build:viewer`, also part of
  `npm run build`; gitignored). `POST /api/export-prototype` (no model call) assembles the file: styles + the definition (only
  screens, records, roles, theme: no tests, plans, proposal or research) + the script. Outside production the viewer is built on the first export
  and rebuilt when `src/` is newer; in production it must have been built (`npm run build`). Data and script are escaped for a `<script>`
  element (`jsonForScript`, no `</script`, `<!--` or line separators), so hostile text in a name cannot add a script.
- `npm run check:export` builds the real file and uses it in jsdom (every screen opens, roles, a document, the form check, no factory controls,
  no network, hostile text; needs jsdom like `check:ui`).

## BU demo pack (`server/demoPack.ts`, `src/services/brdDoc.ts`, `src/services/docRender.ts`)

The **BU demo pack** button (Interactive Prototype step) downloads ONE ZIP for the business, nothing commercial in it:
`README.txt`, `1-Prototype.html` (the Export prototype file), `2-Business-Requirements-Document.docx`, `3-Solution-Approach-Note.docx`,
`4-Review-Sheet.docx` (real Word files; BU questions numbered with an empty "Your answer" column, assumptions to confirm, and
a keep/change/remove table of every proposed item). `POST /api/export-demo-pack` (no model call) -> application/zip.
- BRD items are labelled by basis (stated / proposed: please confirm / unclear / missing); only BU-team questions are shown.
- Never included: test suite, engineering plan, scope baseline, estimate, proposal, design research, rates, allowance, keys.
  `check:pack` plants SECRET- markers and forbidden words (person-days, INR, SOW, contingency, allowance...) to prove it.
- `docRender.ts` is the shared section model (Markdown, and the old Word-openable HTML `.doc` renderer, still used by `proposalHtml`);
  `docx.ts` writes the real `.docx`. `npm run check:pack` (needs jsdom).

## Word documents (`src/services/docx.ts`, `src/services/techDoc.ts`, `server/wordPack.ts`)

Every document is written as sections (`Block` = paragraph (optionally bold) / bullet list / table) and rendered to Markdown, HTML `.doc` and a
**real `.docx`** (`renderDocx`: JSZip only, no library; browser and server). Title, intro, numbered headings, real bullets, tables with a repeating
shaded header row (a label/value table with an empty header has none), `tall` rows to write in, a bold footer row, notes, page number footer,
file properties. Column widths follow the content but never squeeze a label below its longest word; a section with a table of 6+ columns is
set in landscape (section breaks), the rest portrait. A spacer paragraph follows every table (Word merges adjacent tables). Text is
XML-escaped, control characters and broken surrogate pairs are dropped, line breaks become Word line breaks. **Deterministic**: pass `now`;
`createFolders: false` (JSZip would stamp folder entries with the current time).
- **BU demo pack**: BRD, approach note and review sheet are `.docx`. **"All docs (Word)"** (Interactive Prototype step) and **"All documents as Word
  (.docx)"** (Engineering Package step) -> `POST /api/export-word-pack` `{ productDefinition, engineeringPackage? }`: a zip for the TEAM with the BRD,
  approach note, review sheet, test suite (`testSuiteSections`), engineering plan (`engineeringSections`; the Engineering Package step's plan when
  built, else the rules-based one) and the proposal / SOW (with effort, rates, RASIC, fee; DRAFT until the scope is confirmed), plus a README that
  says it is INTERNAL because it holds costs. Proposal screen's "Download Word" is a `.docx` too (Markdown still offered).
- `npm run check:word` covers the package (parts, relationships, well-formed XML), text, tables, orientation, escaping, determinism, the pack
  (content of every document, package mode, no costs in the BU pack) and, where LibreOffice is installed, opens every file in it
  (`scripts/docxToHtml.ts` reads a docx for the checks). Needs jsdom.

## Package implementation mode (`src/services/fitGap.ts`, `server/fitGapPrompt.ts`, `server/fitGapService.ts`, `src/components/FitGapPanel.tsx`)

For initiatives that implement a platform the business has chosen (an ERP, CRM, HR or ITSM suite, a data platform...) instead of building
a new application. `delivery: { kind: 'custom' | 'package', platform? }` on the understanding and the definition (`DeliveryPicker` on the
create screen; switchable later in the BRD's **Fit-Gap** tab). The platform is whatever the BA types: the code and prompts name none
(UI suggestions only), the model brings its own knowledge of that platform and must mark uncertain fits "(to be confirmed)".
- **Prompts**: `packageDirective(platform)` is added to Understand Business and the BRD (requirements as processes to match to the
  standard, screens = the work users do on the platform, records = data to hold or migrate, process-change questions for the BU).
- **Fit-gap** (task `generate-fit-gap`, Gemini first, Claude backup, opens once per BRD + platform or "Assess with AI"): per requirement the
  area, traces, fit (`standard` / `configure` / `develop` / `process-change` / `third-party`), the platform feature, the gap, the development
  object type (Report, Interface, Conversion, Enhancement, Form, Workflow) and complexity; migration objects, organisational structure,
  role access and open points. The server numbers rows (FG-01...), adds a row for every rule and integration the model left out
  (`ensureFitGapCoverage`, `addedForCoverage`), types every development row, and adds every record as a migration object. Stored on
  `definition.fitGap` with `basedOn` = `fitGapSignature` (BRD + platform). `buildFitGap` is the rules-based baseline from the BRD's shape
  (integrations = interfaces, dashboards = reports, documents = standard transaction + form, rules = configuration, records = migration)
  and says it must be confirmed by a platform consultant.
- **Estimate** (`estimate.ts`): a package definition is sized from the fit-gap trimmed to the approved scope (`fitGapForScope`):
  preparation, fit-gap workshops, architecture, landscape, configuration per area, development per object type, interfaces, third-party,
  data migration, roles and authorisations, SIT, UAT, training and change, cutover, hypercare, PM 12%. Same allowance, rounding and
  days x rate rules. Package team (`PACKAGE_ROLES`: functional, technical, integration, data migration consultants, platform administrator),
  package RASIC parties (client key users own data and test) and milestones. Old rate cards gain default rates for the new roles.
- **Documents**: the BRD (and the demo pack's BRD) adds the fit-gap, development objects, data to bring in and platform set-up; the review
  sheet asks the BU to agree each process change; the proposal says the platform is implemented, migration is in scope, licences are not.
  No effort or money in the fit-gap text. The test suite, engineering plan and prototype are unchanged in this mode.
- `npm run check:package` covers it (delivery cleaning, prompts, rules-based and AI fit-gap with stand-ins, estimate, scope cuts, RASIC,
  documents, demo pack, no platform names in code, domain neutrality).

## Demo tour (`scripts/demo-tour/`, `npm run demo:tour`)

A guided tour of the whole factory for a BU, a CHRO or a client: ONE self-contained HTML file (`demo-tour/out/tour.html`, about 6 MB) built from a
recording of the REAL app running one requirement end to end (HR joiner onboarding on SAP SuccessFactors, a package implementation). Also
`tour.page.html` (no download links, no embedded prototype) for publishing as a page. Output is gitignored (`demo-tour/`).
- **How it is made**: `capture.cjs` (Playwright) drives the running app through every step (create, understand, BRD and each tab, fit-gap, approve,
  prototype with roles / a document / validation errors, change impact, blueprint, tests, engineering, proposal with all five tabs, AI usage panel),
  takes a screenshot of each screen and the position of every component worth pointing at (`pins`, as percentages, so they scale), clicks the real export
  buttons (BU pack, all-documents Word pack, exported prototype, project backup), renders the downloaded Word files page by page with LibreOffice, and
  opens the exported prototype at phone size. `facts.ts` reads the project backup so every number in the tour is real. `build.cjs` writes the HTML.
  `spec.cjs` is the flow and the requirement text; `content.cjs` is what is said about each screen (title, lead, "worth noticing", one note per pin).
  Targets are `btn:` / `btnx:` (exact) / `text:` / `textx:` / `css:` / `lbl:` / `ph:` / `up:N:` (ancestor) / `union:a||b` / `rect:x,y,w,h`; a pin that is
  off screen is skipped and logged. `capture.cjs` writes `dbg/*.png` (pins drawn on) to review them; `TOUR_POST_ONLY=1` redoes only documents and phone pictures.
- **Tour features**: chapter rail (a bottom sheet on phones), per-screen figure with numbered call-outs linked to a legend (hover, tap, keyboard),
  Enlarge (zoom and pan), **Present** mode (one screen at a time, arrow keys, fullscreen), a gallery of the real Word pages with zoom, the two packs
  (sample downloads work in the stand-alone file), a working copy of the exported prototype inside the page, phone-framed screenshots, FAQ, and a
  reuse chapter. Light and dark themes; no horizontal scroll at 390 px; works offline (fonts fall back).
- **Honesty**: when no AI key is attached the tour says so ("recorded with the built-in rules engine"). Run with a key and `TOUR_AI=1` (longer waits) to
  record the AI version: `npm run dev` in one terminal with the key in `.env`, then `TOUR_AI=1 npm run demo:tour`. The 15% allowance is never shown or mentioned.
- Needs Playwright, ImageMagick (`convert`), LibreOffice (`soffice`) and poppler (`pdftoppm`, `pdftotext`) installed on the machine; none is a project dependency.
- Vite is told to ignore `demo-tour/` (`vite.config.ts`), because generated files inside the project folder would otherwise reload the page mid-recording.

## Project backup (`src/services/projectFile.ts`)

The session is auto-saved only in the browser (`localStorage`, one project at a time; New Initiative clears it). The header has
**Export** (downloads the whole session as `<Product>_<date>.json`: kind/version/exportedAt + the saved state) and **Import**
(file picker; checks kind, version and the shape of each part, confirms before replacing open work, starts a new AI-usage project id).
No login or server storage involved: the file is the copy. `npm run check:project` covers the file format.

## Part 2: approved scope, effort, cost, RASIC and the Proposal / SOW (step 9 "Proposal & SOW")

The BU may trim the BRD before approving it, so the proposal is built from the **approved scope**, never from the first draft.
- **Scope baseline** (`src/services/scope.ts`, `definition.scopeBaseline`): every BRD item (modules, screens, records, rules,
  integrations, journeys) is an in/out flag. `setIncluded` (a module cut cuts its screens), `addScopeItem` (BU additions, change `NEW`),
  `applyScope` (the BRD as approved: cut items gone, added items present), `scopeSignature` (a changed scope makes the written text
  stale), `currentScope` (stored baseline only while it matches the BRD's `testSuiteSignature`, else a fresh all-kept one + `stale`).
  The BA confirms it (`confirmed`, `approvedBy`, `approvedOn`); until then the document is marked DRAFT.
- **Final BRD upload**: read in the browser (`extractMaterialText`), sent to `POST /api/reconcile-scope`; a model (`reconcile-scope`,
  Gemini first) says per draft item kept/removed and lists additions; `matchScopeToText` (name / word matching) answers with no key and
  decides any item the model skips. Unknown ids are ignored. Decisions are suggestions: the BA reviews each line, then confirms.
- **Estimate** (`src/services/estimate.ts`, pure, browser + server): high-level person-days per activity, split **functional /
  technical**, each row with its `basis`: mobilise, requirements, architecture, UX design, platform, one build activity per module
  (screens by layout + share of records and rules), one per integration, hardening, test (~2 cases per rule + 1 per screen/journey),
  performance/security, UAT, training, deploy, hypercare, project management (12% of the rest), with an **estimating allowance** (`rateCard.allowancePct`, default 15%) built into every activity's days: it is not a line of its own and no
  percentage appears in the document, the screens' text, the AI prompt or the AI's text (tests enforce it); the document says only that the
  estimates "include an allowance for clarification, rework and risk within the approved scope" and that new requirements need an approved
  change request. 'How estimated' names what an activity depends on (counts), never the arithmetic. The percent is edited under
  "Internal pricing" on the Cost & team tab (collapsed). A figure the BA types is final (not scaled). The price is exactly days x rate: there is no cost contingency and
  rates are never adjusted (an activity of 10 days is shown as 11.5; the total is scaled then split, half-up to one decimal). The BA can change any figure
  (`proposal.adjustments`, flagged "adjusted"). `ROLES` (8), `defaultRateCard` (illustrative INR day rates, Indian digit grouping via `formatMoney`; `isDefault` until edited, `currentProposalState` upgrades an untouched old USD default;
  currency, utilisation, max people per role, `daysPerMonth` default 20). **Person-months** (`toMonths`, `rateCard.daysPerMonth`): the Effort tab and a
  document section "Effort in person-months" show the same effort by activity (functional / technical / total), by role and by phase; the month
  length is stated in the document and changes months only, never days or cost. Each activity's roles add up to its total exactly. Team (days, rate, cost, indicative people), phases (weeks, days, cost; project
  management spread by share), milestones (payment %, amounts add up to the total exactly), duration, **RASIC** (`RASIC_PARTIES` x
  activity type; one A and at least one R per row). Numbers are never asked of a model.
- **Words** (`src/services/proposalNarrative.ts`, rules-based baseline; `server/proposalService.ts` + `server/proposalPrompt.ts`, task
  `generate-proposal`, Gemini first): executive summary, background, objectives, approach, deliverables, assumptions, exclusions,
  client responsibilities, risks, acceptance criteria, governance, change control, commercial terms. The server keeps what a model must
  not own: what the business removed is always listed as excluded, the fee line is the engine's, and a model sentence carrying a money
  figure is dropped. Standard terms are starting wording for legal review. Stored on `proposal.narrative` with `basedOn` (scope signature).
- **Document** (`src/services/proposalDoc.ts`): one section model rendered as the on-screen document, Markdown and Word (a real `.docx`, see
  "Word documents"). Doc kind: Proposal / RFP Response / Statement of Work.
- Everything lives on the definition (`scopeBaseline`, `proposal`), so Export / Import carries it. `npm run check:proposal` covers scope,
  estimate maths, RASIC, narrative, document, the AI path (model stand-ins) and domain neutrality.

## Depth rule: the best answer on every AI click (owner's standing instruction; `server/depth.ts`)

Every substantial AI task is sent a deep-dive directive as the **system instruction** (Gemini `systemInstruction`, Claude `system`) on
every path: the normal call, the web-search call and Gemini's corrective retry. It tells the model to read all the input, work as the
best expert at that task would, stay specific to the input's own names, never invent facts or cite real companies, meet every count
and coverage requirement, self-check point by point before answering, and answer only in the asked format; the task prompt's own rules
win. Each task also gets one line saying what "the best answer" means for it (`FOCUS`). Change Impact (`analyze-change`, small fast
model, 2,048-token ceiling) is left out. `DEPTH_VERSION` is part of the router's cache key (`routerCacheKey`), so answers written under an
older directive are never served again: bump it whenever the wording changes. New AI tasks must get a `FOCUS` line. Deeper reasoning uses
more output tokens (thinking counts toward the ceiling): watch the `output N of ceiling` log lines and raise a ceiling in routing.ts
rather than shorten the directive. `npm run check:depth` covers it (both providers via stand-in clients, all three paths, the cache key).

## Notes for live runs (owner's personal Google project; no secret stored here)

- The live check ran on **Vertex AI, project `fine-century-509208-c7`** (location `global`), service account
  `vertex-app-runner@fine-century-509208-c7.iam.gserviceaccount.com`, using the owner's uploaded key file `ec3421ae-gcp-key.json`.
- **The key file was deleted from the session (2 Nov 2026) at the owner's request.** It is NOT in the repo (never commit one). To run
  `npm run check:live` again, ask the owner to attach a key file again (or a new key for the same service account), then set
  `GOOGLE_GENAI_USE_VERTEXAI=true`, `GOOGLE_CLOUD_PROJECT=fine-century-509208-c7`, `GOOGLE_CLOUD_LOCATION=global` and
  `GOOGLE_APPLICATION_CREDENTIALS=<path to the file>` in the shell (not in a tracked file), run `npm run check:gemini` first, then the live check.
- Deleting the local copy does not revoke the key at Google: the owner should delete that key under IAM > Service Accounts > Keys
  (or create a fresh one when needed).
- Last live results: all steps passed on Argon; BRD takes ~360 s, close to Google's ~370 s stream limit (watch item).

## Conventions
- Output shapes are zod schemas in `server/aiSchemas.ts`: enforced by Claude structured outputs
  and validated after parsing for Gemini. Keep them in sync with `src/types.ts`.
- Gemini follows the JSON shape written in the prompt, Claude follows the schema. Where they differ
  (`evidenceMapping`), pass a `coerce` function to `callLLMJSON`.
- Identity fields (`id`, `version`, `timestamp`, `status`, `isApproved`) are set by the server after
  parsing, never trusted from a model.
- Do not send `temperature`/`top_p`/`budget_tokens` or `thinking: disabled` to Claude Sonnet 5.5 / Opus 5.5 (400); do not send `effort` to Haiku 4.5.
