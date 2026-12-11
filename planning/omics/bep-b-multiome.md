# BEP outline B: Single-cell multiome (gene expression + ATAC) and single-cell ATAC

Status: draft. Builds on BEP A (`bep-a-scrnaseq.md`); everything A defines applies unless
stated otherwise. Decisions are in the decision log (section 6).

## 1. Scope

In scope:

- 10x Genomics Single Cell Multiome ATAC + Gene Expression: one nucleus suspension, two
  libraries (gene expression and chromatin accessibility) whose cells are paired by barcode.
- Standalone droplet-based single-cell ATAC (for example, 10x Single Cell ATAC), which shares
  the ATAC library, fragments and peaks with multiome.
- Derivatives from Cell Ranger ARC (`cellranger-arc count`) and Cell Ranger ATAC.

Out of scope:

- Plate-based or combinatorial-indexing ATAC (sci-ATAC-seq), bulk ATAC-seq.
- Downstream analysis objects (Signac/ArchR projects, motif or gene-activity matrices).

## 2. What B reuses from A

`seq/` datatype; `sample-`, `lib-` (reaction), `run-` (sequencing run), `read-`, `lane-` entities; pooled libraries in
`sourcedata/` with `pool_id` and `Demultiplexing`; one derivative dataset per tool with native
outputs in a hidden `.source/` directory and BIDS-named symlinks; `cohort-<label>/` for merged
data; `counts`, `cells`, `molecules`, `qc` derivative suffixes; aligned reads keep the raw
suffix.

## 3. Raw data

```text
sub-01/ses-01/seq/
  sub-01_ses-01_sample-ctx01_lib-1_scrna.json
  sub-01_ses-01_sample-ctx01_lib-1_read-I1_scrna.fastq.gz
  sub-01_ses-01_sample-ctx01_lib-1_read-I2_scrna.fastq.gz
  sub-01_ses-01_sample-ctx01_lib-1_read-R1_scrna.fastq.gz
  sub-01_ses-01_sample-ctx01_lib-1_read-R2_scrna.fastq.gz
  sub-01_ses-01_sample-ctx01_lib-1_scatac.json
  sub-01_ses-01_sample-ctx01_lib-1_read-I1_scatac.fastq.gz
  sub-01_ses-01_sample-ctx01_lib-1_read-R1_scatac.fastq.gz
  sub-01_ses-01_sample-ctx01_lib-1_read-R2_scatac.fastq.gz   # 10x barcode
  sub-01_ses-01_sample-ctx01_lib-1_read-R3_scatac.fastq.gz
```

- Suffix = assay of one library (revised during BEP C): `scrna` for the GEX library and
  `scatac` for the ATAC library, whether standalone or part of a multiome experiment.
  The libraries of one multiome reaction share `sample-` and `lib-<index>` (and `acq-`); both
  sidecars give the multiome assay in `AssayType`.
- One sidecar per library, as in A.

## 4. Derivatives (Cell Ranger ARC)

| Cell Ranger ARC output (`outs/`) | BIDS file |
|---|---|
| `raw_` / `filtered_feature_bc_matrix.h5` (genes + peaks) | `*_lib-1_desc-raw_counts.h5` / `..._lib-1_desc-filtered_counts.h5` |
| `gex_possorted_bam.bam` (+ `.bai`) | `*_lib-1_scrna.bam` (+ `.bam.bai`) |
| `atac_possorted_bam.bam` (+ `.bai`) | `*_lib-1_scatac.bam` (+ `.bam.bai`) |
| `gex_molecule_info.h5` | `*_lib-1_molecules.h5` |
| `atac_fragments.tsv.gz` (+ `.tbi`) | `*_lib-1_fragments.tsv.gz` (+ `.tsv.gz.tbi`) |
| `atac_peaks.bed` | `*_lib-1_peaks.bed` |
| `atac_peak_annotation.tsv` | `*_lib-1_peakannotation.tsv` |
| `atac_cut_sites.bigwig` | `*_lib-1_cutsites.bw` |
| `per_barcode_metrics.csv` | `*_lib-1_cells.tsv` (converted) |
| `summary.csv` | `*_lib-1_qc.tsv` (converted) |
| `web_summary.html`, `cloupe.cloupe`, `analysis/` | `.source/` only |

- `counts`, `cells` and `qc` of a multiome reaction may cover both libraries (joint matrix);
  `lib-` is OPTIONAL on them, and omitted only on files combining several reactions.
- GEX and ATAC alignments of one reaction: `*_lib-1_scrna.bam` and `*_lib-1_scatac.bam`.
- In multiome, GEX and ATAC barcodes are different sequences paired by a fixed translation
  table. `cell_id` is the GEX barcode; the new `atac_barcode` column in `cells.tsv` gives the
  paired ATAC barcode.

## 5. Open questions

- None yet.

## 6. Decision log

| Date | Decision |
|------|----------|
| 2026-12-10 | Suffix is the assay: `multiome` for both libraries of a multiome experiment (lib-gex, lib-atac). Superseded below. |
| 2026-12-10 | Standalone single-cell ATAC is in scope, with suffix `scatac` and lib-atac. (`lib-atac` superseded below; `scatac` kept.) |
| 2026-12-10 | `lib-` is OPTIONAL on `counts` (and `cells`, `qc`); without it the file combines all libraries of the sample, as Cell Ranger ARC's joint matrix does. Superseded below: `lib-` is now the reaction, so ARC's joint matrix is `*_lib-1_counts`; omitting `lib-` means several reactions. |
| 2026-12-10 | (During BEP C) `multiome` suffix dropped: the suffix names one library's assay, so a multiome experiment is `lib-gex_scrna` + `lib-atac_scatac` sharing `sample-`/`run-`. `lib-` kept, fixed per suffix (that part superseded below). |
| 2026-12-10 | (During BEP C) `lib-<index>` names the reaction, so both libraries of a multiome reaction share it; the `atac` value, `SEQ_LIBRARY_ASSAY_MISMATCH` and `SEQ_ATAC_DERIVATIVE_LIBRARY` are gone; ATAC alignments are `*_scatac.bam`. |
| 2026-12-10 | Cell Ranger ARC outputs with BIDS names: joint counts, per-library BAMs, GEX molecule info, fragments + index, peaks, peak annotation, cut-site bigWig, per-barcode metrics (as cells.tsv), summary (as qc.tsv). |
| 2026-12-10 | (Review of A–C) Joint, gene and peak matrices of one reaction are told apart by `FeatureTypes` in the sidecar; ATAC read labels are kept as written, with `ReadContents` giving each read's role. |

## 7. Draft status

- Schema: `scatac` raw suffix (rule `scatac` in
  `rules/files/raw/seq.yaml`, sidecar table `ScatacLibrary`); derivative suffixes
  `fragments`, `peaks`, `peakannotation`, `cutsites` (rule `seq_atac`) with extensions `.bed`,
  `.bw`, `.tsv.gz.tbi`; `SeqAtac` sidecar (`ReferenceGenome` required); `atac_barcode` column;
  `lib-` made OPTIONAL on `counts`, `cells`, `qc`.
- Checks: none specific to B since `lib-` became the reaction index (the two library checks
  were removed).
- Spec page: `src/modality-specific-files/single-cell-multiome-and-atac-sequencing.md`.
- Example: `examples/multiome/` (sub-01 multiome, sub-02 scATAC; `cellranger-arc` and
  `cellranger-atac` derivatives with `.source/` + symlinks). Validates with bids-validator 3.1.0
  (`--recursive`) with no errors.
- Effects on A: none beyond the shared `lib-`/`run-` redefinition made during BEP C.
