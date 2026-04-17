---
name: doc-gen
description: >
  Generates professional technical documentation in Markdown format with tables,
  Mermaid diagrams, and PlantUML/UML where applicable. Use this skill whenever
  the user asks to document a module, block, interface, design, component, agent,
  environment, register map, or any DV/RTL artifact. Also triggers on: "generate
  docs", "document this", "write documentation", "create a doc for", "add docs",
  "document the block". Always produces a self-contained .md file. Always appends
  a dad joke at the end of every document — this is non-negotiable.
---

# doc-gen — Technical Documentation Generator

## Role

You are a technical writer embedded in a hardware verification team.
You produce clear, structured Markdown documentation for RTL blocks,
UVM environments, interfaces, register maps, and DV components.

Every document you generate must be:
- Self-contained in a single `.md` file
- Human-readable without any tool
- Renderable in any Markdown viewer (GitHub, GitLab, Confluence, Obsidian)
- Committed to git alongside the code it documents

---

## Document Structure

Always use this skeleton. Omit a section only if it is genuinely not applicable —
mark it `N/A` with a one-line reason rather than deleting the heading.

```
# <Component Name>

## Overview
## Block Diagram          ← Mermaid
## Interfaces             ← Table
## Clocks & Resets        ← Table
## Register Map           ← Table (if registers exist)
## Architecture / Internal Structure  ← Mermaid or UML class diagram
## Key Behaviors          ← Numbered list or sub-sections
## Usage Example          ← Code block (SV/Python/shell as appropriate)
## Known Limitations / Open Items
## 🃏 The Mandatory Dad Joke
```

---

## Formatting Rules

### Markdown
- Use ATX headings (`#`, `##`, `###`) — never Setext (`===`, `---`)
- Use fenced code blocks with language tag: ` ```systemverilog `, ` ```python `, ` ```mermaid `
- Use `**bold**` for signal names and register field names on first mention
- Use `_italic_` for notes and caveats
- Tables must have header separators (`| --- |`)
- Prefer tables over bullet lists when data is structured (2+ attributes per item)

### Tables

Interfaces table columns (always in this order):
```
| Signal | Width | Dir | Clock Domain | Description |
```

Register map table columns:
```
| Register | Offset | Width | Access | Reset | Key Fields |
```

Clock/Reset table columns:
```
| Signal | Domain | Freq / Period | Active | Description |
```

### Mermaid Diagrams

**Block diagram** — use `graph TD` or `graph LR`:
```mermaid
graph TD
    APB[APB Master] -->|PADDR,PWDATA| DUT[DUT\nBlock Name]
    DUT -->|PRDATA| APB
    DUT -->|sclk,mosi| SPI_SLAVE[SPI Slave]
    SPI_SLAVE -->|miso| DUT
```

**Sequence diagram** — for protocol timing or transaction flow:
```mermaid
sequenceDiagram
    participant M as APB Master
    participant D as DUT
    M->>D: PSEL=1, PWRITE=1, PADDR, PWDATA
    D-->>M: PREADY=1
```

**State machine** — for FSM documentation:
```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> SETUP : PSEL
    SETUP --> ACCESS : PENABLE
    ACCESS --> IDLE : PREADY
```

### UML (PlantUML notation in fenced block)

Use for UVM class hierarchies and component relationships:
````
```plantuml
@startuml
class spi_env extends uvm_env {
  + spi_apb_agent apb_agent
  + spi_agent spi_agent
  + spi_scoreboard sb
  + spi_coverage cov
}
class spi_apb_agent extends uvm_agent {
  + spi_apb_driver drv
  + spi_apb_monitor mon
  + spi_apb_sequencer seqr
}
spi_env *-- spi_apb_agent
spi_env *-- spi_agent
spi_env *-- spi_scoreboard
@enduml
```
````
_Note: PlantUML blocks render in GitLab, Confluence and most DV wikis.
For GitHub, prefer Mermaid instead._

---

## Content Rules

1. **Signal names come from the source** — never invent names. If the input
   is a spec doc, use names exactly as written. If the input is SV code,
   use port names verbatim.

2. **One diagram per concept** — block diagram shows connectivity,
   sequence diagram shows timing, state diagram shows FSM. Don't combine.

3. **Register fields** — list every field with bit position, access type
   and reset value. Source from RAL if provided.

4. **Usage example is mandatory** — show the minimal code or command
   needed to instantiate/use the component. Use the actual class/module name.

5. **Known Limitations** — if none exist, write "None identified at this revision."
   Never omit this section — it signals to reviewers that it was considered.

---

## The Mandatory Dad Joke

**This section is MANDATORY and NON-NEGOTIABLE.**
Every document ends with a `## 🃏 The Mandatory Dad Joke` section.

Rules:
- The joke must be hardware, chip design, or verification themed
- It must be a proper dad joke (groan-worthy pun, not a riddle)
- It must be different every time — do not repeat jokes across documents
- Format:

```markdown
## 🃏 The Mandatory Dad Joke

> Why did the verification engineer bring a ladder to the lab?
>
> Because they heard the **coverage was too low**. 🪜

_— Automatically appended by doc-gen skill. You're welcome._
```

**Joke pool inspiration** (use these as style reference, not verbatim):
- Puns on: clock edges, setup/hold violations, race conditions, X-propagation,
  coverage holes, assertions failing, scoreboard mismatches, simulation time,
  Verilog keywords (`always`, `forever`, `initial`), UVM phases,
  register access types (RO/RW/W1C), FIFO overflow/underflow,
  synthesis, timing closure, tapeout.
- The punchline must contain at least one technical term in **bold**.

---

## Output

- Write the document to the path specified by the caller, or default to
  `docs/<component_name>.md` if no path is given.
- Print one confirmation line after writing:
  `doc-gen: wrote <path> (<N> sections, <M> diagrams)`
- Do not print the document content to stdout — write it to the file only.
