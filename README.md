# Three-Dimensional Information: Olfaction as a Test Case for Compositional Representation

**Updated:** December 2, 2026  
**License:** CC BY 4.0 (or CC0 1.0 Public Domain Dedication — confirm repository license file)  
**Status:** Work in progress (pre-registered protocol draft; no experiments run yet)

> **Note:** This repository houses the full three-phase research plan (*Information → Composition → Readout*) alongside the Phase 2 pre-registered benchmark protocol (`index.html`). All thresholds marked `[ ___ ]` remain intentionally uncommitted until locked with a host laboratory prior to touching held-out test partitions.

---

## Overview

This repository defines a falsifiable, pre-registered computational benchmark testing whether explicit **3D molecular conformer geometry** improves out-of-distribution generalization on **odor mixtures** compared to flattened symbolic encodings (SMILES), 2D molecular graphs, and physicochemical descriptors—when the mixture pooling mechanism, pair-comparison head, concentration weighting, and compute budget are held identical.

While single-molecule odor prediction has largely reached parity between 2D graphs and 3D equivariant networks, multi-component mixtures force a model to compose unseen combinations of ligands. This project isolates whether spatial 3D geometry provides a genuine compositional advantage or whether its apparent gains disappear under strict mixture-level splits and negative controls.

---

## Repository Structure

```text
├── index.html   # Phase 2 pre-registered protocol & postdoc pitch (out-of-distribution odor mixtures)
├── README.md    # Full 3-phase research program, data inventory, prior-art ledger, & DOI audit
└── LICENSE      # Creative Commons license
