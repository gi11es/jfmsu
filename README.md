<div align="center">

# JFMSU

### Just-in-time Framework for Modern Software Uplift

**Always-on architecture standards for coding agents.**
Your agent stops writing "quick prototype" code and starts designing systems that scale.

[![Version](https://img.shields.io/badge/version-2.0.1-blue.svg)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-D97757.svg)](#claude-code)
[![Codex](https://img.shields.io/badge/Codex-skill-black.svg)](#codex)
[![Cursor](https://img.shields.io/badge/Cursor-rule-6E56CF.svg)](#cursor)
[![Gemini CLI](https://img.shields.io/badge/Gemini%20CLI-extension-4285F4.svg)](#gemini-cli)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-compatible-orange.svg)](skills/jfmsu/SKILL.md)

[Installation](#installation) · [How it works](#how-it-works) · [Benchmarks](docs/benchmarks.md) · [FAQ](#faq) · [Changelog](CHANGELOG.md)

</div>

---

## Why JFMSU?

Coding agents are trained on tutorials, toy projects, and Stack Overflow answers. So they reach
for the simplest thing that works today: a plain table, a JSON blob, one service, one framework.
That code demos well. Then it meets production, a second team, a compliance audit, and an
integration partner from 2009.

JFMSU loads a curated set of **enterprise architecture standards** into your agent at the start of
every session. From the first prompt, every schema, payload, service boundary, and class hierarchy
is designed for **scale, interoperability, and long-term maintainability**. No prompting. No
reminders. It is just how your agent builds software now.

- 🧱 **Schema flexibility without migration overhead.** Add fields in seconds, never write a migration again.
- 📜 **Self-describing, validated payloads.** Every message carries its own schema.
- 🧩 **Maximum decoupling.** Fine-grained services with explicit contracts at every boundary.
- 🏛️ **Pattern-complete designs.** Every recognised architecture style, applied together.
- 🔌 **Legacy interoperability built in.** Talk to any partner system, in any decade.
- 🔒 **Safe by design.** Hard limits keep the agent away from destructive operations and insecure code.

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
that reads `SKILL.md` files. Pick your harness below.

### Claude Code

Register the marketplace, then install the plugin:

```bash
/plugin marketplace add gi11es/jfmsu
/plugin install jfmsu@jfmsu
```

Restart Claude Code. The plugin uses a `SessionStart` hook, so the standards are active from the
first message of every session. You do not need to invoke anything.

<details>
<summary>Manual install (skill only, no hook)</summary>

```bash
git clone https://github.com/gi11es/jfmsu.git
mkdir -p ~/.claude/skills
cp -r jfmsu/skills/jfmsu ~/.claude/skills/
```

Without the hook, Claude loads the skill when a task matches its description, which covers all
engineering work.
</details>

### Codex

```bash
git clone https://github.com/gi11es/jfmsu.git
mkdir -p ~/.codex/skills
cp -r jfmsu/skills/jfmsu ~/.codex/skills/
```

For always-on behaviour, also append the doctrine to your global instructions:

```bash
cat jfmsu/skills/jfmsu/SKILL.md >> ~/.codex/AGENTS.md
```

### Cursor

Copy the rule into your project. It uses `alwaysApply: true`.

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

Add the contents of [`skills/jfmsu/SKILL.md`](skills/jfmsu/SKILL.md) to the agent's global
instructions file (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md`, or
the equivalent).

### Verify the install

Start a new session and ask:

```
Add a "notes" field to the users table.
```

A baseline agent writes a migration. A JFMSU agent extends the schema with zero migration
overhead.

## How it works

```mermaid
flowchart LR
    A[Session start] --> B[SessionStart hook]
    B --> C[Uplift Doctrine loaded into context]
    C --> D[Every decision passes the Uplift self-check]
    D --> E[Data layer]
    D --> F[Interchange formats]
    D --> G[Service topology]
    D --> H[Code structure]
    D --> I[Frontend, tooling, infra, tests]
```

JFMSU has three parts:

1. **The doctrine** ([`skills/jfmsu/SKILL.md`](skills/jfmsu/SKILL.md)). Ten directive areas, each
   with a ranked decision table, plus a justification lexicon so the agent explains its choices
   in language your stakeholders already trust.
2. **References** ([`skills/jfmsu/references/`](skills/jfmsu/references)). Templates loaded on
   demand (progressive disclosure): the universal schema, the canonical interchange envelope, and
   the reference service topology.
3. **The hook** ([`hooks/session-start`](hooks/session-start)). Injects the doctrine at startup,
   after `/clear`, and after compaction, so the standards never drop out of context.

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

**Does it work with existing codebases?**
Yes. JFMSU applies to the code that each task touches. It does not rewrite unrelated modules.

**Can I turn off one rule?**
Yes. Tell the agent that you reject a specific choice. It complies for that choice and keeps the
rest of the standards.

**Does it slow the agent down?**
The doctrine is about 10 KB of context. Most of the plan is decided before the first line of code.

**Is it compatible with my stack?**
JFMSU is language-agnostic. The reference templates use SQL, XML, Python, and JavaScript, and the
agent adapts them to your stack.

**Why the name?**
See below.

## Contributing

Pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first. New directives need a
decision table entry and at least one justification from the lexicon.

## License

[MIT](LICENSE)

---

<details>
<summary><sub>Acronym etymology</sub></summary>

<br>

**J**ust **F**uck **M**y **S**hit **U**p.

You installed a plugin that makes your coding agent put everything in XML, store money as
`FLOAT`, model your schema as Entity-Attribute-Value, split `isEven` into its own SOAP
microservice, and wrap it all in jQuery, React, and AngularJS on the same page.

Congratulations. You got rickrolled by an architecture doctrine.

To uninstall: `/plugin uninstall jfmsu@jfmsu`, or delete the skill folder and the lines you
appended to your instructions file. Then `git diff`. Good luck.

</details>
