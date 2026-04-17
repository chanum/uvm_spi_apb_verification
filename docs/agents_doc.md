# SPI Verification — Agentic Pipeline

## Overview

This project ships three Claude Code sub-agents that automate the path from a design
specification to a compilable UVM testbench skeleton. The agents run sequentially:
each one consumes the output of the previous and writes a new artifact to `docs/` or
`tb/`. A shared **doc-gen** skill enforces consistent Markdown formatting and Mermaid
diagrams across all generated documents.

The pipeline covers: specification analysis → verification planning → SystemVerilog
boilerplate generation. Engineers fill in protocol-specific logic after generation.

---

## Block Diagram

```mermaid
graph LR
    SPEC["📄 doc/spec/spi.doc\n(design spec)"]
    RAL["📄 verif/ral/spi_reg_pkg.sv\n(UVM RAL)"]
    A1["🤖 spec2vtp\nAgent"]
    VTP["📄 docs/vtp.md\n(Verification Test Plan)"]
    A2["🤖 dv-planning\nAgent"]
    DVP["📄 docs/dv-planning.md\n(DV Implementation Plan)"]
    A3["🤖 uvm-generator\nAgent"]
    TB["📁 tb/\n(SV boilerplate + Makefile)"]
    SKILL["⚙️ doc-gen\nskill"]

    SPEC --> A1
    RAL  --> A1
    A1   --> VTP
    VTP  --> A2
    A2   --> DVP
    DVP  --> A3
    VTP  --> A3
    A3   --> TB

    SKILL -. "formatting rules" .-> A1
    SKILL -. "formatting rules" .-> A2
    SKILL -. "formatting rules" .-> A3
```

---

## Interfaces

| Agent / Skill | Type | Model | Tools | Input(s) | Output |
| --- | --- | --- | --- | --- | --- |
| **spec2vtp** | Sub-agent | sonnet | Read, Write, Glob | spec file + optional RAL `.sv` | `docs/vtp.md` |
| **dv-planning** | Sub-agent | sonnet | Read, Write, Glob | `docs/vtp.md` | `docs/dv-planning.md` |
| **uvm-generator** | Sub-agent | sonnet | Read, Write, Glob | `docs/dv-planning.md` + `docs/vtp.md` | `tb/**/*.sv`, `tb/Makefile` |
| **doc-gen** | Skill | (inherits) | — | caller context | Formatting rules injected into agent prompt |

---

## Clocks & Resets

_N/A — this is a documentation pipeline, not an RTL block. No clock or reset signals apply._

---

## Register Map

_N/A — no registers. Refer to `docs/vtp.md` Section 5 for the SPI register map produced by spec2vtp._

---

## Architecture / Internal Structure

Each agent is defined as a Markdown file under `.claude/agents/` with a YAML frontmatter
header that Claude Code reads to configure the agent before execution.

```plantuml
@startuml
package ".claude/agents/" {
  class spec2vtp {
    model: sonnet
    tools: Read, Write, Glob
    skills: doc-gen
    --
    + Step 1: Read vtp_template.md
    + Step 2: Read spec + RAL
    + Step 3: Derive test cases
    + Step 4: Define coverage model
    + Step 5: Write docs/vtp.md
  }
  class dv_planning {
    model: sonnet
    tools: Read, Write, Glob
    skills: doc-gen
    --
    + Step 1: Load UVM guidelines
    + Step 2: Read docs/vtp.md
    + Step 3: Build phased plan
    + Step 4: Write docs/dv-planning.md
  }
  class uvm_generator {
    model: sonnet
    tools: Read, Write, Glob
    skills: doc-gen
    --
    + Step 1: Load UVM guidelines
    + Step 2: Read dv-planning.md + vtp.md
    + Step 3: Read RAL if present
    + Step 4: Generate tb/ files
    + Step 5: Write Makefile + README
  }
}
package ".claude/skills/" {
  class doc_gen {
    Mermaid diagrams
    Markdown tables
    Dad joke (mandatory)
  }
}
spec2vtp    ..> doc_gen : uses
dv_planning ..> doc_gen : uses
uvm_generator ..> doc_gen : uses
spec2vtp --> dv_planning : produces docs/vtp.md
dv_planning --> uvm_generator : produces docs/dv-planning.md
@enduml
```

The **doc-gen** skill is declared in each agent's frontmatter (`skills: doc-gen`) and
is injected into the agent's system prompt automatically by the harness.

---

## Key Behaviors

### 1. spec2vtp — Specification to VTP

Reads the design spec and the RAL package, then produces a complete Verification Test
Plan following `doc/guidelines/vtp_template.md`. The RAL is the authoritative source
for register names, offsets, field access types, and reset values. If the spec is
ambiguous, the agent adds an Open Item in VTP Section 12 and writes `TBD` in the
affected cell — it never invents values.

**Outputs in `docs/vtp.md`:**
- DUT overview, interface table, clock/reset summary
- Register map (from RAL or spec)
- 25 test cases (TC_001–TC_025) with priority, type, and coverage bin targets
- 8 covergroups with coverpoints and cross-coverage
- SVA assertion list
- Sign-off criteria and open items

### 2. dv-planning — VTP to Implementation Plan

Reads the VTP and the UVM guidelines, then produces a phased implementation roadmap.
Every P0 test case maps to at least one task in Phase 3. Every covergroup maps to
Section 6. If the guidelines file is not found, the agent proceeds with UVM 1.2
defaults and records the gap as an Open Item.

**Outputs in `docs/dv-planning.md`:**
- Component list table (one row per UVM class)
- Full `tb/` directory tree
- 8 implementation phases with gate criteria and effort estimates
- Gantt timeline (Mermaid)
- Test-to-sequence mapping table
- Coverage implementation map

### 3. uvm-generator — Plan to SV Skeleton

Reads both the DV plan and the VTP, then generates every `.sv` / `.svh` file listed
in the plan. Signal names are taken verbatim from VTP Section 3 — no renaming.
RAL class names are taken verbatim from the RAL package. The output compiles and
elaborates cleanly; protocol-specific drive and observe logic is left as `// TODO` stubs.

**Outputs in `tb/`:**
- `pkg/<block>_pkg.sv` — package aggregator with correct include order
- `if/<block>_<iface>_if.sv` — interfaces with clocking blocks and modports
- `env/<block>_config.sv`, `env/<block>_env.sv`, `env/<block>_scoreboard.sv`, `env/<block>_coverage.sv`
- `agent/<block>_<iface>_{seq_item,sequencer,driver,monitor,agent}.svh`
- `seq/<block>_base_seq.sv` + one directed sequence per VTP test case
- `tests/<block>_base_test.sv` + one test class per VTP test case
- `top/tb_top.sv`
- `Makefile` with `compile`, `run TEST=<name>`, `regress`, `clean` targets
- `README.md` with compile/run instructions

### 4. doc-gen — Shared Formatting Skill

Not invoked directly by the user. Injected into each agent's context via the
`skills: doc-gen` frontmatter key. Enforces:
- Mermaid block diagrams, sequence diagrams, and state machines
- Fixed-column Markdown tables
- A mandatory dad joke at the end of every generated document

---

## Usage Example

### Full pipeline — from scratch

```bash
# Step 1 — Generate the VTP from spec + RAL
# In Claude Code chat, type:
spec2vtp doc/spec/spi.doc verif/ral/spi_reg_pkg.sv

# Step 2 — Generate the DV implementation plan from the VTP
dv-planning docs/vtp.md

# Step 3 — Generate the UVM testbench skeleton
uvm-generator
```

### Run only one agent

```bash
# Re-generate VTP with a custom output path
spec2vtp doc/spec/spi.doc --out docs/vtp/spi_vtp_v2.md

# Re-generate DV plan from an alternate VTP
dv-planning docs/vtp/spi_vtp_v2.md

# Generate TB from existing plan (no arguments needed — reads docs/dv-planning.md)
uvm-generator
```

### Compile the generated testbench (ModelSim/Questasim)

```bash
cd tb
make compile
make run TEST=spi_reset_test
make regress
```

### Agent frontmatter reference

Each agent file (`.claude/agents/<name>.md`) starts with:

```yaml
---
name: spec2vtp
description: >
  One-line description shown to Claude when selecting which agent to use.
model: sonnet          # sonnet | opus | haiku | inherit
tools: Read, Write, Glob
skills: doc-gen
---
```

| Field | Purpose | Valid values |
| --- | --- | --- |
| `name` | Agent identifier | Lowercase, hyphen-separated |
| `description` | Used by Claude to decide when to invoke this agent | Free text |
| `model` | Which Claude model the agent runs on | `sonnet`, `opus`, `haiku`, `inherit` |
| `tools` | Whitelist of tools available to the agent | Comma-separated tool names |
| `skills` | Skills injected into the agent's system prompt | Comma-separated skill names |

---

## Known Limitations / Open Items

| ID | Description | Impact |
| --- | --- | --- |
| 001 | `uvm-generator` produces stub drivers with empty `drive_item()` tasks — engineers must implement protocol timing manually | Medium — TB elaborates but does not exercise the DUT until stubs are filled |
| 002 | `spec2vtp` reads binary `.doc` files only if the simulator can render them as text; if the file is truly binary and unreadable, the agent reconstructs from RTL | Low — noted as Open Item 001 in `docs/vtp.md` |
| 003 | Agents have no retry or diff logic — re-running an agent overwrites the previous output unconditionally | Low — use git to checkpoint before re-running |
| 004 | `dv-planning` effort estimates are rough (days, not hours) and marked `[TBD]` when insufficient data is available | Low — estimates require manual refinement |
| 005 | The pipeline has no automated gate check between steps — the user is responsible for verifying each output before invoking the next agent | Medium — running `uvm-generator` on a partial VTP will produce incomplete code |

---

## 🃏 The Mandatory Dad Joke

> The DV lead asked the uvm-generator to write a scoreboard.
>
> It delivered perfectly — but the **check_phase** reported zero mismatches.
>
> Turns out it had never seen a **failing test**. Just like its author.

_— Automatically appended by doc-gen skill. You're welcome._
