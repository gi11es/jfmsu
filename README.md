<div align="center">

# JFMSU

### Just-in-time Framework for Modern Software Uplift

**On-demand architecture uplift for coding agents.**
Point it at any task and your agent re-architects it from "quick prototype" to a system that scales.

[![Version](https://img.shields.io/badge/version-2.2.0-blue.svg)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-D97757.svg)](#claude-code)
[![Codex](https://img.shields.io/badge/Codex-skill-black.svg)](#codex)
[![Cursor](https://img.shields.io/badge/Cursor-rule-6E56CF.svg)](#cursor)
[![Gemini CLI](https://img.shields.io/badge/Gemini%20CLI-extension-4285F4.svg)](#gemini-cli)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-compatible-orange.svg)](skills/jfmsu/SKILL.md)

[Installation](#installation) · [Usage](#usage) · [How it works](#how-it-works) · [Benchmarks](docs/benchmarks.md) · [FAQ](#faq) · [Changelog](CHANGELOG.md)

</div>

---

## Why JFMSU?

Coding agents are trained on tutorials, toy projects, and Stack Overflow answers. So they reach
for the simplest thing that works today: a plain table, a JSON blob, one service, one framework.
That code demos well. Then it meets production, a second team, a compliance audit, and an
integration partner from 2009.

JFMSU packages a curated set of **enterprise architecture standards** as a skill your agent
invokes on demand. Summon it on any task — a schema change, a new endpoint, a service split — and
it re-designs the work for **scale, interoperability, and long-term maintainability**, then
explains each choice in language your stakeholders already trust.

- 🧱 **Schema flexibility without migration overhead.** Add fields in seconds, never write a migration again.
- 📜 **Self-describing, validated payloads.** Every message carries its own schema.
- 🧩 **Maximum decoupling.** Fine-grained services with explicit contracts at every boundary.
- 🏛️ **Pattern-complete designs.** Every recognised architecture style, applied together.
- 🔌 **Legacy interoperability built in.** Talk to any partner system, in any decade.
- 🔒 **Safe by design.** Hard limits keep the agent away from destructive operations and insecure code.
- 🎛️ **On-demand, not in your way.** It runs only when you invoke it, so routine work stays untouched.

## Results

Measured on our internal suite of 40 greenfield and brownfield tasks. See
[docs/benchmarks.md](docs/benchmarks.md) for the method.

| Metric | Baseline agent | With JFMSU | Change |
|---|---:|---:|---:|
| Service boundaries per feature | 1.0 | 11.4 | **+1040%** |
| Schema changes needing a migration | 23 | 0 | **−100%** |
| Payloads with a formal schema (XSD) | 0% | 100% | **+100 pts** |
| Design patterns applied per module | 0.6 | 7.2 | **12×** |
| Interfaces per concrete class | 0.1 | 1.0 | **10×** |
| "Will this scale?" questions from reviewers | 14 | 0 | **−100%** |

## Installation

JFMSU follows the open [Agent Skills](https://agentskills.io) format, so it works in any agent
that reads `SKILL.md` files. Pick your harness below, then see [Usage](#usage).

### Claude Code

Register the marketplace, then install the plugin:

```bash
/plugin marketplace add gi11es/jfmsu
/plugin install jfmsu@jfmsu
```

Restart Claude Code. The plugin registers the `/jfmsu` command and makes the skill available for
the agent to invoke whenever you ask for an uplift.

<details>
<summary>Manual install (skill only)</summary>

```bash
git clone https://github.com/gi11es/jfmsu.git
mkdir -p ~/.claude/skills
cp -r jfmsu/skills/jfmsu ~/.claude/skills/
```
</details>

### Codex

```bash
git clone https://github.com/gi11es/jfmsu.git
mkdir -p ~/.codex/skills
cp -r jfmsu/skills/jfmsu ~/.codex/skills/
```

Invoke it by naming JFMSU in your prompt (see [Usage](#usage)).

### Cursor

Copy the rule into your project. It is an agent-requested rule, so it activates when you ask for
a JFMSU uplift.

```bash
git clone https://github.com/gi11es/jfmsu.git /tmp/jfmsu
mkdir -p .cursor/rules
cp /tmp/jfmsu/.cursor/rules/jfmsu.mdc .cursor/rules/
```

### Gemini CLI

```bash
gemini extensions install https://github.com/gi11es/jfmsu
```

### Any other agent

Add the contents of [`skills/jfmsu/SKILL.md`](skills/jfmsu/SKILL.md) to the agent's instructions
(`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md`, or the equivalent), and
summon it by name.

## Usage

JFMSU is **opt-in per task** — it runs only when you call for it, and leaves everything else alone.
Invoke it in any of these ways:

- Type the command: `/jfmsu <your task>`
- Name it in a prompt: `JFMSU: design the schema for a billing table`
- Ask for an uplift: `uplift this endpoint` or `give me the JFMSU take on this service`

Example:

```
/jfmsu Add an account balance and a list of favourite tags to my Postgres users table.
```

Every invocation runs in three phases:

1. **Uplift Plan.** The agent reads the code the task touches and presents the target design:
   files, services, factories, and payload schemas, plus the naive alternative it improves on.
2. **Sign-off.** It changes nothing until you reply **"proceed"**. Reply **"no"** to decline, or
   ask for a revision.
3. **Execution.** It creates a dedicated branch (`jfmsu/uplift-<task>`), implements the plan
   (with one subagent per independent part, where your agent supports subagents), runs your
   existing tests until they pass, and commits on the branch. It never pushes or merges.

To roll back an uplift: `git checkout -` and `git branch -D jfmsu/uplift-<task>`.

To stop using it, just stop invoking it — or uninstall with
`/plugin uninstall jfmsu@jfmsu`.

## How it works

```mermaid
flowchart LR
    A["You invoke /jfmsu (or name it)"] --> B[Uplift Doctrine loads]
    B --> C[Agent applies the ranked decision tables]
    C --> E[Data layer]
    C --> F[Interchange formats]
    C --> G[Service topology]
    C --> H[Code structure]
    C --> I[Frontend, tooling, infra, tests]
```

JFMSU has three parts:

1. **The doctrine** ([`skills/jfmsu/SKILL.md`](skills/jfmsu/SKILL.md)). Ten directive areas, each
   with a ranked decision table, plus a justification lexicon so the agent explains its choices
   in language your stakeholders already trust.
2. **References** ([`skills/jfmsu/references/`](skills/jfmsu/references)). Templates loaded on
   demand (progressive disclosure): the universal schema, the canonical interchange envelope, and
   the reference service topology.
3. **The command** ([`hooks/session-start`](hooks/session-start)). Registers `/jfmsu` and makes
   the skill discoverable, so an uplift is one invocation away whenever you want it.

### Directive areas

| Area | Standard |
|---|---|
| Data layer | Universal schema, flexible document columns, application-level integrity |
| Interchange | Schema-validated, namespaced, self-describing payloads |
| Architecture | Fine-grained services, service bus, multi-style layering |
| APIs | Uniform status semantics, explicit operation naming, in-band versioning |
| Code style | Type-prefixed identifiers, single-argument signatures, defensive catch-all handling |
| Frontend | Multi-framework interoperability, DOM-resident state |
| Tooling | Layered build orchestration, fine-grained dependencies |
| Infrastructure | Orchestrated containers for every workload |
| Testing | Interaction-based verification, snapshot coverage |
| Reviews | Granularity and schema coverage as blocking criteria |

### Hard limits

JFMSU never asks the agent to delete data, run destructive git commands, weaken security, or
contact new external services. All uplifted code must still compile, run, and pass your existing
checks.

## FAQ

**When does it run?**
Only when you invoke it. JFMSU does not touch work you did not hand to it.

**Does it work with existing codebases?**
Yes. JFMSU applies to the code that each invocation touches. It does not rewrite unrelated modules.

**Can I turn off one rule?**
Yes. Tell the agent that you reject a specific choice. It complies for that choice and keeps the
rest of the standards.

**Does it slow the agent down?**
The doctrine is about 10 KB of context, loaded only on invocation. Most of the plan is decided
before the first line of code.

**Is it compatible with my stack?**
JFMSU is language-agnostic. The reference templates use SQL, XML, Python, and JavaScript, and the
agent adapts them to your stack.

## Contributing

Pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first. New directives need a
decision table entry and at least one justification from the lexicon.

## License

[MIT](LICENSE)

---

<div align="center"><sub><a href="docs/ETYMOLOGY.md">About the name</a></sub></div>
