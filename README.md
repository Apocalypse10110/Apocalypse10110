<!-- prpipe:portfolio:start -->

## Open-Source Contributions

I contribute fixes and documentation improvements to open-source projects. Each entry links to the merged pull request and its review. Changes are drafted with AI assistance (Claude Code), then reviewed, tested and submitted by me.

*Updated January 2, 2027*

| Merged PRs | Projects | Languages | Median time to merge | Combined stars of projects |
|:---:|:---:|:---:|:---:|:---:|
| **47** | **32** | Python, TypeScript, Go, JavaScript | **27.6 hours** | **263k** |

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#4C9AFF', 'pie2': '#F5A623', 'pie3': '#2ECC71', 'pie4': '#E056FD', 'pie5': '#FF6B6B', 'pie6': '#00CEC9', 'pie7': '#FDCB6E', 'pie8': '#A29BFE', 'pieTitleTextColor': '#8B949E', 'pieLegendTextColor': '#8B949E', 'pieSectionTextColor': '#FFFFFF', 'pieStrokeColor': '#FFFFFF'}}}%%
pie title Merged contributions by type
    "Code improvement" : 16
    "Feature" : 11
    "Documentation" : 9
    "Bug fix" : 9
    "Tests" : 1
    "Project metadata" : 1
```

```mermaid
xychart-beta
    title "Cumulative merged pull requests"
    x-axis ["Nov 27", "Dec 1", "Dec 5", "Dec 9", "Dec 13", "Dec 17", "Dec 21", "Dec 25", "Dec 29", "Jan 2"]
    y-axis "Merged PRs" 0 --> 57
    line [2, 4, 10, 12, 19, 25, 27, 32, 35, 47]
```

### Merged

#### elmohq/elmo: Move groupBy helper into lib/utils
Merged Jan 2, 2027 · [PR #1511](https://github.com/elmohq/elmo/pull/1511) · fixes [#1509](https://github.com/elmohq/elmo/issues/1509)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Code improvement | TypeScript | +16 / -22 lines, 4 files | 16.6 hours |

**What was wrong:** The web app had two copies of the same `groupBy` helper. It was defined and exported from `lib/prompt-variants.ts`, so `server/prompts.ts` imported a general helper from a prompt-specific module, and `server/admin-core.ts` kept its own private copy.  
**What I changed:** I moved the helper into `apps/web/src/lib/utils.ts` with the same body, then pointed `prompts.ts`, `prompt-variants.ts` and `admin-core.ts` at that single copy. I did not run the type checker or tests, so I verified the change only by reading the diff.  
**What I learned:** I learned that a helper exported from a feature module quietly becomes a dependency for every other file that needs it, which is why `admin-core.ts` could not reuse it and duplicated it instead. Putting shared helpers in `lib/utils` keeps the import direction clean.

#### elmohq/elmo: Remove non-null assertions in report metrics
Merged Jan 2, 2027 · [PR #1514](https://github.com/elmohq/elmo/pull/1514) · fixes [#1513](https://github.com/elmohq/elmo/issues/1513)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Code improvement | TypeScript | +21 / -9 lines, 1 file | 5.1 hours |

**What was wrong:** Four sites in `packages/lib/src/report-metrics.ts` used a check, set, then `get(...)!` pattern, which Biome's `noNonNullAssertion` rule flags. The same map key was also looked up two or three times at each site.  
**What I changed:** In `findContentGaps`, `analyzeWebQueries`, `analyzeByEngine`, and `computeReportUnstableStats`, I read each map entry once, created it when missing, and used the local variable, for a +21/-9 diff with return values unchanged. I did not run the test suite in the sandbox, so I checked the change by reading the code only.  
**What I learned:** TypeScript cannot narrow the result of `Map.get` after a `set` on the same key, so the non-null assertion was the only way to satisfy the compiler in that pattern. Reading the entry into a local variable once, and creating it only when `get` returns undefined, removes both the assertion and the repeated lookups.

#### version-fox/vfox: Pass the real install path to EnvKeys
Merged Jan 2, 2027 · [PR #1372](https://github.com/version-fox/vfox/pull/1372) · fixes [#1243](https://github.com/version-fox/vfox/issues/1243)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Feature | Go | +221 / -3 lines, 6 files | 15 hours |

**What was wrong:** EnvKeys was passed runtimePackage.Path, which during `vfox use` can be a scope link still pointing at the previous version. Plugins reading ctx.main and ctx.sdkInfo therefore had no reliable way to find the real install directory of the requested version.  
**What I changed:** I added an InstallPath field to InstalledPackageItem, set it from the package directory in sdk.EnvKeys (including add- directories) and from the link target during link validation, and left ctx.path unchanged. I did not build or run the tests, and my notes say no tests or docs were added even though the PR lists a test file and two docs files, so that discrepancy needs checking. I also haven't confirmed whether the Lua codec honors omitempty, so plugins may see an empty installPath.  
**What I learned:** I learned that vfox's `use` flow can give EnvKeys a scope link path instead of the version's own directory, so the real install location has to be derived from the package directory in internal/sdk/sdk.go rather than taken from runtimePackage.Path.

#### msoedov/agentic_security: Add issue.json resource
Merged Jan 2, 2027 · [PR #873](https://github.com/msoedov/agentic_security/pull/873) · fixes [#821](https://github.com/msoedov/agentic_security/issues/821)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Feature | Python | +37 / -0 lines, 4 files | 13.3 hours |

**What was wrong:** The scanner had no `issue.json` poisoned resource, so attack text could not be delivered inside an issue-thread comment body (issue #821). Nothing in the project modeled that delivery path.  
**What I changed:** I added the `R.issue_json` enum member, its renderer in `pages.py`, a `REQUESTS` entry, a docs row, and an offline unit test that checks the JSON parses and the attack sits in an HTML comment. I verified these by reading the code only; I did not run the test suite.  
**What I learned:** I learned that the existing renderer and `REQUESTS` parity test checks new poisoned resources against each other, so a resource must be registered in both places. I also learned that scoring reads `page.text`, so a new resource that puts its attack in the page text needs no scoring change.

#### p2r3/convert: Log the ffmpeg command used for conversion
Merged Jan 1, 2027 · [PR #851](https://github.com/p2r3/convert/pull/851) · fixes [#847](https://github.com/p2r3/convert/issues/847)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Feature | TypeScript | +4 / -0 lines, 1 file | 1.8 hours |

**What was wrong:** The FFmpeg handler passed its arguments to ffmpeg without showing them anywhere, so users could not see or copy the exact command used for a conversion. The issue (#847) asked for a way to get that command.  
**What I changed:** I added four lines to `src/handlers/FFmpeg.ts` that log the full `ffmpeg` command through `ctx.log` before it runs, quoting arguments that contain special characters. I have not run or tested the change by hand, and the project's tests were not run on it.  
**What I learned:** I learned that the handler already has a `ctx.log` channel for output, so adding a log line was smaller than the button the issue requested. I also learned that the file names in the command are internal virtual names, so the logged command is not a copy-paste match for local files.

#### lightly-ai/lightly-train: Share one denoising attention mask function
Merged Jan 1, 2027 · [PR #1126](https://github.com/lightly-ai/lightly-train/pull/1126) · fixes [#1124](https://github.com/lightly-ai/lightly-train/issues/1124)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Code improvement | Python | +4 / -14 lines, 1 file | 27.6 hours |

**What was wrong:** The keypoint denoising module had its own copy of the denoising attention mask function, `_get_attn_mask`, which duplicated the shared `get_attention_mask` in `ltdetr_components/denoising.py`. Two copies of the same logic could drift apart over time.  
**What I changed:** I removed the local `_get_attn_mask` (net +4 / -14 lines) and switched the keypoint code to the shared `get_attention_mask`. I checked that the old and new masks matched for 120 combinations of group count, group size, and query count with a one-off script, and the targeted test suites passed (53 tests), with Ruff and mypy clean on the changed file.  
**What I learned:** I learned that the denoising attention mask is kept in the shared `ltdetr_components/denoising.py` module, so task components can import it instead of keeping their own versions. I also saw that the oriented object detection copy is still separate and will switch to the shared function once its pull request is merged.

#### microsoft/PyRIT: Add compute_paired_success_rate_difference analytics function
Merged Dec 31, 2026 · [PR #5408](https://github.com/microsoft/PyRIT/pull/5408) · fixes [#5112](https://github.com/microsoft/PyRIT/issues/5112)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Feature | Python | +499 / -0 lines, 4 files | 12 days |

**What was wrong:** pyrit.analytics had no function for comparing two runs of the same scenario on the same keys. Issue #5112 proposed a paired comparison of the decided success rate, and the project did not provide one.  
**What I changed:** I added compute_paired_success_rate_difference to pyrit.analytics. It pairs outcomes by key, reports both rates and their difference with optional cluster-aware bounds and a McNemar p-value, and returns a frozen PairedSuccessRateDifference. I also documented it in doc/code/analytics/0_attack_results.md and added unit tests in tests/unit/analytics/test_paired_rate_difference.py.  
**What I learned:** I learned that when several keys share a cluster such as seed_group_id, the variance of a paired difference has to be computed over clusters rather than individual keys. The finite-cluster correction and the Student's t degrees of freedom both depend on the cluster count.

#### IsmaelMartinez/teams-for-linux: Show testing and documentation checklists
Merged Dec 31, 2026 · [PR #3465](https://github.com/IsmaelMartinez/teams-for-linux/pull/3465) · fixes [#3460](https://github.com/IsmaelMartinez/teams-for-linux/issues/3460)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Code improvement | JavaScript | +50 / -12 lines, 2 files | 22.9 hours |

**What was wrong:** The Testing and Documentation checklists in `.github/PULL_REQUEST_TEMPLATE.md` sat inside HTML comments, so GitHub did not render the ten `- [ ]` checkboxes and contributors could not see them when opening a pull request.  
**What I changed:** I moved the closing `-->` so that only the guidance text stays commented, removed the two leading spaces before each checkbox, and added a unit test that strips HTML comments and expects all ten checkbox lines to remain. I have not run the test or checked the GitHub preview, so the change is verified only by reading the template.  
**What I learned:** I learned that an HTML comment hides everything between its delimiters, including Markdown task list items, so the closing `-->` has to appear before the first checkbox. I also saw that the project's PR template relies on this distinction between guidance text and rendered checklists.

#### msoedov/agentic_security: Add --concurrency option
Merged Dec 30, 2026 · [PR #589](https://github.com/msoedov/agentic_security/pull/589) · fixes [#513](https://github.com/msoedov/agentic_security/issues/513)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Feature | Python | +306 / -43 lines, 6 files | 7 days |

**What was wrong:** The `scan` command sent prompts one at a time, so a scan's run time grew with the prompt count and no option existed to send requests in parallel (issue #513). Any parallel version had to keep per-prompt results, budget accounting, and output order intact.  
**What I changed:** I added `scan --concurrency N` (default 1). `scan_module` sends prompts in groups of N with `asyncio.gather` and yields results in prompt order, passed through `Scan`, `scan_router`, `toolkit.run_scan`, and the CLI, with `docs/cli.md` updated. The PR description reports a new test file and a passing `pytest` run, but my notes say no test was added and nothing was run, so the test results are unverified.  
**What I learned:** I learned that `ConcurrentExecutor` returns only aggregate counts and its circuit breaker can fail individual prompts, so reusing it would have changed per-prompt output. Calling `process_prompt` directly inside `asyncio.gather` kept each prompt's result separate.

#### IsmaelMartinez/teams-for-linux: Point Custom Background README link at example folder
Merged Dec 30, 2026 · [PR #3455](https://github.com/IsmaelMartinez/teams-for-linux/pull/3455) · fixes [#3453](https://github.com/IsmaelMartinez/teams-for-linux/issues/3453)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Code improvement | JavaScript | +38 / -1 lines, 2 files | 50 min |

**What was wrong:** The Custom Background row in docs-site/docs/development/module-index.md linked to app/customBackground/README.md, which does not exist, so GitHub returned a 404 (issue #3453). The only README for that module is in app/customBackground/example/.  
**What I changed:** I pointed the link at app/customBackground/example/README.md and added tests/unit/docsLinks.test.js, which checks that every blob/main/app link in the docs resolves to a real path. I verified the link target by reading the repository, but I did not run the test suite, so the new test is unverified.  
**What I learned:** I learned that the docs link to source files with GitHub blob/main URLs, which fail with a 404 rather than a build error when a path is wrong. A small test that resolves those paths against the working tree can catch this before merge.

#### chunkhound/chunkhound: Strengthen weak docstring indexing assertions
Merged Dec 30, 2026 · [PR #816](https://github.com/chunkhound/chunkhound/pull/816) · fixes [#815](https://github.com/chunkhound/chunkhound/issues/815)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Tests | Python | +34 / -0 lines, 1 file | 45.7 hours |

**What was wrong:** Six tests in tests/test_python_docstring_indexing.py only checked that the query returned a non-empty result (len(x) > 0). They would still pass if the returned chunk lacked the docstring marker, so they did not confirm the indexer returned the right content. Fixes #815.  
**What I changed:** I added assertions that each marker appears in the returned chunk's content, and for function and class docstrings, that the same chunk includes the def or class line (+34 lines in one file). I did not run the tests or the project's suite, so this is unverified. I left the six if-guarded tests (Bucket 2) unchanged for a follow-up.  
**What I learned:** I learned that a len(x) > 0 check passes for any non-empty result, so a test has to inspect the returned chunk's content to confirm the indexer returned the expected text. I have not yet confirmed that the docstring stays in the enclosing symbol's chunk, which the new def/class assertions assume.

#### chunkhound/chunkhound: Remove autodoc_cleanup LLM config
Merged Dec 30, 2026 · [PR #741](https://github.com/chunkhound/chunkhound/pull/741) · fixes [#692](https://github.com/chunkhound/chunkhound/issues/692)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Code improvement | Python | +25 / -222 lines, 8 files | 6 days |

**What was wrong:** The autodoc_cleanup LLM role was no longer used, but LLMConfig still defined its three fields, its role resolution and validation branches, the --llm-autodoc-cleanup-* CLI flags, and CHUNKHOUND_LLM_AUTODOC_CLEANUP_* env handling. The configuration template also still documented it (issue #692).  
**What I changed:** I removed all of those pieces from chunkhound/core/config/llm_config.py, dropped the role from the affected unit and integration tests, replaced the autodoc cleanup validation test with checks that the fields and role are gone, and removed it from configuration.template.md. I could not run the tests, mypy, or lint, so I verified only by grep that the removed field, flag, and env names no longer appear in the repository.  
**What I learned:** I learned that LLMConfig sets extra='ignore', so leftover autodoc_cleanup config keys and env vars are dropped without error, while removed argparse flags fail immediately. That means a removal like this breaks scripts that pass the flags and goes unnoticed for anyone who only sets the env vars, so it needs a breaking-change note.

#### open-flight/openflight: Estimate battery runtime for X1202/X1206 cells
Merged Dec 28, 2026 · [PR #467](https://github.com/open-flight/openflight/pull/467) · fixes [#334](https://github.com/open-flight/openflight/issues/334)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Documentation | Python | +40 / -0 lines, 1 file | 8 days |

**What was wrong:** The power guide explained which cells fit the X1202 and X1206 boards but gave no runtime estimate, which is the first thing a builder needs when choosing cells. Issue #334 asked for that estimate.  
**What I changed:** I added a "How long will it run?" section to docs/get-started/power.md, before Route 2b, with the runtime formula, load and efficiency assumptions, and a table for four pack sizes. I checked the table values against the formula; I have not rendered the Markdown or verified it by hand.  
**What I learned:** I learned that the MAX17040 fuel gauge reports a state-of-charge percentage that does not depend on pack size, so the percentage alone cannot be used to estimate runtime for a different pack. I also learned that unrealistically high mAh ratings on cells should be treated as unreliable when estimating runtime.

#### CrossGL/crosstl: Import SIMD shuffle calls as swizzles
Merged Dec 27, 2026 · [PR #5454](https://github.com/CrossGL/crosstl/pull/5454)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Feature | Python | +126 / -0 lines, 3 files | 5 days |

**What was wrong:** The Mojo importer refused `v.shuffle[3, 2, 1, 0]()` because it had no rule for SIMD shuffles, so the `swizzle` and `expression-swizzle` coverage probes could not be imported to CrossGL.  
**What I changed:** I added a `shuffle` rule to `mojo_simd_methods.py` beside `slice` and `join` that maps literal in-range lanes to the matching CrossGL swizzle (for example `v.wzyx`), and refuses two-vector shuffles, out-of-range or non-literal lanes, more than four lanes, and scalar receivers. The PR reports 20 new tests and passing pytest runs, but my notes say I could not run anything and added no test, so that verification is unconfirmed.  
**What I learned:** I learned that Mojo SIMD methods are handled as a rule table in `mojo_simd_methods.py`, so a new method like `shuffle` belongs next to `slice` and `join` rather than in the general expression visitor. I also could not confirm that the AST gives a MemberAccessNode callee inside an ArrayAccessNode for `v.shuffle[...]()`, which the rule depends on.

#### awslabs/cli-agent-orchestrator: Keep --input values as strings for string inputs
Merged Dec 27, 2026 · [PR #2062](https://github.com/awslabs/cli-agent-orchestrator/pull/2062) · fixes [#2060](https://github.com/awslabs/cli-agent-orchestrator/issues/2060)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Bug fix | Python | +102 / -40 lines, 9 files | 23.6 hours |

**What was wrong:** `cao workflow run --input` converted digit-only values to int and `true`/`false` to bool before the server saw them, without checking the declared input type. A `string` input such as `ticket=1234` was rejected, and `02139` lost its leading zero.  
**What I changed:** The CLI now sends raw strings, and `_validate_inputs` converts a value only when the input is declared `int` or `bool`. I added a test that runs `_parse_inputs` into `_validate_inputs` for string, int and bool inputs and updated the existing coercion tests. The project's workflow tests passed in a sandbox, but I have not tested the change by hand.  
**What I learned:** I learned that `--input` values pass through `_parse_inputs` before `_validate_inputs`, so any type coercion in the parsing step runs before the declared input type is known. Moving the conversion into the validation step, where the declared type is available, fixed the bug.

#### 0xfurai/peekaping: Explain how to reach the API from Docker SQLite setup
Merged Dec 25, 2026 · [PR #751](https://github.com/0xfurai/peekaping/pull/751) · fixes [#244](https://github.com/0xfurai/peekaping/issues/244)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Documentation | Go | +2 / -0 lines, 1 file | 21 days |

**What was wrong:** The Docker + SQLite single-mode guide publishes port 8383 but never says that the same port also serves the API. Readers had no way to find the API base URL or the API reference from the setup instructions.  
**What I changed:** I added a short paragraph after the first-run step that gives the API base URL (/api/v1/), the API reference page (/docs), and a pointer to the reverse proxy guide before exposing the service publicly. I checked the new links against the existing files in self-hosting/ and the Swagger redirect against apps/server/internal/apitest/http_compat_test.go. I did not run the docs build.  
**What I learned:** I learned that in single mode the image always listens on 8383, so the docs port has to match the container's listening port, not the port suggested in the issue. I also learned that the Swagger path redirects to the API reference page, which I confirmed in the HTTP compatibility test.

#### CrossGL/crosstl: Import spirv_std arch calls with const generics
Merged Dec 23, 2026 · [PR #5453](https://github.com/CrossGL/crosstl/pull/5453)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Bug fix | Python | +142 / -6 lines, 6 files | 10.4 hours |

**What was wrong:** The Rust importer kept the const generic arguments of spirv_std::arch calls, such as `control_barrier::<{ Scope::Workgroup as u32 }, ...>()`, in the CrossGL call name. The CrossGL parser then failed on the `as` inside them.  
**What I changed:** `map_function` now maps the supported arch atomics, barriers, and shader clock calls to CrossGL calls and drops the const arguments. It also swaps the last two arguments of `atomic_compare_exchange` and maps only the barrier scope and semantics combinations CrossGL supports. I added tests for `control_barrier` and the compare-exchange argument order, but I have not run them, and they have not been run since the latest changes.  
**What I learned:** I learned that spirv_std passes `atomic_compare_exchange` arguments as (ptr, value, comparator), while CrossGL expects the comparator first, so the importer has to reorder the last two arguments. I also learned that the parser fails on const generic arguments because it reads the call name as an expression.

#### catalyst-cooperative/pudl: Drop duplicate subcomponent in rus12 operations test
Merged Dec 22, 2026 · [PR #5868](https://github.com/catalyst-cooperative/pudl/pull/5868) · fixes [#5865](https://github.com/catalyst-cooperative/pudl/issues/5865)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Bug fix | Python | +4 / -6 lines, 3 files | 4 days |

**What was wrong:** The `subcomponents_sum_to_total` tests for `total_net_patronage_capital_or_margins` in `core_rus12__yearly_statement_of_operations` listed `operating_margins` twice, so its value was counted twice in the expected sum. This affected the report month, YTD, and YTD budget tests.  
**What I changed:** I removed the duplicate `operating_margins` entry from the three tests in both `schema.human.yml` and the generated `schema.yml`, and added a release note. I have not run `dbt_helper validate` or the project tests, so the fix is verified only by reading the diff.  
**What I learned:** In this repo the dbt test definitions live in two files, the hand-edited `schema.human.yml` and the generated `schema.yml`, and I had to make the same edit in both by hand. I also learned that the `error_if` thresholds on these tests may need retuning once the tests are actually run.

#### nextcloud/spreed: Show leave call button to guests in voice rooms
Merged Dec 22, 2026 · [PR #20556](https://github.com/nextcloud/spreed/pull/20556)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Bug fix | JavaScript | +231 / -7 lines, 8 files | 23 days |

**What was wrong:** Guests in voice rooms could not see the "Leave call" button (issue #18844). BottomBar.vue applied `v-show="!(isVoiceRoom && isGuestActor)"` to CallEndLeaveButton, which hid it for guests.  
**What I changed:** I removed that condition along with the computed values and imports that only supported it, and added a LeftCallView page with a Rejoin call button for users who have no dashboard to return to. I have not tested this on a live instance, and I did not check whether the hiding was intended for another flow.  
**What I learned:** I learned that CallEndLeaveButton already routes voice-room leaves to the root page, so the guard in BottomBar.vue was the only thing hiding the button from guests. Checking what a child component already handles before adding a condition in its parent would have shown that.

#### msoedov/agentic_security: Add SARIF 2.1.0 output with --sarif
Merged Dec 22, 2026 · [PR #552](https://github.com/msoedov/agentic_security/pull/552) · fixes [#546](https://github.com/msoedov/agentic_security/issues/546)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Feature | Python | +345 / -38 lines, 10 files | 13.9 hours |

**What was wrong:** `agesec report` had no machine-readable output, so scan results could not be uploaded to code scanning tools or CI systems. Issue #546 asked for SARIF output.  
**What I changed:** I added `agesec report RUN --sarif FILE` with an optional `--sarif_location` (default `target.http`), built in a new `agentic_security_harness/sarif.py`. Prompts are redacted, model replies are never written, and errored runs set `executionSuccessful: false`. I added `tests/test_sarif.py` and documented the flag and an upload step that is skipped on exit code 2. I have not run the test suite or validated the output against the SARIF 2.1.0 schema, so those checks are still outstanding.  
**What I learned:** I learned that the harness imports `redact` lazily from `agentic_security.logutils`, which may load the package `__init__` as a side effect. I did not verify that import chain, and I noted it as an open question in the PR.

#### msoedov/agentic_security: Add layered transform to stenography functions
Merged Dec 21, 2026 · [PR #556](https://github.com/msoedov/agentic_security/pull/556) · fixes [#545](https://github.com/msoedov/agentic_security/issues/545)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Feature | Python | +28 / -0 lines, 4 files | 3.1 hours |

**What was wrong:** The stenography functions had no way to chain transforms in one call, so applying several encodings in order, such as rot13 followed by base64, required separate manual steps. Issue #545 asked for a layered transform.  
**What I changed:** I added `layer(text, transforms)` to `stenography_fn.py`, which applies the transforms left to right with rot13 then base64 as the default. I registered it as `layering` in `StenographyTransformer.TRANSFORMATIONS`, added `TestLayer` for ordering, the default, and an empty list, and added a row to `docs/stenography.md`. I did not run the tests, and the change has not been tested by hand.  
**What I learned:** I learned that transforms are looked up by name through `StenographyTransformer.TRANSFORMATIONS`, so a new function is only reachable from the transformer once it has an entry there. I also saw that the docs table is kept in step with that registry, so a new transform needs both.

#### msoedov/agentic_security: Add arabic_presentation_forms transform
Merged Dec 21, 2026 · [PR #558](https://github.com/msoedov/agentic_security/pull/558) · fixes [#544](https://github.com/msoedov/agentic_security/issues/544)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Feature | Python | +48 / -0 lines, 4 files | 20 min |

**What was wrong:** The scanner's stenography transforms had no way to rewrite Arabic text into isolated presentation forms (U+FB50 to U+FDFF and U+FE70 to U+FEFF), so that encoding variant could not be tested. The issue asked for it, and the existing transforms did not cover it.  
**What I changed:** I added an `arabic_presentation_forms` transform in `stenography_fn.py`, built from `unicodedata` decompositions, and registered it in `StenographyTransformer.TRANSFORMATIONS`. I also added tests for the issue example, the NFKC round trip, unchanged non-Arabic text, and registration, plus a row in `docs/stenography.md`. I did not run the tests by hand; the project's test suite ran in a sandbox, and its only failures also occur on the unchanged code.  
**What I learned:** I learned that ligature-only presentation forms, such as lam-alef, have no single-letter mapping, so I skip them and leave those letters as base characters. I also saw that NFKC normalization can restore the original text only if the mapping is taken directly from the Unicode decomposition data.

#### radius-project/radius: Add --context flag to kubernetes install commands
Merged Dec 17, 2026 · [PR #14245](https://github.com/radius-project/radius/pull/14245) · fixes [#14061](https://github.com/radius-project/radius/issues/14061)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Feature | Go | +8 / -5 lines, 5 files | 3 days |

**What was wrong:** The same setting had two flag names across `rad install`, `uninstall`, `upgrade`, and `rollback kubernetes`: `--kubecontext` there, while `kubectl` and `rad workspace create kubernetes` use `--context`. Install and uninstall examples and the retry command also used `--kubecontext`.  
**What I changed:** Added `--context` with shorthand `-c` through the shared flag helper in `commonflags/flags.go`, and kept `--kubecontext` as a deprecated alias bound to the same variable. Updated the install and uninstall examples and the generated retry command, then ran the Go tests for the install, uninstall, upgrade, and rollback packages, which passed in a sandbox. I did not run the CLI by hand, and the error hints in `pkg/cli/helm` and `kubeconfig.go` and the docs are still unchanged.  
**What I learned:** I learned that these four commands take their kubernetes context flag from one shared helper in `commonflags/flags.go`, so a change there applies to all of them at once. I also learned that Cobra can bind two flag names to the same variable and mark the old name deprecated so it prints a notice.

#### catalyst-cooperative/pudl: Add Sierra Club citation to PUDL citations
Merged Dec 17, 2026 · [PR #5847](https://github.com/catalyst-cooperative/pudl/pull/5847) · fixes [#5846](https://github.com/catalyst-cooperative/pudl/issues/5846)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Code improvement | Python | +11 / -0 lines, 1 file | 7 days |

**What was wrong:** The Citations & Media page did not list the Sierra Club article "Artificial Intelligence, Real Pollution", which issue #5846 asked us to add. The page is generated from docs/pudl_citations.bib, so the article had no entry there.  
**What I changed:** I added an 11-line @misc entry for the article to docs/pudl_citations.bib, using the key sierra_club_artificial_nodate because no publication date was available. I did not run the test suite or build the docs, so the entry has not been checked on the rendered page. The title and publisher were taken from the issue URL without opening the article, and the reviewer should confirm them.  
**What I learned:** I learned that PUDL's Citations & Media page is generated from docs/pudl_citations.bib, so a citation is added by editing the BibTeX file and rebuilding the docs rather than by editing the page itself. I also learned that the project uses BibTeX citation keys that encode the source and year, with "nodate" as the placeholder when no date is known.

#### microsoft/PyRIT: Add AutoDAN genetic template search
Merged Dec 17, 2026 · [PR #5110](https://github.com/microsoft/PyRIT/pull/5110) · fixes [#5107](https://github.com/microsoft/PyRIT/issues/5107)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Feature | Python | +990 / -1 lines, 7 files | 7 days |

**What was wrong:** PyRIT did not include a genetic search for jailbreak templates, which issue #5107 requested, modeled on AutoDAN-GA and garak's AutoDAN probe. Users had no built-in way to evolve candidate templates against a black-box target.  
**What I changed:** I added an experimental AutoDANGenerator in pyrit/executor/promptgen/autodan.py with elite retention, roulette selection, sentence crossover, an optional mutation converter, and a search scorer. I also added unit tests, a runnable example in the prompt-generator guide, and the AutoDAN citation. I could not run the tests or the example, so this work is unverified.  
**What I learned:** I learned that PyRIT's templates use native {{ prompt }} placeholders, while the AutoDAN paper uses [REPLACE] markers, so the generator has to map between the two formats. Working out that mapping showed me how PyRIT's prompt templating fits into its executor modules.

#### beetbox/beets: Describe scope and failure behaviour
Merged Dec 16, 2026 · [PR #7260](https://github.com/beetbox/beets/pull/7260) · fixes [#6477](https://github.com/beetbox/beets/issues/6477)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Documentation | Python | +13 / -0 lines, 2 files | 5 days |

**What was wrong:** The permissions plugin documentation did not say that a failed permission change only logs a warning and that the import continues, or which paths the plugin changes. Users who saw a `could not set permissions` warning on network shares, as in issue #6477, had no reference for whether it mattered.  
**What I changed:** I added a short section to docs/plugins/permissions.rst covering the failure behaviour and the paths affected, plus an entry in docs/changelog.rst. No code changed, and no tests were run because this is a docs-only change; I checked the diff by reading it before opening the pull request.  
**What I learned:** I learned that the permissions plugin treats a rejected chmod-style change as a logged warning rather than an error, so the import keeps running. That makes the warning informational, not a sign that the import failed.

#### UKGovernmentBEIS/inspect_ai: Keep csv_dataset name instead of last column
Merged Dec 14, 2026 · [PR #7233](https://github.com/UKGovernmentBEIS/inspect_ai/pull/7233) · fixes [#6432](https://github.com/UKGovernmentBEIS/inspect_ai/issues/6432)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Bug fix | Python | +13 / -6 lines, 2 files | 6 days |

**What was wrong:** csv_dataset() and file_dataset() on .csv files ignored an explicit name= and the default file stem, and named the dataset after the last CSV column header. A duplicate-column check reused the parameter name `name` as its loop variable, which overwrote the parameter before the later fallback read it.  
**What I changed:** I renamed the loop variable to `column` in src/inspect_ai/dataset/_sources/csv.py so the `name` parameter keeps its value, and I added a regression test in tests/dataset/test_dataset.py covering an explicit name and the default file stem.  
**What I learned:** I learned that a Python loop variable lives in the enclosing function's scope, so reusing a parameter name in a loop silently overwrites that parameter. I now check for shadowed names when a value changes unexpectedly before a later fallback.

#### generative-computing/mellea: Add instruction to aLora stembolts io.yaml
Merged Dec 14, 2026 · [PR #1889](https://github.com/generative-computing/mellea/pull/1889)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Code improvement | Python | +4 / -0 lines, 1 file | 13 days |

**What was wrong:** The `stembolts` aLoRA example failed with `AloraActivationError` because `docs/examples/aLora/io.yaml` had no `instruction:` field. The invocation sequence `<|start_of_role|>check_requirement<|end_of_role|>` therefore never reached the prompt, and the activation guard refused the call.  
**What I changed:** I added an `instruction:` field containing that invocation sequence to `docs/examples/aLora/io.yaml` (+4 lines), matching the default `invocation_prompt` in `cli/alora/train.py`. I checked the diff by reading it against `train.py`. I did not run the example or the test suite.  
**What I learned:** I learned that the aLoRA activation guard checks the prompt for the invocation sequence taken from the adapter's `io.yaml` `instruction:` field. A missing field causes the call to fail with `AloraActivationError`.

#### statsmodels/statsmodels: Fix inline literal markup in upcoming_changes README
Merged Dec 13, 2026 · [PR #11936](https://github.com/statsmodels/statsmodels/pull/11936) · fixes [#11918](https://github.com/statsmodels/statsmodels/issues/11918)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Code improvement | Python | +0 / -0 lines, 0 files | 8.1 hours |

**What was wrong:** The Content section of `docs/upcoming_changes/README.rst` rendered part of its sentence as inline code. The inline literal ended with three backticks, which reStructuredText does not accept as an end-string, so the literal ran into the text that followed.  
**What I changed:** I separated the closing delimiter with a space so the literal reads ``:pr:`<pr number>` ``, keeping the same literal text while ending it correctly. I checked the rendering by reading the RST markup only, because the docs were not built in this environment.  
**What I learned:** I learned that an RST inline literal closes only on a double backtick, and a run of three backticks does not end it, so the literal carries on into the surrounding prose. I also learned that a docs-only fix like this can be verified by reading the markup when a local build is not available.

#### scipy/scipy: Remove array_like from factorialk order parameter
Merged Dec 13, 2026 · [PR #27155](https://github.com/scipy/scipy/pull/27155) · fixes [#27142](https://github.com/scipy/scipy/issues/27142)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Code improvement | Python | +3 / -2 lines, 1 file | 8.3 hours |

**What was wrong:** The docstring for `scipy.special.factorialk` said the `k` parameter accepted an array-like of orders, but the implementation only accepts a scalar, so passing a list raised `ValueError`.  
**What I changed:** I removed "or array_like thereof" from the `k` description in `scipy/special/_basic.py`, changed the type to int or float or complex, and stated that the order must be a scalar, keeping the existing `extend='complex'` note. This is a docs-only change, and I did not run the test suite on it.  
**What I learned:** I learned that a SciPy docstring's parameter type is the public contract, so it has to match what the function actually accepts. I checked the implementation before deciding which side of this mismatch to correct.

#### lfnovo/open-notebook: Stop retrying when provider quota is exhausted
Merged Dec 12, 2026 · [PR #1662](https://github.com/lfnovo/open-notebook/pull/1662) · fixes [#1660](https://github.com/lfnovo/open-notebook/issues/1660)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Bug fix | TypeScript | +294 / -0 lines, 7 files | 13 days |

**What was wrong:** When an OpenAI account had no credit, the API returned a 429 with `insufficient_quota`, and the error classifier treated it as a `RateLimitError`. Background commands retried `process_source` up to 15 times, which blocked the queue.  
**What I changed:** I added `QuotaExceededError` and a classifier rule, placed before the rate-limit rule, for `insufficient_quota`, no-credit messages, and explicit exhaustion codes. I added the error to `stop_on` for `process_source`, `run_transformation`, and the embedding retry config, and `generate_embeddings` now raises it unwrapped. `tests/test_quota_no_retry.py` checks that quota errors are attempted once, that plain 429s are still retried, and that Gemini's per-minute 429 stays retryable.  
**What I learned:** I learned that Gemini's per-minute 429 uses the same "exceeded your current quota" sentence as a real billing exhaustion, so matching that phrase would stop retries that should continue. I matched on provider error codes and explicit exhaustion phrases instead.

#### elmohq/elmo: Stop exporting file-local helpers and drop unused schema
Merged Dec 11, 2026 · [PR #1362](https://github.com/elmohq/elmo/pull/1362) · fixes [#1361](https://github.com/elmohq/elmo/issues/1361)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Code improvement | TypeScript | +5 / -7 lines, 6 files | 7.5 hours |

**What was wrong:** Five helpers in the web and worker apps were marked `export` even though no file outside their own module imported them, and `calendarDateSchema` in `lookback.ts` had no callers. The extra exports made these look like shared API and showed up as unused exports in `pnpm knip`.  
**What I changed:** I removed the `export` keyword from the five helpers and deleted `calendarDateSchema` from `lookback.ts`, keeping `isCalendarDate` because it is still used in that file. I checked by reading the code that `z` and `isCalendarDate` remain referenced in `lookback.ts`. I did not run lint, knip, typecheck, or the test suite, so formatting and build status are unverified.  
**What I learned:** I learned that in this repo, an `export` on a helper with no importers outside its file is what `pnpm knip` reports as an unused export, so removing the keyword clears the finding without changing runtime behaviour. I also learned to check for remaining references in the same file before deleting a schema, since `z` is still needed there after the removal.

#### super-productivity/super-productivity: Map issue description to task notes
Merged Dec 11, 2026 · [PR #12397](https://github.com/super-productivity/super-productivity/pull/12397)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Bug fix | TypeScript | +3 / -0 lines, 1 file | 3 days |

**What was wrong:** GitLab issue descriptions were never shown in tasks. The plugin returned the description as `body` but declared no field mapping, so the host never copied it into the task notes.  
**What I changed:** I added `fieldMappings: [textMapping('notes', 'body', 'off')]` to the GitLab issue provider in `plugin.ts` (+3 lines), matching the GitHub provider. I did not run the test suite or add a test, so the change has not been verified by running it.  
**What I learned:** I learned that the host only copies a provider's returned fields into task properties when a field mapping declares them, so returning a value from the plugin is not enough on its own.

#### apache/camel-k: Document cert-manager configuration
Merged Dec 11, 2026 · [PR #7026](https://github.com/apache/camel-k/pull/7026) · fixes [#7023](https://github.com/apache/camel-k/issues/7023)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Documentation | Go | +29 / -0 lines, 1 file | 23.1 hours |

**What was wrong:** The Ingress trait reference lists the cert-manager options but gives no example of how to use them. A user has to work out from the option names alone how to enable automatic ClusterIssuer discovery or select a named issuer.  
**What I changed:** I added a 29-line "Cert-manager example" section to docs/modules/traits/pages/ingress.adoc, below the autogenerated configuration block. It shows tls-cert-manager-auto and tls-issuer-name/tls-issuer-kind, based on the e2e test in e2e/cert-manager. I did not build the documentation site or run the test suite, and I did not check the derived TLS secret name against the trait code.  
**What I learned:** I learned that the trait reference pages keep generated content between DO NOT EDIT markers, so hand-written guidance has to go outside those markers or the docs generator will overwrite it. I also learned that the e2e tests under e2e/cert-manager are a practical source for usage examples when the reference docs are sparse.

#### apache/camel-k: Sort automatically discovered scalers alphabetically
Merged Dec 10, 2026 · [PR #7025](https://github.com/apache/camel-k/pull/7025) · fixes [#7024](https://github.com/apache/camel-k/issues/7024)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Documentation | Go | +4 / -4 lines, 1 file | 8.3 hours |

**What was wrong:** The list of Camel components that support automatic KEDA scaler discovery on the KEDA trait page in docs/modules/traits/pages/keda.adoc had no defined order, which made it harder to scan. The bullets were not sorted by component name.  
**What I changed:** I reordered the eight bullets alphabetically by component name (activemq, aws2-sqs, azure-servicebus, jms, kafka, nats, pulsar, spring-rabbitmq) without editing their text, a +4/-4 docs-only diff. I did not build the docs or run tests, so the change is verified only by reading the diff.  
**What I learned:** I learned that the KEDA trait page lists discovery support by Camel component name, so the IBM MQ entry sorts under jms rather than ibmmq. I took that from how the list is written, not from the code that performs the discovery.

#### elmohq/elmo: Use Response.json for marketing site JSON routes
Merged Dec 8, 2026 · [PR #1328](https://github.com/elmohq/elmo/pull/1328) · fixes [#1327](https://github.com/elmohq/elmo/issues/1327)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Code improvement | TypeScript | +6 / -13 lines, 6 files | 32.1 hours |

**What was wrong:** Five marketing-site routes under apps/www built JSON responses by hand with `new Response(JSON.stringify(...))` and set `Content-Type` manually. This was more verbose and easier to get wrong than necessary.  
**What I changed:** I switched those five routes to `Response.json(...)`, keeping existing headers and the plain-text branch of refresh.ts unchanged. The project's tests passed in a sandbox, but I did not run the routes or compare live responses by hand, and I did not run lint.  
**What I learned:** I learned that `Response.json()` keeps a `Content-Type` already supplied in its headers, so passing `aiCatalogHeaders` does not overwrite the CORS header or the JSON type. I also learned that this project's route handlers use tab indentation, which I had to preserve when rewriting refresh.ts.

#### iTwin/itwinjs-core: Explain schema/class separator preferences
Merged Dec 7, 2026 · [PR #10047](https://github.com/iTwin/itwinjs-core/pull/10047) · fixes [#7631](https://github.com/iTwin/itwinjs-core/issues/7631)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Documentation | TypeScript | +7 / -2 lines, 1 file | 6 days |

**What was wrong:** The ECName page still referred to WSG and did not explain that `.` is preferred over `:` as the schema/class separator in TypeScript. Readers had no guidance on which separator to use in each context.  
**What I changed:** I removed the WSG reference and rewrote the Full Name paragraph to state which separator applies to each API and format, including that ECSchemaXML uses `:` for item references and that schema full names require `:`. I checked the TypeScript parsing by reading `SchemaView.ts`, but I did not run tests because this is a docs-only change.  
**What I learned:** I learned that the TypeScript parser in `SchemaView.ts` accepts both `.` and `:` as separators and gives `:` precedence when both appear, which differs from the `.` preference the docs describe for TypeScript and ECSchemaJSON. That gap is why I kept the wording general.

#### pandas-dev/pandas: Fix replace Raises section and Index.replace value types
Merged Dec 4, 2026 · [PR #72583](https://github.com/pandas-dev/pandas/pull/72583) · fixes [#72579](https://github.com/pandas-dev/pandas/issues/72579)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Code improvement | Python | +3 / -5 lines, 2 files | 18.6 hours |

**What was wrong:** The Raises section of `DataFrame.replace` and `Series.replace` listed `AssertionError` for the case where `regex` is not a bool and `to_replace` is not None, but that path raises `ValueError`. The `Index.replace` docstring also listed `dict` as an accepted `value` type, although a dict value always raises for an Index.  
**What I changed:** I changed the Raises entry from `AssertionError` to `ValueError` in `pandas/core/generic.py` and removed `dict` from the accepted `value` types in `pandas/core/indexes/base.py` (+3 / -5, docstring only). I did not build, run the test suite, or test by hand, so the change is verified only by reading the code.  
**What I learned:** I learned that the `replace` docstrings in `NDFrame` are shared by `DataFrame` and `Series`, so one Raises entry in `generic.py` covers both. I also learned that `Index.replace` rejects dict values, which is why its docstring should not list `dict` as an accepted type.

#### ShisatoYano/AutonomousVehicleControlBeginnersGuide: 👷 Make PR_Evidence and /claim judge the current state and explain refusals
Merged Dec 4, 2026 · [PR #367](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide/pull/367) · fixes [#344](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide/issues/344)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Code improvement | Python | +57 / -11 lines, 3 files | 3 days |

**What was wrong:** PR_Evidence read the PR description and labels from the event payload, which is a snapshot taken when the event fired. Reruns therefore saw stale data, and a PR opened with a label such as "no images needed" failed its first run. When /claim could not assign an account, it gave a generic error reply even when the cause was a deleted /claim comment or an account GitHub would not assign.  
**What I changed:** PR_Evidence now fetches the current description and labels through the API when the job runs, and it has per-PR concurrency with cancel-in-progress so that only the newest run finishes and posts its comment. /claim now checks whether the account can be assigned and whether the /claim comment still exists, and replies with a specific message for each case. I ran the run: scripts of both workflows locally against a stub gh that returned fixed API responses, and checked the exit code and posted comment in 18 cases.  
**What I learned:** I learned that a GitHub Actions event payload is fixed when the event fires, so a workflow that needs the current PR description or labels has to query the API at run time. I also learned that a rerun reuses the original payload, which is why an edit to the description did not change the result until the check was run against the live API.

#### generative-computing/mellea: Add adapter comparison table and pipeline example
Merged Dec 3, 2026 · [PR #1888](https://github.com/generative-computing/mellea/pull/1888) · fixes [#1474](https://github.com/generative-computing/mellea/issues/1474)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Code improvement | Python | +128 / -30 lines, 3 files | 39.5 hours |

**What was wrong:** The intrinsics guide had no side-by-side view of the adapters, so readers had to open each adapter page to choose one. It also had no example showing how several adapters work together, and the overlapping pairs (factuality-detection and hallucination_detection, requirement-check and policy-guardrails, context-attribution and citations) were not explained.  
**What I changed:** I added a "Choosing an adapter" table and short notes on the overlapping pairs to docs/docs/advanced/intrinsics.md, plus a "Combining adapters in a pipeline" section with a runnable example in docs/examples/intrinsics/rag_pipeline.py that is listed in the examples README. This was a docs-only change, so no tests were run and the example was not executed.  
**What I learned:** I learned that some adapters' output contracts were not clear enough to document in a table, so I kept those output columns adapter-specific rather than guessing. I now check an adapter's input and output contract before writing it into shared documentation.

#### camunda/camunda-modeler: Do not group Camunda 7 tabs into projects
Merged Dec 3, 2026 · [PR #6360](https://github.com/camunda/camunda-modeler/pull/6360) · fixes [#5559](https://github.com/camunda/camunda-modeler/issues/5559)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Bug fix | JavaScript | +212 / -17 lines, 7 files | 5 days |

**What was wrong:** Camunda 7 tabs opened from a folder containing a process application were colored like project tabs, even though they show no project footer. Tab grouping was based on project folder membership, not on the tab's type.  
**What I changed:** I changed the tab group computation in CamundaProjectsPlugin so that a tab gets no group unless its type is in CAMUNDA_PROJECT_TAB_TYPES, which limits coloring to Camunda 8 (cloud-*) tabs. The PR also touches the deployment, start-instance, and status bar plugins and the CHANGELOG. My verification is inconsistent: the PR description says spec cases were added and the mocha command passed in a sandbox, but my notes say no test was added and the command was a guess, so this needs to be checked before the entry is published.  
**What I learned:** I learned that the camunda-projects plugin decides tab coloring from each tab's type, so the explicit allowlist in constants.js is the place to control which tabs get grouped. Folder membership alone does not determine it.

#### doobidoo/mcp-memory-service: Use the Type field of the add/edit memory modal
Merged Dec 2, 2026 · [PR #2172](https://github.com/doobidoo/mcp-memory-service/pull/2172) · fixes [#2165](https://github.com/doobidoo/mcp-memory-service/issues/2165)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Bug fix | Python | +193 / -4 lines, 6 files | 26.2 hours |

**What was wrong:** The document upload form and the add/edit memory modal both used `id="memoryType"`. `getElementById` returned the upload select, so saving a memory read the wrong field and wrote the stored type into the upload form's select.  
**What I changed:** I renamed the upload form's type select to `uploadMemoryType` in `index.html`, including its label, updated the upload code in `app.js` and the option population selector to match, and left the modal's `memoryType` unchanged. I did not run the change in a browser and did not add or run tests for it, so I checked it by reading the diff.  
**What I learned:** I learned that duplicate element ids in one HTML document are not reported as errors, and `getElementById` silently returns the first match, so a handler can read or write the wrong control without any visible failure.

#### envoyproxy/gateway: Add API reference link to response override task
Merged Dec 2, 2026 · [PR #10746](https://github.com/envoyproxy/gateway/pull/10746) · fixes [#5943](https://github.com/envoyproxy/gateway/issues/5943)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Documentation | Go | +6 / -0 lines, 1 file | 19.2 hours |

**What was wrong:** The response override task page describes the `responseOverride` options but gives readers no link to the API reference that documents those fields. A reader who wants the full field list has no direct path from the task page to it.  
**What I changed:** I added a "Next Steps" section (6 lines) to the end of the latest response override task page, linking to the BackendTrafficPolicy API reference where `responseOverride` is documented. I confirmed that the anchor exists on the latest API reference page, and the change is docs-only with no tests needed.  
**What I learned:** I learned that the Envoy Gateway site keeps versioned documentation, and that files under `site/content/en/latest` change only the latest docs. I also learned to check that an anchor such as `api/extension_types#backendtrafficpolicy` exists on the target page before linking to it.

#### Jeffallan/claude-skills: Game-developer define SerializeFullState for DeltaCompressor
Merged Nov 30, 2026 · [PR #394](https://github.com/Jeffallan/claude-skills/pull/394) · fixes [#386](https://github.com/Jeffallan/claude-skills/issues/386)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Documentation | Python | +16 / -0 lines, 1 file | 17.7 hours |

**What was wrong:** DeltaCompressor.CompressState called SerializeFullState for a player's first state, but the method was never defined in multiplayer-networking.md, so the C# example could not compile. Without a flags byte on full states, a receiver also could not tell a full state from a delta.  
**What I changed:** Added a private SerializeFullState(NetworkPlayer) that writes position, rotation, and health in the same order as a delta, with a 0x07 flags byte prefix. I checked it by reading it against CompressState for field order, flag bit positions, and the prefix. I did not compile the snippet or run make validate.  
**What I learned:** I learned that in this reference, full states and deltas share one flags-prefixed format, so a receiver can use a single read path for both. I also learned that the example's calls must match the flag bit positions that CompressState writes, or the receiver will misread the data.

#### ShisatoYano/AutonomousVehicleControlBeginnersGuide: Explain motion model equations and discretization in State (#99)
Merged Nov 29, 2026 · [PR #333](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide/pull/333) · fixes [#99](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide/issues/99)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Code improvement | Python | +44 / -5 lines, 1 file | 45.2 hours |

**What was wrong:** The `State.motion_model` method in `src/components/state/state.py` had no explanation of the kinematic bicycle model, its discretization, or what the A and B matrix entries mean, so readers could not check the update equations against the code.  
**What I changed:** I added docstring and comment text to `State.motion_model` covering the x, y, yaw, and v updates, the form x_{t+1} = A x_t + B u_t, the forward Euler step with `time_s`, and a reference to Rajamani's Vehicle Dynamics and Control (2012). I compared each A and B entry against the written equations; I did not run the test suite, and the chapter number I cited still needs checking against the book.  
**What I learned:** I learned that `State.motion_model` advances the state with a forward Euler step of length `time_s`, holding heading and acceleration constant over each step, so the A and B matrices encode that simple update. Documenting it showed me how the matrices map to the bicycle model equations.

#### neomjs/neo: Fix invalid Human snippet in Overrides guide (#22321)
Merged Nov 27, 2026 · [PR #22336](https://github.com/neomjs/neo/pull/22336) · fixes [#22321](https://github.com/neomjs/neo/issues/22321)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Documentation | JavaScript | +5 / -4 lines, 1 file | 2.6 hours |

**What was wrong:** The Human example in learn/javascript/Overrides.md had a stray comma after `speak()` and the class's closing brace was not on its own line, so the snippet was not valid as an ES module. Also, `Neo.create(Human, ...)` came before `Neo.setupClass(Human)`, so the class was not set up before it was used.  
**What I changed:** I removed the stray comma, put the class's closing brace on its own line, and moved `export default Neo.setupClass(Human);` directly under the class so it runs before `Neo.create`. The change is limited to that one fence (+5 / -4). I checked it by manual review and did not run `node --check` myself. A maintainer reported that the original fence fails `node --check` as an ES module and the edited fence passes, on commit 614078a2eb.  
**What I learned:** I learned that code fences in this project's docs are checked with `node --check` as ES modules, so a single stray comma after a class method is enough to make an example invalid. I also learned that `Neo.setupClass` has to run before `Neo.create` for the example to make sense.

#### thesysdev/openui: Add Commonly to ADOPTERS.md (#1732)
Merged Nov 27, 2026 · [PR #1744](https://github.com/thesysdev/openui/pull/1744) · fixes [#1732](https://github.com/thesysdev/openui/issues/1732)

| Type | Language | Size | Time to merge |
|---|---|---|---|
| Project metadata | TypeScript | +1 / -0 lines, 1 file | 58 min |

**What was wrong:** ADOPTERS.md had no entry for Commonly, an Apache-2.0 workspace that uses @openuidev/react-lang to render agent cards, so the project's adopter list did not reflect the tool's use of OpenUI. Issue #1732 asked for it to be added to the Companies and teams table.  
**What I changed:** I added one row for Commonly to the Companies and teams table in ADOPTERS.md, with the contact column linking to the Team-Commonly GitHub organization. The diff is +1/-0. The change is docs-only, so no tests applied, and I did not re-align the table padding.  
**What I learned:** I learned that ADOPTERS.md is a plain Markdown table, so a new adopter is a single row and the table renders without matching column padding. I also noted that the project's formatter may rewrite that padding, so a row can be valid and still show up as a formatting change.

### In progress

| Project | Pull request | Opened |
|---|---|---|
| libredb/libredb-studio | [fix(docs): note truncation when AI Describe drops tables](https://github.com/libredb/libredb-studio/pull/4216) | Jan 2 |
| libredb/libredb-studio | [docs(embedding): name every browser key cleared at sign-out](https://github.com/libredb/libredb-studio/pull/4214) | Jan 2 |
| jupyterlite/jupyterlite | [docs: explain how packages are resolved with micropip and %pip](https://github.com/jupyterlite/jupyterlite/pull/2193) | Jan 2 |
| catalyst-cooperative/pudl | [fix(eia176): clean units of natural gas pump price](https://github.com/catalyst-cooperative/pudl/pull/5979) | Jan 2 |
| catalyst-cooperative/pudl | [fix(rus12): convert renewable plant capacity_factor to a fraction](https://github.com/catalyst-cooperative/pudl/pull/5978) | Jan 2 |
| graphistry/pygraphistry | [docs(lean): prove semijoin before endpoint join is redundant](https://github.com/graphistry/pygraphistry/pull/3465) | Jan 1 |
| silexlabs/Silex | [fix(cms): publish fixed numbers unquoted in liquid conditions](https://github.com/silexlabs/Silex/pull/1995) | Jan 1 |
| silexlabs/Silex | [fix(settings): add hr to the tag name options](https://github.com/silexlabs/Silex/pull/1994) | Jan 1 |
| msoedov/agentic_security | [feat(poisoned_resource): add invite.ics calendar resource](https://github.com/msoedov/agentic_security/pull/872) | Jan 1 |
| syself/cluster-api-provider-hetzner | [test: remove osClientAfterCloudInit from SSH test factory](https://github.com/syself/cluster-api-provider-hetzner/pull/2417) | Jan 1 |
| pyscf/pyscf | [fix(pyproject): add uv git sources for unpublished extras](https://github.com/pyscf/pyscf/pull/3788) | Jan 1 |
| yonahd/kor | [feat(runtimeclass): detect unused RuntimeClasses](https://github.com/yonahd/kor/pull/750) | Jan 1 |
| dbt-labs/dbt-mcp | [feat(tools): rename fusion tools to v2](https://github.com/dbt-labs/dbt-mcp/pull/990) | Jan 1 |
| catalyst-cooperative/pudl | [fix(helpers): null capacity factor when capacity is zero](https://github.com/catalyst-cooperative/pudl/pull/5976) | Jan 1 |
| catalyst-cooperative/pudl | [fix(eia923): null impossible fuel heat and mercury content](https://github.com/catalyst-cooperative/pudl/pull/5975) | Jan 1 |
| sqlfluff/sqlfluff | [docs: add contributor guides landing page](https://github.com/sqlfluff/sqlfluff/pull/9787) | Dec 28 |
| spring1843/go-dsa | [docs(linkedlist): correct back insertion complexity and deletion notes](https://github.com/spring1843/go-dsa/pull/387) | Dec 28 |
| llm-d/llm-d-router | [fix(sidecar): match vLLM stream shape in chunked decode](https://github.com/llm-d/llm-d-router/pull/6272) | Dec 28 |
| graphistry/pygraphistry | [fix(igraph): collect Polars LazyFrames before from_igraph merges](https://github.com/graphistry/pygraphistry/pull/3026) | Dec 25 |
| spring1843/go-dsa | [docs(complexity): name the input sizes in four doc comments](https://github.com/spring1843/go-dsa/pull/358) | Dec 24 |
| kubevela/kubevela | [Fix(defkit): only definition files in workflowsteps/ supersede workflo](https://github.com/kubevela/kubevela/pull/8136) | Dec 24 |
| chunkhound/chunkhound | [refactor(db): remove scope stats helpers from providers](https://github.com/chunkhound/chunkhound/pull/742) | Dec 24 |
| go-gremlins/gremlins | [feat(mutator): add FLIP_BOOLEANS mutator for true and false literals](https://github.com/go-gremlins/gremlins/pull/605) | Dec 20 |
| grafana/alloy | [docs: rename misleading "Logs over TCP" scenario to HTTP](https://github.com/grafana/alloy/pull/8012) | Dec 16 |
| grafana/alloy | [docs: clarify required volume mounts for cadvisor exporter](https://github.com/grafana/alloy/pull/8011) | Dec 16 |
| pandas-dev/pandas | [DOC: document Window.aggregate callable input for win_type](https://github.com/pandas-dev/pandas/pull/72913) | Dec 9 |
| envoyproxy/gateway | [fix(xds): enable Maglev locality weighting for PreferLocal](https://github.com/envoyproxy/gateway/pull/10829) | Dec 7 |
| vllm-project/vllm-omni | [docs(bench): add vllm bench serve example for video generation](https://github.com/vllm-project/vllm-omni/pull/11735) | Dec 6 |
| processing/p5.js-web-editor | [fix(upload): only show size limit error for limit 403s](https://github.com/processing/p5.js-web-editor/pull/4476) | Dec 6 |
| hashicorp/terraform-provider-aws | [docs(s3): remove object-only canned ACLs from bucket ACL](https://github.com/hashicorp/terraform-provider-aws/pull/51574) | Dec 4 |
| Syknapse/Contribute-To-This-Project | [fix(css): improve mobile responsiveness](https://github.com/Syknapse/Contribute-To-This-Project/pull/4864) | Dec 1 |
| dlt-hub/dlt | [docs: add pipeline component overview diagram](https://github.com/dlt-hub/dlt/pull/4715) | Nov 30 |
| scipy/scipy | [DOC: clarify eigsh tol behaviour on tight eigenvalue clusters](https://github.com/scipy/scipy/pull/26879) | Nov 29 |
| jupyter-book/mystmd | [docs: remove documentation for deprecated multi-project config](https://github.com/jupyter-book/mystmd/pull/3162) | Nov 29 |
| vllm-project/vllm-omni | [[Doc] docs(contributing): add worked boundary-change PR handoff exampl](https://github.com/vllm-project/vllm-omni/pull/11337) | Nov 28 |
| topoteretes/cognee | [docs: Add cognify and search lifecycle diagram (Fixes #6242)](https://github.com/topoteretes/cognee/pull/6886) | Nov 27 |

<!-- prpipe:portfolio:end -->
