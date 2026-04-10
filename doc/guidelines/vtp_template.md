# Verification Test Plan (VTP) — Template
<!-- 
INSTRUCTIONS FOR AGENT:
Fill every section marked with [FILL] based on the provided spec document.
Leave section headers intact. Mark [N/A] only if truly not applicable.
Do NOT add sections. Do NOT remove sections.
-->

---

## 1. Document Header

| Field            | Value                        |
|------------------|------------------------------|
| DUT Name         | [FILL]                       |
| DUT Version      | [FILL]                       |
| Spec Reference   | [FILL — filename or doc ID]  |
| VTP Version      | 1.0                          |
| Author           | spec-analyzer agent          |
| Date             | [FILL]                       |
| Status           | DRAFT                        |

---

## 2. DUT Overview

<!-- 2-4 sentences. What does this block do, what bus protocol, key features. -->

[FILL]

---

## 3. Interfaces

<!-- One row per physical interface. -->

| Interface Name | Direction  | Protocol  | Width | Description           |
|----------------|------------|-----------|-------|-----------------------|
| [FILL]         | Input/Output | [FILL]  | [N]   | [FILL]                |

---

## 4. Clock & Reset Summary

| Signal     | Domain | Frequency / Period | Active Edge / Level | Description          |
|------------|--------|--------------------|---------------------|----------------------|
| [FILL]     | [FILL] | [FILL]             | [FILL]              | [FILL]               |

---

## 5. Register Map Summary

<!-- List registers that must be verified. One row per register. -->

| Register Name | Offset | Width | Access | Reset Value | Key Fields / Description     |
|---------------|--------|-------|--------|-------------|------------------------------|
| [FILL]        | [FILL] | [FILL]| RW/RO  | [FILL]      | [FILL]                       |

---

## 6. Testbench Architecture

### 6.1 Block Diagram (Mermaid)

```mermaid
graph TD
    TEST[uvm_test] --> ENV[top_env]
    ENV --> AGT_A[agent_A\n<interface_A>]
    ENV --> AGT_B[agent_B\n<interface_B>]
    ENV --> SB[scoreboard]
    ENV --> COV[coverage_collector]
    AGT_A --> DRV_A[driver]
    AGT_A --> MON_A[monitor]
    AGT_B --> DRV_B[driver]
    AGT_B --> MON_B[monitor]
    DUT[DUT]
```
<!-- AGENT: replace agent_A / agent_B with real interface names from the spec -->

### 6.2 UVM Component List

| Component              | UVM Base Class      | Role                                      |
|------------------------|---------------------|-------------------------------------------|
| top_test               | uvm_test            | Instantiates env, starts sequences        |
| top_env                | uvm_env             | Top-level environment container           |
| [iface]_agent          | uvm_agent           | Active/passive agent per interface        |
| [iface]_driver         | uvm_driver          | Drives transactions to DUT                |
| [iface]_monitor        | uvm_monitor         | Observes DUT pins, emits transactions     |
| [iface]_sequencer      | uvm_sequencer       | Routes sequences to driver                |
| scoreboard             | uvm_scoreboard      | Checks actual vs expected                 |
| coverage_collector     | uvm_subscriber      | Samples covergroups                       |
| top_config             | uvm_object          | Holds virtual interfaces + knobs          |

---

## 7. Verification Features & Test Cases

<!-- 
Priority: P0=must pass for tapeout, P1=high, P2=medium
Type: DIR=directed, CRV=constrained-random, ERR=error injection
-->

| TC ID   | Feature / Scenario                     | Type | Priority | Pass Criteria                          | Coverage Bin Target         |
|---------|----------------------------------------|------|----------|----------------------------------------|-----------------------------|
| TC_001  | [FILL — e.g. Reset behavior]           | DIR  | P0       | [FILL]                                 | cp_reset                    |
| TC_002  | [FILL — e.g. Basic write transaction]  | DIR  | P0       | [FILL]                                 | cp_write_addr               |
| TC_003  | [FILL — e.g. Basic read transaction]   | DIR  | P0       | [FILL]                                 | cp_read_data                |
| TC_004  | [FILL — e.g. Back-to-back transfers]   | CRV  | P1       | [FILL]                                 | cross_addr_op               |
| TC_005  | [FILL — e.g. Max burst length]         | CRV  | P1       | [FILL]                                 | cp_burst_len                |
| TC_006  | [FILL — e.g. Protocol error injection] | ERR  | P1       | DUT signals error, no hang             | cp_error_response           |
| TC_007  | [FILL — e.g. Simultaneous accesses]    | CRV  | P2       | [FILL]                                 | cross_concurrent            |
| TC_008  | [FILL — corner case from spec]         | DIR  | P2       | [FILL]                                 | [FILL]                      |

---

## 8. Functional Coverage Model

### 8.1 Covergroups Summary

| Covergroup Name     | Sampled In          | Key Coverpoints / Crosses                              |
|---------------------|---------------------|--------------------------------------------------------|
| cg_[iface]_trans    | [iface]_monitor     | cp_op_type, cp_addr_range, cross_op_addr               |
| cg_reset            | top_monitor         | cp_reset_duration, cp_reset_during_xfer                |
| cg_registers        | apb_monitor         | cp_reg_addr, cp_wr_data_corners, cross_addr_access     |
| cg_error_cases      | scoreboard          | cp_error_type, cp_recovery_path                        |

### 8.2 Coverage Goals

| Metric              | Target   | Notes                                    |
|---------------------|----------|------------------------------------------|
| Functional coverage | 90 %     | All covergroups combined                 |
| Statement coverage  | 95 %     | Via simulator code coverage              |
| Branch coverage     | 90 %     |                                          |
| Toggle coverage     | 80 %     | Excluding static configuration pins     |

---

## 9. Assertions (SVA)

| Assertion Name          | Type           | Location        | Description                              |
|-------------------------|----------------|-----------------|------------------------------------------|
| [FILL]                  | concurrent/imm | interface / DUT | [FILL]                                   |

---

## 10. Excluded Scenarios

| Scenario                     | Reason for Exclusion          |
|------------------------------|-------------------------------|
| [FILL if any]                | [FILL]                        |

---

## 11. Sign-off Criteria

- [ ] All P0 test cases pass with zero errors
- [ ] All P1 test cases pass or have documented waivers
- [ ] Functional coverage ≥ 90 %
- [ ] No unresolved critical DRC/lint issues
- [ ] Scoreboard reports zero mismatches on regression
- [ ] Review sign-off from DV Lead

---

## 12. Open Items / Risks

| ID  | Description                        | Owner  | Status  |
|-----|------------------------------------|--------|---------|
| 001 | [FILL — e.g. spec ambiguity on X]  | [FILL] | OPEN    |
