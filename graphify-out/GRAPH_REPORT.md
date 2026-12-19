# Graph Report - talos  (2026-12-19)

## Corpus Check
- 40 files · ~28,593 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 6 file(s) not represented in the graph (top: (none) 5, .xg 1)

## Summary
- 626 nodes · 1423 edges · 33 communities (31 shown, 2 thin omitted)
- Extraction: 88% EXTRACTED · 12% INFERRED · 0% AMBIGUOUS · INFERRED: 168 edges (avg confidence: 0.83)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `c5a9b9bb`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- main.go
- testing.T
- testing.T
- with
- Server
- talos
- context.Context
- webTools
- main.xg.go
- talos
- agent_test.go
- steps
- linters
- attributes
- body
- with
- security.yml
- gosec
- steps
- on
- updates
- Global rules
- contact_links
- talos
- PULL_REQUEST_TEMPLATE.md
- codeql
- targeted-tests.sh
- github.com/elaous/talos
- web.go
- rag_test.go
- Config
- llm_test.go
- docker_test.go

## God Nodes (most connected - your core abstractions)
1. `Server` - 61 edges
2. `New()` - 34 edges
3. `Team` - 28 edges
4. `Config` - 26 edges
5. `Agent` - 26 edges
6. `Library` - 20 edges
7. `hostServer()` - 20 edges
8. `Open()` - 19 edges
9. `NewTeam()` - 18 edges
10. `req()` - 17 edges

## Surprising Connections (you probably didn't know these)
- `run()` --calls--> `stop()`  [INFERRED]
  cmd/talos/main.go → ui/main.xg.go
- `client` --references--> `Endpoint`  [EXTRACTED]
  llm/llm.go → config/config.go
- `Team` --references--> `Config`  [EXTRACTED]
  agent/team.go → config/config.go
- `NewTeam()` --references--> `Config`  [EXTRACTED]
  agent/team.go → config/config.go
- `allowedHosts()` --references--> `Config`  [EXTRACTED]
  cmd/talos/main.go → config/config.go

## Import Cycles
- None detected.

## Communities (33 total, 2 thin omitted)

### Community 0 - "main.go"
Cohesion: 0.15
Nodes (10): checkWritable(), healthURL(), probeWritable(), allowedHosts(), TestAllowedHosts(), TestAllowedHostsAreBracketFree(), TestCheckWritable(), TestCheckWritableHintsMatchTheCause() (+2 more)

### Community 1 - "testing.T"
Cohesion: 0.10
Nodes (43): NewTeam(), main(), run(), final, probeDir(), removeStaleBackups(), do(), failRestoreOnce() (+35 more)

### Community 2 - "testing.T"
Cohesion: 0.14
Nodes (38): TestDelegatedTasksAreBounded(), TestSupervisorDelegatesToSpecialists(), TestWebResearcherCanBeDisabled(), dockerfileInstructions(), TestDockerfileInstructions(), TestStartUpChecksAreWired(), writeCfg(), BlockedIP() (+30 more)

### Community 3 - "with"
Cohesion: 0.06
Nodes (40): concurrency, cancel-in-progress, group, BASE, name, runs-on, steps, timeout-minutes (+32 more)

### Community 4 - "Server"
Cohesion: 0.12
Nodes (4): Team, libSource, libStatus, Server

### Community 5 - "talos"
Cohesion: 0.06
Nodes (34): 1. Correction, 2. Warning, 3. Temporary Ban, 4. Permanent Ban, Attribution, Contributor Covenant Code of Conduct, Enforcement, Enforcement Guidelines (+26 more)

### Community 6 - "context.Context"
Cohesion: 0.07
Nodes (21): script, checkHealth(), TestCheckHealth(), client, Embedder, Message, badFile, Chunk (+13 more)

### Community 7 - "webTools"
Cohesion: 0.13
Nodes (10): TestFetchURLOnlyOpensURLsFromTheUserOrSearch(), Event, httpPage(), num(), pdfTools(), webTools(), Tool, urlGuard (+2 more)

### Community 8 - "main.xg.go"
Cohesion: 0.16
Nodes (18): libSource, libStatus, App(), call(), finish(), Library(), main(), Message() (+10 more)

### Community 9 - "talos"
Cohesion: 0.08
Nodes (25): context, TALOS_EMBED_BASE_URL, TALOS_LLM_BASE_URL, image, profiles, restart, volumes, services (+17 more)

### Community 10 - "agent_test.go"
Cohesion: 0.16
Nodes (20): Agent, asText(), clip(), compact(), cutValue(), ExtractJSON(), shortenCall(), TestCompactBoundsLongHistoryAndReplies() (+12 more)

### Community 11 - "steps"
Cohesion: 0.08
Nodes (23): name, runs-on, steps, timeout-minutes, jobs, full-tests, name, on (+15 more)

### Community 12 - "linters"
Cohesion: 0.12
Nodes (16): exclude-functions, rules, formatters, enable, linters, default, enable, exclusions (+8 more)

### Community 13 - "attributes"
Cohesion: 0.13
Nodes (14): description, label, options, render, value, body, attributes, id (+6 more)

### Community 14 - "body"
Cohesion: 0.17
Nodes (11): description, label, body, attributes, id, type, validations, description (+3 more)

### Community 15 - "with"
Cohesion: 0.17
Nodes (12): with, build-mode, cache-dependency-path, category, check-latest, go-version, languages, name (+4 more)

### Community 16 - "security.yml"
Cohesion: 0.20
Nodes (9): concurrency, cancel-in-progress, group, name, runs-on, timeout-minutes, jobs, govulncheck (+1 more)

### Community 17 - "gosec"
Cohesion: 0.24
Nodes (10): permissions, name, permissions, runs-on, timeout-minutes, gosec, permissions, actions (+2 more)

### Community 18 - "steps"
Cohesion: 0.46
Nodes (8): steps, steps, steps, if, name, run, uses, working-directory

### Community 19 - "on"
Cohesion: 0.25
Nodes (8): on, pull_request, push, schedule, workflow_dispatch, branches, branches, cron

### Community 20 - "updates"
Cohesion: 0.29
Nodes (6): interval, updates, directory, package-ecosystem, schedule, version

### Community 21 - "Global rules"
Cohesion: 0.29
Nodes (6): Comments, docs and commits, Global rules, graphify, Model selection, PRs, Skills

### Community 22 - "contact_links"
Cohesion: 0.33
Nodes (5): blank_issues_enabled, contact_links, about, name, url

### Community 23 - "talos"
Cohesion: 0.40
Nodes (4): services, talos, user, volumes

### Community 24 - "PULL_REQUEST_TEMPLATE.md"
Cohesion: 0.40
Nodes (4): Changes, Checklist, Summary, Testing

### Community 25 - "codeql"
Cohesion: 0.40
Nodes (5): if, name, runs-on, timeout-minutes, codeql

### Community 28 - "web.go"
Cohesion: 0.11
Nodes (16): Client, pageTransport, Result, attr(), boundIdle(), ddgTarget(), hasClass(), hostWithPort() (+8 more)

### Community 29 - "rag_test.go"
Cohesion: 0.17
Nodes (17): Open(), Split(), TestCorruptIndexAndChangedSettingsAreHandled(), TestFailedPDFsAreRememberedOnlyWhenTheFileIsAtFault(), TestIngestHonoursCancellation(), TestIngestSearchPersistAndSkipUnchanged(), TestLibraryWithoutAPathSavesNothing(), TestLongIngestSavesProgressWhileRunning() (+9 more)

### Community 30 - "Config"
Cohesion: 0.23
Nodes (8): Config, Default(), Load(), LoadEnv(), TestApplyEnv(), TestLoadDefaultsAndValidation(), TestLoadEnvRejectsBadValues(), TestValidateListenBaseURLsAndAllowedHosts()

### Community 31 - "llm_test.go"
Cohesion: 0.27
Nodes (7): Endpoint, Chat, NewChat(), NewEmbedder(), TestOllamaChatAndEmbed(), TestOpenAICompatibleOrdersEmbeddingsByIndex(), TestUnreachableServerSaysSo()

### Community 32 - "docker_test.go"
Cohesion: 0.46
Nodes (6): readCompose(), slices_contains(), TestComposeEnvironmentIsReadOneVariableAtATime(), TestComposeHostDirsOverride(), TestComposeSecurityPosture(), composeFile

## Knowledge Gaps
- **1 isolated node(s):** `github.com/elaous/talos`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 203 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **2 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Server` connect `Server` to `main.go`, `testing.T`, `context.Context`, `webTools`, `agent_test.go`, `web.go`, `rag_test.go`, `Config`, `llm_test.go`?**
  _High betweenness centrality (0.063) - this node is a cross-community bridge._
- **Are the 16 inferred relationships involving `New()` (e.g. with `TestConcurrentFirstUseOfAProxyIsSafe()` and `TestDirectFetchesJudgeTheDialledAddress()`) actually correct?**
  _`New()` has 16 INFERRED edges - model-reasoned connections that need verification._
- **What connects `github.com/elaous/talos` to the rest of the system?**
  _1 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `testing.T` be split into smaller, more focused modules?**
  _Cohesion score 0.09713487071977638 - nodes in this community are weakly interconnected._
- **Why does `Team` connect `Server` to `main.go`, `testing.T`, `testing.T`, `context.Context`, `webTools`, `web.go`, `rag_test.go`, `Config`, `llm_test.go`?**
  _High betweenness centrality (0.019) - this node is a cross-community bridge._
- **Should `testing.T` be split into smaller, more focused modules?**
  _Cohesion score 0.13658536585365855 - nodes in this community are weakly interconnected._
- **Why does `Agent` connect `agent_test.go` to `main.go`, `testing.T`, `Server`, `webTools`, `Config`, `llm_test.go`?**
  _High betweenness centrality (0.015) - this node is a cross-community bridge._