# Graph Report - talos  (2026-12-19)

## Corpus Check
- 39 files · ~28,245 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 6 file(s) not represented in the graph (top: (none) 5, .xg 1)

## Summary
- 625 nodes · 1422 edges · 28 communities (26 shown, 2 thin omitted)
- Extraction: 88% EXTRACTED · 12% INFERRED · 0% AMBIGUOUS · INFERRED: 168 edges (avg confidence: 0.83)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `181c445a`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- main.go
- testing.T
- web_test.go
- with
- rag.go
- talos
- context.Context
- Server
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

## God Nodes (most connected - your core abstractions)
1. `Server` - 61 edges
2. `New()` - 34 edges
3. `Team` - 28 edges
4. `Agent` - 26 edges
5. `Config` - 26 edges
6. `Library` - 20 edges
7. `hostServer()` - 20 edges
8. `Open()` - 19 edges
9. `NewTeam()` - 18 edges
10. `req()` - 17 edges

## Surprising Connections (you probably didn't know these)
- `run()` --calls--> `stop()`  [INFERRED]
  cmd/talos/main.go → ui/main.xg.go
- `Agent` --references--> `Chat`  [EXTRACTED]
  agent/agent.go → llm/llm.go
- `compact()` --references--> `Message`  [EXTRACTED]
  agent/agent.go → llm/llm.go
- `TestSupervisorDelegatesToSpecialists()` --calls--> `New()`  [EXTRACTED]
  agent/agent_test.go → web/web.go
- `TestFetchURLOnlyOpensURLsFromTheUserOrSearch()` --calls--> `New()`  [EXTRACTED]
  agent/agent_test.go → web/web.go

## Import Cycles
- None detected.

## Communities (28 total, 2 thin omitted)

### Community 0 - "main.go"
Cohesion: 0.06
Nodes (42): httpPage(), dockerfileInstructions(), readCompose(), slices_contains(), TestComposeEnvironmentIsReadOneVariableAtATime(), TestComposeHostDirsOverride(), TestComposeSecurityPosture(), TestDockerfileInstructions() (+34 more)

### Community 1 - "testing.T"
Cohesion: 0.09
Nodes (60): TestDelegatedTasksAreBounded(), TestSupervisorDelegatesToSpecialists(), TestWebResearcherCanBeDisabled(), NewTeam(), Open(), Split(), TestCorruptIndexAndChangedSettingsAreHandled(), TestFailedPDFsAreRememberedOnlyWhenTheFileIsAtFault() (+52 more)

### Community 2 - "web_test.go"
Cohesion: 0.07
Nodes (47): Client, pageTransport, Result, attr(), BlockedIP(), boundIdle(), ddgTarget(), hasClass() (+39 more)

### Community 3 - "with"
Cohesion: 0.06
Nodes (40): concurrency, cancel-in-progress, group, BASE, name, runs-on, steps, timeout-minutes (+32 more)

### Community 4 - "rag.go"
Cohesion: 0.10
Nodes (13): TestFetchURLOnlyOpensURLsFromTheUserOrSearch(), Team, num(), pdfTools(), webTools(), Tool, urlGuard, badFile (+5 more)

### Community 5 - "talos"
Cohesion: 0.06
Nodes (34): 1. Correction, 2. Warning, 3. Temporary Ban, 4. Permanent Ban, Attribution, Contributor Covenant Code of Conduct, Enforcement, Enforcement Guidelines (+26 more)

### Community 6 - "context.Context"
Cohesion: 0.12
Nodes (11): script, Message, failEmb, fakeEmb, gateAfter, slowEmb, blocker, countEmb (+3 more)

### Community 7 - "Server"
Cohesion: 0.13
Nodes (7): Event, job, libSource, libStatus, Server, probeDir(), writeJSON()

### Community 8 - "main.xg.go"
Cohesion: 0.15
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
Cohesion: 0.33
Nodes (5): Comments, docs and commits, Global rules, Model selection, PRs, Skills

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

## Knowledge Gaps
- **1 isolated node(s):** `github.com/elaous/talos`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 202 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **2 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Server` connect `Server` to `main.go`, `testing.T`, `web_test.go`, `rag.go`, `context.Context`, `main.xg.go`, `agent_test.go`?**
  _High betweenness centrality (0.063) - this node is a cross-community bridge._
- **Are the 16 inferred relationships involving `New()` (e.g. with `TestConcurrentFirstUseOfAProxyIsSafe()` and `TestDirectFetchesJudgeTheDialledAddress()`) actually correct?**
  _`New()` has 16 INFERRED edges - model-reasoned connections that need verification._
- **What connects `github.com/elaous/talos` to the rest of the system?**
  _1 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `main.go` be split into smaller, more focused modules?**
  _Cohesion score 0.05981981981981982 - nodes in this community are weakly interconnected._
- **Why does `Team` connect `rag.go` to `main.go`, `testing.T`, `web_test.go`, `Server`?**
  _High betweenness centrality (0.019) - this node is a cross-community bridge._
- **Should `testing.T` be split into smaller, more focused modules?**
  _Cohesion score 0.08985507246376812 - nodes in this community are weakly interconnected._
- **Why does `Agent` connect `agent_test.go` to `main.go`, `testing.T`, `rag.go`, `Server`?**
  _High betweenness centrality (0.015) - this node is a cross-community bridge._