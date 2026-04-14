# Gear Changeover SOP Suite

A complete documentation suite for a ring and pinion gear production line changeover procedure. This is a portfolio project demonstrating manufacturing SOP writing, document control conventions, and multi-document consistency across a controlled document set.

All scenarios, personnel, part numbers, and equipment references are fictional but grounded in real ring and pinion gear manufacturing context.

---

## Documents

| File | Document number | Description |
|---|---|---|
| `SOP-MFG-047-gear-changeover.pdf` | SOP-MFG-047 Rev C | Main changeover procedure — 25 steps across 6 phases |
| `FORM-MFG-047A-pretask-checklist.pdf` | FORM-MFG-047A Rev C | Pre-task safety checklist — operator and supervisor sign-off |
| `SOP-MFG-047-step-sequence.pdf` | SOP-MFG-047 Visual Ref Rev C | Color-coded step sequence reference card |
| `SOP-MFG-047-revision-history.pdf` | — | Document control log — three revisions with full approval signatures |

---

## What this covers

The SOP governs changeovers on ring and pinion gear manufacturing lines (RP-Line-1 through RP-Line-4) when switching between part numbers. The procedure spans six phases:

1. Prepare and stage — job packet retrieval, material staging, pre-task checklist
2. Lockout / tagout — LOTO application per EHS-LOTO-012
3. Remove outgoing tooling — hob, arbor, fixture, lapping cam and cradle
4. Install incoming tooling — fixture, arbor, hob, lapping setup, cutting fluid
5. Restore and verify — LOTO removal, dry cycle, first production part
6. First-article inspection and production release — CMM/gauge verification, traveler sign-off

---

## Document control conventions used

- Consistent document numbering (SOP-MFG-047, FORM-MFG-047A)
- Revision tracking across all documents (Rev A → B → C)
- Cross-references between SOP, form, and related procedures
- Controlled document notice on all files
- Author / reviewer / approver signature blocks on all revisions
- Scheduled review date and records retention note

---

## Manufacturing context

The procedure is written for ring and pinion gear manufacturing and references domain-specific equipment, processes, and terminology including:

- Hobbing machines, hob arbors, and collet assemblies
- Lapping machines with cam and cradle setups
- Hob runout measurement (dial indicator, 0.0005" tolerance)
- Cutting fluid concentration verification (refractometer)
- First-article inspection with CMM or gauge verification
- Downtime reason codes aligned with the ShiftLog CLI project

---

## Related portfolio projects

This SOP suite is part of a broader manufacturing documentation portfolio:

- [ShiftLog CLI](https://github.com/bushmage/shiftlog-cli) — Node.js CLI tool for shift handoff reporting on ring and pinion gear lines, with CLI reference, operator guide, and IT deployment SOP
- [MedNotate CLI](https://github.com/bushmage/mednotate) — Node.js CLI tool for parsing clinical notes, with CLI reference and user guide

---

## About this project

This suite was written to demonstrate SOP authoring, document control discipline, and manufacturing domain fluency as part of a technical writing portfolio. The documents are formatted to reflect real plant-floor quality management system conventions.
