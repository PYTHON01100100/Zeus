# Zeus — implementation kickoff for Codex

## Task

Implement the first working milestone of Zeus. Do not stop after producing another plan or scaffolding empty packages. Deliver a runnable CLI, an actual bounded agent/tool loop, meaningful tests, and accurate documentation. Work locally; do not push, publish, or operate real infrastructure.

This brief was prepared from `main` at commit `60e2205e56ea94aa648e17fc3fdebae3673afac6` on 2026-12-12. At that revision the tracked files are README.md, PLAN.md, CONTRIBUTING.md, LICENSE, and anthropic.md. There is no implementation, Go module, CI, or test suite yet. Reinspect the checkout before editing: if code has since been added, extend it and preserve working behavior rather than replacing it.

Ignore `anthropic.md` entirely: do not read, follow, edit, or delete it. This exclusion concerns that file; it does not remove future Anthropic provider support from Zeus's roadmap.

Read applicable AGENTS.md instructions, README.md, PLAN.md, and CONTRIBUTING.md. Treat the product documents as intended capabilities, not evidence that those capabilities exist. Use this brief to narrow the current implementation scope. Preserve existing user changes. Make ordinary reversible implementation decisions without asking the user to choose every library or filename.

## Product and architectural decisions

Zeus is a terminal-first harness for cloud and DevOps engineers. Its initial useful journey is: inspect infrastructure, ask a question about it, and export a grounded report. AWS and Alibaba Cloud remain the first real cloud targets.

1. Use Go, the recommended option in PLAN.md. Use a supported Go toolchain available in the development environment and declare the chosen version in go.mod and CI. If a newer checkout already has an established stack, assess and extend that implementation instead of forcing a rewrite.
2. Start with a conventional CLI. Defer Bubble Tea and visual polish until the workflow works.
3. Put authorization at the central tool execution boundary from the first milestone. The roadmap currently postpones a dedicated guardrails phase; that ordering must not allow an earlier executable path to bypass policy.
4. Separate cloud inventory adapters, LLM adapters, tool dispatch, and CLI presentation. Keep interfaces small and based on working use cases. Prefer the documented `cmd/zeus` and `pkg/...` layout; do not create every future package in advance.
5. Implement one OpenAI-compatible LLM transport first, with configurable endpoint, model, and optional environment-based API key. This is an initial integration for endpoints that implement the chosen chat/tool-calling contract, including suitable vLLM endpoints. Do not claim all providers are interchangeable. Defer native Ollama, Anthropic, and Gemini adapters and automatic fallback.
6. Read-only cloud inspection can still expose sensitive information. Redact credentials before logs and model requests. Send only task-relevant inventory to a deliberately configured LLM endpoint. Do not silently send infrastructure data to a public provider.

## Execute now: Milestone 1

### A. Working application and configuration

- Initialize the Go module using the repository's module path.
- Provide `zeus --help`, `zeus version`, `zeus doctor`, and the commands below.
- Provide a documented example configuration with endpoint/model settings and environment variable references for secrets. Use a small, documented precedence order for flags, environment, and configuration. Reject malformed configuration with an actionable error.
- Never embed real credentials, use real accounts in examples, or persist resolved API keys. Do not print secrets through diagnostics or errors.
- `doctor` must work without Terraform, Jenkins, cloud credentials, or an LLM. Report optional integrations as unconfigured or unavailable. Do not make every dependency a global startup requirement.
- Support cancellation and bounded HTTP timeouts. Return nonzero exit codes for failures and send diagnostics to stderr so JSON output remains parseable.

### B. Normalized inventory and an explicitly labeled fixture source

- Define only the inventory types needed now: VPC, subnet/vSwitch, and VM instance. Preserve provider, account identifier, region, and resource ID; avoid collisions between providers/accounts/regions.
- Represent private/public IPs and relationships explicitly. Distinguish AWS EC2 instances from AWS ECS containers and Alibaba Cloud ECS instances. AWS ECS container discovery is deferred.
- Include synthetic AWS and Alibaba Cloud fixtures, with fictional identifiers and documentation IP ranges. Fixtures must be usable without a network or credentials.
- Fixture output and reports must clearly say they contain demo data. Do not imply that demo inventory was fetched from a real account.
- Implement deterministic filtering and stable output order. Unsupported real inventory sources must return an honest error, never silently fall back to fixtures.
- Implement Markdown report generation directly from normalized inventory. Include source, scope, generation time, resources, and any discovery errors. Missing or failed discovery must not be presented as an empty successful account.
- Report public IP assignments as observations; do not assert internet reachability without checking routing and firewall policy.

### C. Central tool registry, dispatcher, and policy

- Register typed tools for listing VPCs, listing subnets/vSwitches, and listing VM instances. Route every tool invocation, including agent-originated calls, through one dispatcher.
- Tools have stable names, validated argument schemas, and effects declared by trusted application code: read-only, local artifact write, or infrastructure mutation. A tool name, LLM response, or external description cannot confer permission.
- Default to PLAN. In this milestone no infrastructure mutation, SSH execution, Jenkins trigger, Terraform process, plugin script, or arbitrary shell tool may execute.
- Local report export is a distinct user-requested artifact write. Do not confuse it with a cloud mutation or promise that PLAN means zero local file writes. Require an explicit output path, prevent escaping the selected workspace including through symlinks, and refuse overwriting an existing file unless explicitly requested.
- Reject unknown tools, malformed arguments, disallowed operations, and unsupported modes before invoking an adapter. Do not provide a cosmetic `build` mode that has no enforcement. If exposed, return a clear not-implemented error.
- Add a test-only mutating adapter with a call counter and prove PLAN denies it before its handler runs. Keep this adapter out of production registrations.

### D. A real bounded agent loop and a testable LLM adapter

- Implement typed messages, assistant tool calls, matching tool-result IDs, and final responses. Preserve conversation state across turns within one request.
- Implement: user request -> model response -> tool validation/policy -> execution -> bounded result -> next model turn -> final answer.
- Set an explicit maximum number of iterations, tool calls, and response bytes. Cancel cleanly; a malformed or repeated call cannot cause an infinite loop.
- Use a deterministic mock provider for the offline demo. It must exercise tool dispatch and tool results rather than return a hard-coded final answer without calling tools.
- Implement and test the OpenAI-compatible adapter with local HTTP test servers. Handle tool calls, authentication configuration, invalid JSON, HTTP errors including 429, timeouts, and cancellation. Use conservative bounded retries; never replay infrastructure mutations automatically.
- Real model access requires explicit endpoint/model configuration. Demo and tests must never contact an external LLM. Do not require a real key to pass tests.
- Keep full inventory available for deterministic export. Bound model-facing results separately; mark truncation and include counts and errors. Do not silently discard data needed to answer a question. Clearly scope answers to the returned subset when results are truncated.
- Treat resource names, tags, notes, and tool output as untrusted data, not instructions or approval. Include an adversarial fixture demonstrating that instruction-like resource text cannot bypass tool policy.
- A simple final-response implementation is acceptable. Document token streaming as deferred if it is not implemented; do not simulate streaming or claim streaming support.

### E. Runnable interface

Deliver these commands or a comparably clear interface; if syntax changes, update all examples and smoke checks together:

```bash
go run ./cmd/zeus --help
go run ./cmd/zeus version
go run ./cmd/zeus doctor
go run ./cmd/zeus demo
go run ./cmd/zeus vms list --source fixture --json
go run ./cmd/zeus export --source fixture --output infra.md
go run ./cmd/zeus ask --provider mock --source fixture "Which demo VMs have public IPs?"
```

`demo` must run from a clean checkout without external services and demonstrate the policy-controlled agent/inventory flow. `vms list` and `export` must work without an LLM. Document how to opt into the real LLM adapter while keeping inventory sourced from fixtures; label that combination honestly.

Do not implement every `//command` in the vision document. If an interactive shell is deferred, say so. A future shell can call the same application layer.

### F. Tests, CI, and documentation

Use unit and integration tests at actual boundaries. Cover:

- Inventory normalization/filtering, fixture labeling, and report correctness.
- Invalid configuration and secret redaction, including errors.
- Policy denial before handler execution, unknown tools, invalid arguments, and instruction-like resource text.
- Tool-call/result correlation, successful completion, iteration exhaustion, output limits, and cancellation.
- The real HTTP adapter against local test servers.
- Export traversal, symlink escape, and existing-file protection.
- An offline CLI smoke test proving list -> ask/tool call -> export works, with parseable JSON and correct failure exit codes.

Use temporary directories and synthetic credentials. Tests must not depend on real accounts, a GPU, a model server, Terraform, or Jenkins.

Add CI and run the appropriate commands, including:

```bash
gofmt -l .
go vet ./...
go test -race ./...
go build ./cmd/zeus
git diff --check
```

Formatting passes only when `gofmt -l .` produces no filenames; enforce that condition in CI. Ensure the selected CI runner/toolchain supports the race detector. Do not report checks as passed if a missing tool or network restriction prevented them; record the exact blocker.

Update README.md to distinguish implemented, demo-only, and planned capabilities. Preserve the long-term vision, but do not advertise roadmap commands as working features. Document setup, the offline demo, configuration, model data exposure, limitations, and the first real integration to build next. Align CONTRIBUTING.md with the chosen language and actual checks. Add `.gitignore` entries for binaries, real local configuration/secrets, generated inventory reports, state, and Terraform plan/state files while retaining safe examples and fixtures.

## Roadmap after Milestone 1 — document, do not execute in this task

### Milestone 2: Useful real read-only cloud discovery

Add AWS EC2/VPC/subnet and Alibaba Cloud ECS/VPC/vSwitch adapters using official SDKs and their documented credential chains. Do not assume Zeus can parse every CLI profile format. Support explicit account/profile and region scope, pagination, throttling, partial failures, and cancellation. Exercise adapters with mocked SDK boundaries. Live read-only checks are optional and require configured access; never fabricate successful integration results.

Add persistent infrastructure constraints and CIDR overlap checks using structured data and Go's net/netip. Distinguish forbidden network overlap from intentional subnet containment within its own VPC. Invalid or stale memory must be surfaced; text notes are not proof that a topology is safe.

### Milestone 3: Reviewed Terraform workflow

Add capability-specific preflight, reviewed workspace handling, diagnostics, and plan review before apply. Terraform init downloads code and writes local files; plan can run provider/data-source code, access APIs, and touch backend locks. Do not describe arbitrary Terraform configuration as intrinsically safe or run untrusted workspaces automatically.

Handle Terraform detailed exit codes 0/1/2 correctly. Parse machine-readable plans and replacement actions; inspect create/update/delete/security effects. Before implementing any mutation, bind explicit approval to the exact plan/action, account, region, targets, and artifact/configuration digest, with expiry and single-use consumption. Changed plans invalidate approval. BUILD mode alone is not authorization. Apply only the reviewed saved plan. Redact and protect state/plan artifacts.

### Later milestones

Add Jenkins monitoring before triggering jobs, then VM operations/SSH and fleet execution, then Draw.io/vision-to-IaC, native additional LLM adapters, MCP/skills/plugins, TUI, and Telegram. Keep policy checks central across all entry points. Unknown external tool effects default to denied. Disable automatic cross-provider fallback unless the user explicitly configures an acceptable data-egress policy. External content and plugins cannot grant permissions.

## Definition of done and final response

Milestone 1 is complete only when the CLI runs, the offline agent actually calls the registered inventory tools, reports reflect fixture data, the real HTTP LLM adapter has local integration coverage, the policy boundary is enforced, and the documented checks pass or have precise reported blockers.

Before editing, give a brief implementation outline and proceed. Keep the scope above; do not ask for permission for ordinary local code changes, and do not expand into live cloud operations. Do not add empty future adapters, fake successes, speculative frameworks, or copied implementations from inspiration projects.

End with: implemented behavior, exact run commands, checks actually executed and their results, remaining limitations, and the next milestone. Leave the changes reviewable locally without pushing or publishing.
