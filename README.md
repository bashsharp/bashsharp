# Bash#

**dhnt bashy: your tools, apps and team, the same in every AI assistant.**
Public beta. No POSIX certification claim is made. Start at [dhnt.io](https://dhnt.io/); the whole stack is one clone at [dhnt/bashy](https://github.com/dhnt/bashy).

**This repository: the language that skills and shaped changes are written in.**

| Layer | What it is |
|---|---|
| **[bash](https://github.com/qiangli/bash)** | Everything works the same on every computer you own. It is a pure-Go GNU Bash 5.3 with the POSIX utilities in one binary for Windows, macOS and Linux, 86/86 on Bash's own test suite. |
| **[Bash#](https://github.com/bashsharp/bashsharp)** | A recipe your assistant can both read and run. It is Bash plus typed Go, fenced Python, TypeScript, Rust and others, with contracts that check a model's output, so one file is both script and skill. |
| **[bashy](https://github.com/qiangli/bashy)** | What you install: every assistant you use gets the same tools and apps, and when something doesn't fit you ask for a change, only your version changes, and undo is one step. bashy's own commands take `--json` and `--dry-run`, every command is also an MCP tool, and `weave` runs agents from several vendors on one repo, each in its own git workspace. |
| **[outpost](https://github.com/qiangli/outpost)** | Connects your computers and the people you work with, while your apps and files stay on your machines. It is a peer link between your hosts for shared apps, pooled local models and agents that message each other. |
| **[dhnt](https://github.com/dhnt/dhnt)** | The few words you and your assistants share: yes, no, a name, a value. Behind them are 62 fixed sentences, one command per situation, that any vendor's agent can use. |

**Get started.** Tell your assistant: "Set up bashy from dhnt.io." Then ask it for what you want changed.

Or install it yourself, then preview a script with `bashy --dry-run script.sh` or point two agents at one repo with `bashy weave`:

```sh
curl -fsSL https://dhnt.io/install.sh | sh                        # macOS / Linux
& ([scriptblock]::Create((irm https://dhnt.io/install.ps1)))      # Windows PowerShell
```

## The language

**Bash#** ("bash sharp") is a programming language for agents: *the bash you
already know, Go where you need types, any fenced language where you need a
library, and `agentic` where you need a model — with contracts so a model's
output is judged, never trusted.*

It runs inside [bashy](https://github.com/qiangli/bashy), a pure-Go Bash 5.3
for Linux, macOS and Windows. This repo is the language: its definition, its
front door (`front/`, `transpile/`, `cmd/bashsharp`), its design decisions,
and the status pages that say exactly what is measured. The engine that parses
and runs it lives in [qiangli/bash](https://github.com/qiangli/bash); the tests
that decide every claim live in
[bashsharp/bashsharp-tests](https://github.com/bashsharp/bashsharp-tests).

Build and test this repository independently using the
[standalone DAG and Dockerfile](docs/standalone-build.md).

> **Alpha.** Syntax may change before 1.0. The way to change it is a two-page
> RFC (see [ROADMAP.md](ROADMAP.md)); the way to help is the conformance suite,
> which is red on purpose where the language is not finished.

## Bash# is how shapes are written

**Software shaping lets anyone tell an agent, in plain words, how a running tool should work, and get their own verified, reversible version, while everyone else keeps theirs.** See [software shaping](https://github.com/qiangli/bashy/blob/main/docs/software-shaping.md). In bashy's pitch (one system, one language, one app, one agent: [bashy is all you need](https://github.com/qiangli/bashy#bashy)), Bash# is the one language, and the language shapes are written in:

- One file is both script and skill, so the agent's instructions and the
  automation never drift. The skill text rides in the script as a `~~~skill`
  fence ([tour, chapter 8](https://github.com/bashsharp/tour/tree/main/08-text-fences)).
  This is a property of the file format; no measured claim about how well
  agents follow a skill is made ([docs/claims.md](docs/claims.md)).
- Contracts (`@require` / `@ensure` / `@guard`) and `agentic {}` blocks mean a
  model's output is judged by ordinary commands, never trusted.
- A Bash# skill-script plus its JSON config hook (bashy's
  `examples/collab-save/collab-save.bsh` + `collab-save.json`) is itself
  shapeable: small `bashy shape … --json` verbs composed by a short script.
  Rod, not fish.
- The base is a pure-Go Bash 5.3 that runs the same on Linux, macOS and
  Windows, so a check means the same everywhere.

## Ten minutes

Install bashy (one static binary; [releases](https://github.com/qiangli/bashy/releases/latest)),
then take the tour — 39 small programs, each with its transcript, and one
script that runs them all on your machine. It also comes as a procedure your
coding agent can drive.

Deciding whether to use it at all: [docs/why-bashsharp.md](docs/why-bashsharp.md).

**→ [bashsharp/tour](https://github.com/bashsharp/tour)**

The shortest possible version:

```bash
@guard(effects: "read")
@require('test -n "$1"')
@ensure('test "$1" != lie')
agentic function summarize() { ... }

agentic {
    summarize ok        # 0
    summarize ""        # 3 — precondition failed; the body never ran
    summarize lie       # 3 — the body said fine; the postcondition disagreed
    summarize yield     # 6 — "I need input": a yield, not a made-up answer
}
```

The interpreter never calls a model. `agentic` marks the one place a program
may hand work to one; it can only be *called* from inside an explicit
`agentic { }` scope; the contracts around it are ordinary shell commands, run
deterministically; and status 6 is a defined *yield* that reaches whoever ran
the script.

## What it is, in five clauses

Each clause names its gate; the numbers are in [docs/claims.md](docs/claims.md).

1. **Base — GNU Bash 5.3, a strict superset.** Every Bash 5.3 program is a
   Bash# program with the same meaning; with the flag off the dialect does not
   exist. *Gate: Bash's own 86-fixture suite in the sealed container, dialect off 86/86 and dialect on 86/86 (2026-11-10).*
2. **Standard — POSIX.1-2016.** Through the same engine and the pure-Go
   [coreutils](https://github.com/qiangli/coreutils); under `--posix` the
   dialect is inert. *Gate: the licensed VSC shell arm, yash's POSIX suite.*
3. **Typed core — Go 1.27, mixed.** Go declarations, typed functions, calls
   written as words, imports, control flow inside bodies; whole Go programs
   (generics and all) via `--source=go`; every construct lowers to ordinary
   Go. *Gate: the upstream Go 1.27.1 test corpus, the Go Tour, Go by Example.*
4. **Polyglot — fenced islands.** `~~~python`, `~~~typescript`, `~~~rust`,
   `~~~c`/`~~~cpp`, `~~~csharp`, `~~~go`, `~~~bash`/`~~~sh` and
   `~~~powershell` blocks become ordinary
   callables with typed values crossing the boundary. A fence never
   resolves its tool from `PATH`: under bashy each island's toolchain is
   provisioned — pinned, checksum-verified, cached — so the same program
   means the same thing on every machine; `BASHPP_*` names a program
   explicitly. *Gate: the polyglot suites; the tour's stripped-PATH leg.*
5. **Agentic — the reserved word.** `agentic` is the language's `unsafe`; the
   `@require`/`@ensure`/`@guard` contracts, decorators and advice are its
   deterministic guards. No other construct uses the word. *Gate: the
   agentic, decorator and contract suites.*

And a sixth thing that is not a clause but what shell people ask for first —
the **Sharp** tier: decorators (`@name(args)`, a function taking `c *Call`),
keyword and default arguments, exhaustive enums, deep `readonly`, and a
null-safety **check** (`bashy check`). Admitted only when it lowers to plain
Go and collides with nothing bash already accepts.

## Vocabulary and syntax

Bash# does not define its own vocabulary. [dhnt-lang](https://github.com/dhnt/dhnt)
defines vocabulary and canonical word formation; Bash# owns the executable
grammar and syntax — tokens, quoting, operators, declarations, reserved
forms. The dhnt rules relate a conventional spelling to a canonical word
(`ls` to `liso`, `bash` to `basohe`), and such rule-derived alternative
spellings never change how Bash# parses source or which command runs:
there are no executable aliases. The boundary, from the dhnt side:
[canonical words and rule-derived alternative
spellings](https://github.com/dhnt/dhnt/blob/master/dhnt.md#canonical-words-and-rule-derived-alternative-spellings).
The agent-facing view is [Familiar
spelling](docs/bashsharp-for-agents.md#familiar-spelling).

## Grammar

**The Bash# grammar is normative.** The production parser (`syntax/` in [qiangli/bash](https://github.com/qiangli/bash)) must
conform to it; where the parser and the grammar disagree, the parser is wrong
(operator decision, 2026-10-19).

| piece | role |
|---|---|
| [Combined grammar](https://github.com/bashsharp/bashsharp-tests/tree/main/tools/grammar-oracle/grammar/bashsharp) (`BashSharpLexer.g4`, `BashSharpParser.g4`) | the normative Bash 5.3 + Bash# + Go grammar |
| [Bash# delta](https://github.com/qiangli/bash/blob/main/grammar/delta.ebnf) (executable twin `delta.gbnf`) | the productions Bash# adds to Bash 5.3 |
| [Go delta](docs/go-delta.md) (this repo) | where Bash# differs from Go |
| [Oracle contract](https://github.com/bashsharp/bashsharp-tests/blob/main/docs/grammar-oracle/CONTRACT.md) | how the parser is checked against the grammar |
| [Production parser](https://github.com/qiangli/bash/tree/main/syntax) | the implementation, which conforms to the grammar |

dhnt-lang defines the words; this grammar defines the syntax and grammar of
dhnt-lang and Bash# (see [Vocabulary and syntax](#vocabulary-and-syntax) above).

## Using it

- `bashy --bashsharp file.bsh` (or `#!/usr/bin/env -S bashy --bashsharp`); a
  `.bsh` extension turns it on by itself. `--no-bashsharp` and `--posix` turn
  it off.
- `bashy --bashsharp --source=go program.go` runs a whole Go program.
- `bashy transpile --bashsharp file.bsh -o file.go` lowers a file to Go.
- `bashy check --bashsharp file.bsh` runs the static checks (null safety).
- `bashsharp` (this repo's `cmd/bashsharp`) is the same front door over the
  engine alone — what the conformance harness measures.

Add `--standalone` to either transpile front door to write a `go.mod` beside
the `-o` output. The module pins the forked shell runtime used by generated Go,
so `go build -mod=mod .` works without a sibling checkout; it requires Go 1.27
or newer. Standalone mode requires `-o` and refuses an existing `go.mod`
unless `--force` is also given. See [docs/transpile.md](docs/transpile.md).

Every extension runs as Bash# in bashy — `.sh`, `.bash`, `.bpp`, `.bsh`; the
name never gates the content. `.bsh` is the official one; `.bpp` is an
accepted alias (the middle rung of bash → bash++ → bash#), as are the
Bash++-era flag and variable (`--bashpp`, `BASHY_BASHPP`) — aliases, not
deprecations: they resolve identically, print nothing and have no expiry;
only the Bash# spellings are promoted. The language was called Bash++
until 2026-09-18: [rail5/bashpp](https://github.com/rail5/bashpp) has that
name, and had it first — [docs/naming-collision.md](docs/naming-collision.md).

## What's here

| path | what |
|---|---|
| [docs/why-bashsharp.md](docs/why-bashsharp.md) | why Bash#, and for what — the page to hand to whoever has to approve it: four properties, ranked use cases, deployment shapes, honest comparisons, what is planned |
| [docs/why-go.md](docs/why-go.md) | why Go is the host syntax and not C/C++, C#, Rust, Python, Java or TypeScript |
| [docs/claims.md](docs/claims.md) | every number and its corpus; what is not claimed |
| [ROADMAP.md](ROADMAP.md) | the five clauses by stage, the open design calls, the RFC process |
| [docs/go-corpus-state-2026-10-05.md](docs/go-corpus-state-2026-10-05.md) · [docs/go-corpus-targets.md](docs/go-corpus-targets.md) | the latest full Go corpus, exact results and historical applicability catalog |
| [docs/interpreted-performance-v1.md](docs/interpreted-performance-v1.md) | v1.0 interpreted performance measurements, correctness evidence and compiled workaround |
| [docs/bashpp-posix-superset-syntax.md](docs/bashpp-posix-superset-syntax.md) | the syntax contract: which shapes are admitted and why they are safe (the collision map) |
| [docs/bashsharp-ergonomics-tier.md](docs/bashsharp-ergonomics-tier.md) · [docs/bashpp-decorators-and-advice.md](docs/bashpp-decorators-and-advice.md) | the Sharp tier and decorators/advice |
| [docs/bashpp-agentic-mvp-plan.md](docs/bashpp-agentic-mvp-plan.md) | the `agentic` contract |
| [docs/transpile.md](docs/transpile.md) | generated Go, source maps and standalone module output |
| `front/` · `transpile/` · `cmd/bashsharp/` | the dialect selector, the Go-source interface, the lowering entry point, the binary |

Design notes under `docs/` keep their original file names (many say `bashpp`)
and their engineering register — they are the decisions of record, not
tutorials. Start with the tour.

## Companions

All pure Go, one identical toolset on Linux, macOS and Windows:

- [qiangli/bashy](https://github.com/qiangli/bashy) — the shell you install; Bash# is what `bashy --bashsharp` speaks.
- [qiangli/bash](https://github.com/qiangli/bash) — the Bash 5.3 engine (a fork of [mvdan/sh](https://github.com/mvdan/sh)) with the pinned coreutils userland.
- [qiangli/coreutils](https://github.com/qiangli/coreutils) — the POSIX-required and GNU coreutils applets.
- [qiangli/yoke](https://github.com/qiangli/yoke) — the agentic userland (`git`, `jq`, `tar`, the fleet/kb/meet hub, managed toolchains).
- [bashsharp/bashsharp-tests](https://github.com/bashsharp/bashsharp-tests) — the conformance gate.
- [bashsharp/tour](https://github.com/bashsharp/tour) — getting started.

## License

BSD-3-Clause, the same as the engine (derived from `mvdan.cc/sh`). See [NOTICE](NOTICE).
