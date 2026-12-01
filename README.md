<!-- prpipe:portfolio:start -->

## Open-Source Contributions

I contribute fixes and documentation improvements to open-source projects. Each entry links to the merged pull request and its review. Changes are drafted with AI assistance (Claude Code), then reviewed, tested and submitted by me.

*Updated December 1, 2026*

| Merged PRs | Projects | Languages | Median time to merge | Combined stars of projects |
|:---:|:---:|:---:|:---:|:---:|
| **4** | **4** | Python, JavaScript, TypeScript | **10.1 hours** | **33.6k** |

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#4C9AFF', 'pie2': '#F5A623', 'pie3': '#2ECC71', 'pie4': '#E056FD', 'pie5': '#FF6B6B', 'pie6': '#00CEC9', 'pie7': '#FDCB6E', 'pie8': '#A29BFE', 'pieTitleTextColor': '#8B949E', 'pieLegendTextColor': '#8B949E', 'pieSectionTextColor': '#FFFFFF', 'pieStrokeColor': '#FFFFFF'}}}%%
pie title Merged contributions by type
    "Documentation" : 2
    "Code improvement" : 1
    "Project metadata" : 1
```

```mermaid
xychart-beta
    title "Cumulative merged pull requests"
    x-axis ["Nov 18", "Nov 20", "Nov 22", "Nov 24", "Nov 26", "Nov 28", "Nov 30", "Dec 1"]
    y-axis "Merged PRs" 0 --> 5
    line [0, 0, 0, 0, 0, 2, 4, 4]
```

### Merged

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
| Syknapse/Contribute-To-This-Project | [fix(css): improve mobile responsiveness](https://github.com/Syknapse/Contribute-To-This-Project/pull/4864) | Dec 1 |
| iTwin/itwinjs-core | [docs(ecname): explain schema/class separator preferences](https://github.com/iTwin/itwinjs-core/pull/10047) | Dec 1 |
| generative-computing/mellea | [docs(examples): add instruction to aLora stembolts io.yaml](https://github.com/generative-computing/mellea/pull/1889) | Dec 1 |
| generative-computing/mellea | [docs: add adapter comparison table and pipeline example](https://github.com/generative-computing/mellea/pull/1888) | Dec 1 |
| ShisatoYano/AutonomousVehicleControlBeginnersGuide | [ci: 👷 Make PR_Evidence and /claim judge the current state and explain ](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide/pull/367) | Dec 1 |
| pwndbg/pwndbg | [feat(gdb): add $heap and $stack convenience variables](https://github.com/pwndbg/pwndbg/pull/4335) | Dec 1 |
| envoyproxy/gateway | [docs: add API reference link to response override task](https://github.com/envoyproxy/gateway/pull/10746) | Dec 1 |
| doobidoo/mcp-memory-service | [fix(dashboard): use the Type field of the add/edit memory modal](https://github.com/doobidoo/mcp-memory-service/pull/2172) | Dec 1 |
| lfnovo/open-notebook | [fix(errors): stop retrying when provider quota is exhausted](https://github.com/lfnovo/open-notebook/pull/1662) | Nov 30 |
| dlt-hub/dlt | [docs: add pipeline component overview diagram](https://github.com/dlt-hub/dlt/pull/4715) | Nov 30 |
| scipy/scipy | [DOC: clarify eigsh tol behaviour on tight eigenvalue clusters](https://github.com/scipy/scipy/pull/26879) | Nov 29 |
| nextcloud/spreed | [fix(call): show leave call button to guests in voice rooms](https://github.com/nextcloud/spreed/pull/20556) | Nov 29 |
| jupyter-book/mystmd | [docs: remove documentation for deprecated multi-project config](https://github.com/jupyter-book/mystmd/pull/3162) | Nov 29 |
| actualbudget/actual | [fix(sync-server): allow install scripts for native dependencies](https://github.com/actualbudget/actual/pull/9736) | Nov 29 |
| vllm-project/vllm-omni | [docs(contributing): add worked boundary-change PR handoff example](https://github.com/vllm-project/vllm-omni/pull/11337) | Nov 28 |
| camunda/camunda-modeler | [fix(camunda-projects): do not group Camunda 7 tabs into projects](https://github.com/camunda/camunda-modeler/pull/6360) | Nov 28 |
| topoteretes/cognee | [docs: Add cognify and search lifecycle diagram (Fixes #6242)](https://github.com/topoteretes/cognee/pull/6886) | Nov 27 |
| open-telemetry/opentelemetry.io | [docs(obi): explain sampler fallback for invalid configuration](https://github.com/open-telemetry/opentelemetry.io/pull/12880) | Nov 27 |

<!-- prpipe:portfolio:end -->
