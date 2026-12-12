<!--
# COPYRIGHT NOTICE
# This file is part of the "Universal AI Agentic Skills" project.
# Copyright (c) 2026 MD BABU MIA, PhD <md.babu.mia@mssm.edu>
# All Rights Reserved.
#
# This code is proprietary and confidential.
# Unauthorized copying of this file, via any medium is strictly prohibited.
#
# Provenance: Authenticated by MD BABU MIA
-->



<!-- AUTHOR_SIGNATURE: 9a7f3c2e-MD-BABU-MIA-2026-MSSM-SECURE -->

---
name: 'reaction-draw-chemical-mechanism-figures'
description: 'Draw chemical structures and curved-arrow reaction mechanisms from descriptions, reaction names, images, or papers using reaction-draw, with PNG, SVG, and editable CDXML exports and chemical review.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Reaction Draw Chemical Mechanism Figures

## Overview

Use reaction-draw to translate chemical descriptions, named reactions, sketches, and paper figures into structures and electron-pushing diagrams. Its Python workflow uses an Octet Draw backend to produce raster, vector, and editable chemical drawings from a structured JSON specification. Treat these figures as representations requiring chemical review, especially when a source proposes a mechanism or omits intermediate steps.

## When to Use This Skill

- Draw a curved-arrow mechanism for a specified organic reaction or textbook reaction name.
- Reconstruct a mechanism from a supplied sketch, paper page, or figure legend.
- Prepare consistent chemical figures for teaching, research discussions, or manuscript drafts.
- Revise atom labels, spacing, arrow placement, or stereochemical depictions while retaining editable exports.
- Illustrate enzyme residues, radicals, or metal coordination when the input source defines the relevant chemistry.

## Core Capabilities

1. **Source-grounded interpretation.** Identify species, intermediates, conditions, and electron movements; distinguish explicit source content from inferred steps.
2. **Structured chemical specification.** Encode mapped SMILES, panel transitions, charges, stereochemistry, and atom/bond arrow endpoints in the upstream JSON format.
3. **Automated rendering.** Invoke the bundled layout and drawing scripts to generate coordinated PNG, SVG, and CDXML outputs.
4. **Chemical and visual review.** Combine renderer diagnostics with checks of atom conservation, valence, charge, stereochemistry, and electron flow.
5. **Reproducible revision.** Update the JSON specification and regenerate figures, preserving the source citation and editable chemical representation.

### Workflow

**1. Establish the source and scope.** Read the supplied description or inspect the relevant paper page and legend. For papers, locate terms such as “mechanism,” “proposed,” “Scheme,” and “Figure”; record the exact citation and page or figure identifier. For images, resolve ambiguous bonds, labels, and arrowheads before encoding them. If only a reaction name is given, state the chosen representative substrates and conditions; do not imply they came from an experimental source.

List the elementary steps, participating species, transferred atoms, formal charges, protonation states, and stereochemical assignments. Include catalyst or cofactor regeneration when it belongs to the requested mechanism. Ask for missing information only when it changes the chemistry; label unresolved or inferred steps explicitly.

**2. Locate or install the upstream runtime.** This file supplies workflow guidance; it does not bundle reaction-draw scripts. Inspect the installed version, its `scripts/README.md`, and its dependencies before invocation. If installation is within the task scope, one documented installation route is:

```bash
npx skills add t-0hmura/reaction-draw
```

Use the upstream installation guide for alternatives appropriate to the host. The documented requirements are Python 3.9+, RDKit, and Playwright with Chromium or Google Chrome. From the installed `skills/reaction-draw` directory, verify readiness:

```bash
python scripts/draw_figure.py --check-env
```

Proceed after `ENVIRONMENT OK`; resolve reported missing dependencies in the intended environment. Record the installed release or commit for reproducibility. The repository declares Apache-2.0 and bundles Octet Draw code; review its `LICENSE`, `NOTICE`, and third-party notices before incorporating or redistributing upstream files. Keep upstream code separate from this original guidance; this file's proprietary header does not replace upstream licensing terms.

**3. Build the input specification.** Consult the installed `scripts/README.md` for the exact schema and select a chemically appropriate example from `templates/`. Create a working JSON file with `format: 2`, a figure name, `source`, ordered `panels`, and `reaction_arrows`. Each panel contains species with mapped SMILES and curved arrows referencing atoms or bonds.

- Keep atom map identities consistent across panels and transfers between molecules; distinguish these identifiers from visible atom numbering.
- Represent moving protons as explicit mapped hydrogen atoms. Expand reacting groups rather than hiding arrow endpoints inside abbreviations.
- Use atom references such as `species:map`, bond references such as `species:map-map`, and the documented two-atom destination for a forming bond.
- Set `electrons: 2` for electron-pair arrows and `electrons: 1` for fishhooks. Start arrows at the actual donating bond, lone pair, or radical site.
- Supply source-grounded `expected_stereo` entries for R/S and E/Z assignments. Declare unknown stereocenters as `unspecified` where supported; never invent a configuration to satisfy validation.
- Use dedicated schema fields for radicals, coordination, isotopes, and transition states. Preserve residue identifiers and draw the reacting residue atoms explicitly.

**4. Render to a dedicated output directory.** Resolve all paths before running; the example assumes the upstream skill directory is the current directory and the input has already been prepared:

```bash
python scripts/draw_figure.py /absolute/work/mechanism.json --out /absolute/work/mechanism-output
```

Use a new output directory for each figure or revision that must be retained: the implementation clears its known prior outputs on a rerun. Allow several minutes for rendering and monitor progress until the `RESULT` line. Exit code `0` means automated checks passed, `1` means checks failed, and `2` means invalid input or a pipeline failure.

Read `FIX`, `NEXT`, `AUDIT`, and `STEREO` diagnostics. Correct chemistry in the input, then adjust layout if necessary; do not change molecular identity or protonation merely to improve spacing. Prefer regenerating from JSON to manually patching exports. Bound retries to four drawing invocations per figure and report remaining problems rather than looping indefinitely. Treat the 15-minute outcome as a workflow target, not a measured performance claim; if blocked, report the actual status without claiming success.

**5. Review chemistry and presentation.** Inspect `figure_small.png` or the full PNG against the source, using image viewing when available. If visual inspection is unavailable, report it as pending. Automated checks do not substitute for the following review:

- **Atom mapping and balance:** Trace each transferred atom, conserve elements and isotopes across complete steps, and identify any intentionally omitted spectator or reservoir species.
- **Valence and charge:** Check bond orders, implicit and explicit hydrogens, formal charges, radical counts, and net charge balance, including participating acids, bases, and counterions.
- **Stereochemistry:** Compare input assignments and rendered wedges, hashes, and alkene geometry with the source; verify any claimed inversion or retention without confusing geometry with CIP label changes.
- **Electron flow:** Account for each bond formation, cleavage, and bond-order change with suitable arrows. Verify donor availability, acceptor identity, electron count, and the resulting intermediate.
- **Readability:** Check clipping, overlaps, arrowhead targets, residue labels, panel order, and legibility at the intended publication or presentation size.

Require chemical review before treating the diagram as ready for scientific use. Label an unreviewed output as a draft, and preserve “proposed” or other uncertainty language from the source. A polished drawing or a passing check cannot establish that the depicted pathway occurs experimentally.

**6. Deliver and preserve editability.** Confirm that the current run produced nonempty, readable `figure.png`, `figure.svg`, and `figure.cdxml` files. Keep the input JSON available for subsequent revisions, and retain `figure_small.png` locally for review. Provide the three requested exports with a short caption identifying the source, mechanism certainty, abbreviation definitions, review status, and any unresolved checks. CDXML supports chemical editing in a compatible editor; SVG supplies vector artwork. Do not claim editor round-trip compatibility was tested unless the file was actually reopened and inspected there.

## Inputs / Outputs

**Inputs:** A reaction description or name, source structure information, a readable sketch, or a paper with a specified mechanism; optional conditions, stereochemical assignments, residue identifiers, layout preferences, and output location. Rendering additionally requires the installed upstream runtime and a JSON specification conforming to its versioned schema.

**Outputs:** PNG for direct viewing, SVG for vector placement, and CDXML for chemical editing; a concise source-aware caption and explicit review status. Retain the JSON specification, runtime version, and diagnostic information for reproducibility. Successful completion requires the requested files to be readable, automated failures to be resolved, and chemical and visual review to be completed; otherwise deliver only a clearly identified draft or failure report.

## References

- [reaction-draw repository and source finding](https://github.com/t-0hmura/reaction-draw).
- [Installation and runtime requirements](https://github.com/t-0hmura/reaction-draw/blob/main/docs/install.md).
- [Input schema and drawing commands](https://github.com/t-0hmura/reaction-draw/blob/main/skills/reaction-draw/scripts/README.md).
- [Drawing pipeline implementation](https://github.com/t-0hmura/reaction-draw/blob/main/skills/reaction-draw/scripts/draw_figure.py).
- [Upstream license](https://github.com/t-0hmura/reaction-draw/blob/main/LICENSE) and [distribution notices](https://github.com/t-0hmura/reaction-draw/blob/main/NOTICE).
- [Octet Draw rendering project](https://github.com/SamChemMan/Octet-Draw).
