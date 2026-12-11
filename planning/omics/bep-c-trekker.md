# BEP outline C: Single-cell spatial barcoding (Trekker / Slide-tags)

Status: draft. Builds on BEP A (`bep-a-scrnaseq.md`) and BEP B (`bep-b-multiome.md`);
everything they define applies unless stated otherwise. Decisions are in the decision log
(section 7).

## 1. Scope

In scope:

- Takara Bio Trekker (commercial Slide-tags): nuclei in a tissue section pick up spatial
  barcodes from a bead-coated tile, are dissociated, and run through a standard single-cell
  assay. A spatial barcode (SB) library read alongside the base assay places each nucleus on
  the tile.
- Base assays: 10x 3' v3.1 / GEM-X 3' v4 (`TrekkerU_C`, `TrekkerU_CX`), 10x 5'
  (`Trekker5C_CX`), 10x Multiome (`TrekkerU_M`), and 10x GEM-X Flex (`TrekkerFX_FLEX`).
  Flex support was added to A's `scrna` as part of this BEP.
- Derivatives from the Trekker Primary Analysis Pipeline (v1.4.11) and the Trekker Output
  Merger.

Out of scope:

- Other platforms the Trekker pipeline supports (BD Rhapsody `TrekkerU_R`, `_RVDJ`, `_RATAC`;
  Parse `TrekkerQ_P`; Illumina PIPseq `TrekkerU_IL`, `TrekkerU_PIP`) until their base assays
  exist.
- Images of the section or of adjacent sections (they can use `micr`).

## 2. What C reuses

From A: `seq/`, `sample-`, `lib-` (reaction), `run-` (sequencing run), `read-`, `lane-`, pools
in `sourcedata/` with `pool_id` and `Demultiplexing`, one derivative dataset per tool with
`.source/` and symlinks, `counts`, `cells`, `qc`. From B: one suffix per library type, with the
libraries of one reaction sharing `sample-` and `lib-`.

## 3. Raw data

```text
sub-01/ses-01/seq/
  sub-01_ses-01_sample-nuc01_scrna.json                             # all reactions
  sub-01_ses-01_sample-nuc01_lib-1_run-1_read-R1_scrna.fastq.gz     (+ R2, I1, I2)
  sub-01_ses-01_sample-nuc01_lib-1_run-2_read-R1_scrna.fastq.gz     # re-sequenced
  sub-01_ses-01_sample-nuc01_lib-2_read-R1_scrna.fastq.gz           ...
  sub-01_ses-01_sample-nuc01_sb.json                                # TileID
  sub-01_ses-01_sample-nuc01_lib-1_read-R1_sb.fastq.gz              (+ R2, I1, I2)
  sub-01_ses-01_sample-nuc01_lib-2_read-R1_sb.fastq.gz              ...
```

- New suffix `sb`. The SB library shares `sub`, `ses`, `sample`, `acq` and `lib` with the
  base-assay libraries of its reaction. For Trekker on multiome there are three libraries per
  reaction: `lib-1_scrna`, `lib-1_scatac`, `lib-1_sb`.
- Sample chain: tissue (`sample-hip`) → section on the tile (`sample-sec01`) → nucleus
  suspension (`sample-nuc01`), whose libraries are the data files.
- One section split over several GEM wells or Flex probe barcodes: one `lib-<index>` per
  reaction (never combined; the cell barcode space is per reaction). Re-sequencing a library
  gives `run-<index>`.
- Trekker FX (Flex): the pooled GEX and SB reads go in `sourcedata/seq/pool-<label>/`; the
  per-reaction FASTQs carry `Demultiplexing` with `Method: "probe barcode"` and
  `ProbeBarcodes` (`BC001` for GEX, `AB001` for SB).
- Sidecar `SbLibrary`: `AssayType` and `TileID` REQUIRED; `LibraryKitName`/`Version`,
  `ReadStructure` RECOMMENDED; `Demultiplexing` as in A.

## 4. Derivatives (Trekker pipeline)

| Trekker output | BIDS file |
|---|---|
| `${Tile_ID}_BeadBarcodes.txt` (input) | `*_beads.tsv` (converted: `spatial_barcode`, `x`, `y`; `TileID` in sidecar) |
| `output/*_ConfPositioned_anndata_matched.h5ad` | `*_lib-<index>_desc-positioned_counts.h5ad` |
| `intermediates/*_Location_Nuclei.csv` | `*_lib-<index>_cells.tsv` (converted: `x`, `y`, `spatial_locations`) |
| `output/*_summary_metrics.csv` | `*_lib-<index>_qc.tsv` (converted) |
| HTML report, `.rds`, `.mtx`, `plots/`, other intermediates | `.source/` only |

- Per-reaction files carry `lib-`; Output Merger results (whole section) omit it.
- The bead table exists only in derivatives, one per section (no `lib-`), and the native
  bead file is kept in `.source/`.
- The Trekker derivative lists the Cell Ranger derivative in `SourceDatasets`/`DatasetLinks`;
  count sidecars list the Cell Ranger filtered matrix and the bead table in `Sources`.

## 5. Open questions

- **C1: Bead file format.** The manual does not document the columns of
  `${Tile_ID}_BeadBarcodes.txt` or of the location CSVs. The conversion (and the claim that
  coordinates are in µm; the manual's figures use µm) must be checked against a real file.
  Also check the SB read layout: the examples give `R2` as `["spatial barcode"]` in
  `ReadContents`; if R2 also carries a UMI, add `"UMI"`.
- **C2: Ambiguous positions.** For `spatial_locations >= 2`, `x`/`y` hold the first (Cluster
  ID 1) location. Should the other locations be recorded (e.g. a separate table)?
- **C3: Pairing check.** No validator check that every `sb` library has a base-assay library
  with the same `sample-`/`lib-`: building the partner filename needs conditional string
  handling the expression language lacks.
- **C4 (affects A): Flex per-sample FASTQs.** Decided (see decision log): per-sample FASTQs stay
  the raw data; splitting the pool by probe barcode is RECOMMENDED. Still worth asking Flex
  users whether this is a burden in practice.

## 6. Effects on A and B

- B: `multiome` suffix removed. A multiome reaction = `lib-1_scrna` + `lib-1_scatac`;
  `MultiomeScatacLibrary` became `ScatacLibrary`.
- A and B: `lib-<index>` now names the reaction (GEM well, Flex probe-barcode partition),
  REQUIRED; the library type is the suffix. The `gex`/`atac`/`sb` values and the checks
  `SEQ_LIBRARY_ASSAY_MISMATCH`, `SEQ_ATAC_DERIVATIVE_LIBRARY` and `SEQ_BEADS_LIBRARY` are gone.
- A and B: `run-<index>` = sequencing run of a library (re-sequencing), OPTIONAL;
  `SEQ_LANE_MIXED` now applies per run.
- A and B: the `alignment` suffix is gone; aligned reads keep the raw suffix
  (`*_lib-1_scrna.bam`, `*_lib-1_scatac.bam`). Raw sidecar rules now select on
  `DatasetType != "derivative"`, so they don't apply to these derivative BAM sidecars.
- A: Flex added: `Demultiplexing.Method` `"probe barcode"`, `Demultiplexing.ProbeBarcodes`,
  `ProbeSet` sidecar field, and a `cellranger multi` `per_sample_outs/` mapping table.

## 7. Decision log

| Date | Decision |
|------|----------|
| 2026-12-10 | The raw suffix names the type of one library: `scrna`, `scatac`, `sb`. `multiome` suffix dropped from B. |
| 2026-12-10 | `lib-` kept, with its value fixed per suffix. Superseded below. |
| 2026-12-10 | The tile bead barcode file is stored in derivatives only (as a converted `beads.tsv` plus the native file in `.source/`). |
| 2026-12-10 | One section split across several reactions uses `run-<index>`. Superseded below. |
| 2026-12-10 | 10x Flex (Trekker FX) is in scope; Flex support goes into A's `scrna`. |
| 2026-12-10 | Cell positions are columns of `cells.tsv` (`x`, `y` in µm, `spatial_locations`), not a new suffix. |
| 2026-12-10 | `lib-<index>` = the reaction (GEM well, Flex probe-barcode partition), REQUIRED (`lib-1` for one reaction), for all seq assays. |
| 2026-12-10 | `run-<index>` = sequencing run of a library (re-sequencing for depth). |
| 2026-12-10 | Aligned reads keep the raw suffix (`_scrna.bam`, `_scatac.bam`); the `alignment` suffix is dropped. |
| 2026-12-10 | (Review of A–C) `sb` libraries have no alignment files (`sb` removed from `seq_aligned_reads` and `SeqAlignment`): SB reads are not aligned to a genome. |
| 2026-12-10 | (Review of A–C) A merged Trekker cell table carries `library_id`; `cell_id` follows A's rule (`lib-1_<barcode>` when only the reaction varies). |
| 2026-12-10 | (Review of A–C) `AssayType` is per library: the `sb` sidecar gives the Trekker kit, the `scrna` sidecar the 10x assay. |
| 2026-12-10 | (Review of A–C, C4) Flex per-sample FASTQs stay the raw data (allowing pooled raw data would need a core change); split the pool by probe barcode (`trekkerFX_demux`). |

## 8. Draft status

- Schema: `sb` suffix; `beads` suffix; raw rules `sb`, `sb_sidecar`
  (`rules/files/raw/seq.yaml`); `SbLibrary` sidecar; `TileID`; derivative rule `seq_beads`,
  sidecar `SeqBeads`, table `SeqBeads`; columns `spatial_barcode`, `x__spatial`,
  `y__spatial` (unit `um`), `spatial_locations`, added to `SeqCells`.
- Checks: none new (the library-type checks were removed with the `lib-` redefinition).
- Spec page: `src/modality-specific-files/single-cell-spatial-barcoding.md` (nav entry added).
- Example: `examples/trekker/` (sub-01: 3' v3.1, two GEM wells `lib-1`/`lib-2`, GEX of
  `lib-1` sequenced twice `run-1`/`run-2`; sub-02: Trekker FX pool, two probe barcodes;
  `cellranger` and `trekker` derivatives). Validates with bids-validator 3.1.0 (`--recursive`)
  with no errors. Broken copies trigger `SIDECAR_KEY_REQUIRED` (TileID, raw and beads), a bad
  `Demultiplexing.Method`, a non-numeric `x`, `NOT_INCLUDED` for the old `multiome` suffix
  and `_alignment.bam`, `MISSING_REQUIRED_ENTITY` (no `lib-`), `INVALID_ENTITY_LABEL`
  (`lib-gex`), `ENTITY_NOT_IN_RULE` (`lib-` on beads) and `SEQ_LANE_MIXED` within a run.
- Sources: Trekker Primary Analysis Pipeline User Manual v1.4.11 (071426), Takara Bio.
