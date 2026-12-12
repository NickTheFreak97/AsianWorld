# MIL-STD-498 templates

LaTeX templates for the eight data items chosen for the project, and one filled example of each.

| File | Data item | DID |
|---|---|---|
| `SDP.tex` | Software Development Plan | DI-IPSC-81427 |
| `OCD.tex` | Operational Concept Description | DI-IPSC-81430 |
| `SRS.tex` | Software Requirements Specification | DI-IPSC-81433 |
| `SDD.tex` | Software Design Description (with IDD and DBDD merged in) | DI-IPSC-81435 |
| `STP.tex` | Software Test Plan | DI-IPSC-81438 |
| `STD.tex` | Software Test Description | DI-IPSC-81439 |
| `STR.tex` | Software Test Report | DI-IPSC-81440 |
| `SVD.tex` | Software Version Description | DI-IPSC-81442 |

- `common/mil498.sty`: page layout, title page, header and footer, record of changes, requirement lists, use case and decision records, test procedures.
- `common/mil498uml.sty`: TikZ styles for UML use case, activity, state, class, component, package and deployment diagrams. Sequence diagrams use `pgf-umlsd`, schedules `pgfgantt`.
- `examples/`: the same eight documents filled in for **LabLend**, a fictional equipment-loan service. They show the form; their text is not meant to be reused.

## Build

```bash
latexmk -pdf SRS.tex
```

Run it from `templates/` or `templates/examples/`. Each document finds `common/` through `\input@path`, so no `TEXINPUTS` setting is needed.

Templates load the package with `[guidance]`, which shows two kinds of notes:

- **DID** (grey): what the Data Item Description asks for in that paragraph.
- **Convention** (blue): a project choice on top of the DID, such as where each UML diagram goes.

Remove `[guidance]` to hide both. Red `[...]` placeholders mark text still to write.

## Sources

- Paragraph numbers and titles follow the DIDs. The SDP was checked against the scanned DoD form of 5 December 1994; the other seven against the text in the Perl distribution `Docs-US_DOD-STD2167A` on metacpan.
- Use cases follow the fully dressed format of A. Cockburn, *Writing Effective Use Cases* (2001).
- Design decision records follow M. Nygard, *Documenting Architecture Decisions* (2011, CC0), with the "alternatives considered" section of Google design docs (M. Ubl, *Design Docs at Google*).
- The test planning grid follows the Attribute–Component–Capability method of J. Whittaker, J. Arbon and J. Carollo, *How Google Tests Software* (2012).
- Change lists in the SVD follow Keep a Changelog 1.1.0 (MIT).

Only section structures were borrowed from these sources; no text was copied.
