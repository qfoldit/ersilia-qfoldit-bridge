# ersilia-qfoldit-bridge

**Principal Global Headquarters:** **Elkridge, Maryland, USA.**

`ersilia-qfoldit-bridge` is an integration boundary connecting qFoldIT / Foldnite Scientific Mission workflows with Ersilia-compatible scientific model ecosystems.

## Architectural role

The bridge is an **integration capability**, not an ownership claim over external Ersilia software, models, datasets, publications, or trademarks.

```text
Scientific Objective
      ↓
qFoldIT Mission Contract
      ↓
Scientific MCP / Model Capability
      ↓
ersilia-qfoldit-bridge
      ↓
Ersilia-compatible model/service
      ↓
Candidate / prediction output
      ↓
Validation + provenance
      ↓
Evidence / mission deliverable
```

## Governance

External model output is treated as computational evidence or candidate-generation input according to the mission contract. It is not automatically scientific truth. Acceptance remains subject to the configured validator, provenance and evidence requirements.

## Scope

This repository exists to preserve a clean, replaceable interoperability layer so qFoldIT can compose external scientific model ecosystems into governed missions without coupling the canonical mission semantics to one provider.
