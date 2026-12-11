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

`seq/` datatype; `sample-`, `lib-`, `read-`, `lane-` entities; pooled libraries in
`sourcedata/` with `pool_id` and `Demultiplexing`; one derivative dataset per tool with native
outputs in a hidden `.source/` directory and BIDS-named symlinks; `cohort-<label>/` for merged
data; `counts`, `cells`, `alignment`, `molecules`, `qc` derivative suffixes.

## 3. Raw data

```text
sub-01/ses-01/seq/
  sub-01_ses-01_sample-ctx01_lib-gex_multiome.json
  sub-01_ses-01_sample-ctx01_lib-gex_read-I1_multiome.fastq.gz
  sub-01_ses-01_sample-ctx01_lib-gex_read-I2_multiome.fastq.gz
  sub-01_ses-01_sample-ctx01_lib-gex_read-R1_multiome.fastq.gz
  sub-01_ses-01_sample-ctx01_lib-gex_read-R2_multiome.fastq.gz
  sub-01_ses-01_sample-ctx01_lib-atac_multiome.json
  sub-01_ses-01_sample-ctx01_lib-atac_read-I1_multiome.fastq.gz
  sub-01_ses-01_sample-ctx01_lib-atac_read-R1_multiome.fastq.gz
  sub-01_ses-01_sample-ctx01_lib-atac_read-R2_multiome.fastq.gz   # 10x barcode
  sub-01_ses-01_sample-ctx01_lib-atac_read-R3_multiome.fastq.gz
```

- Suffix = assay: `multiome` for both libraries of a multiome experiment, `scatac` for
  standalone single-cell ATAC.
- `lib-` gains the value `atac`. Allowed pairs: `scrna` with `gex`; `multiome` with `gex` or
  `atac`; `scatac` with `atac` (checked by `SEQ_LIBRARY_ASSAY_MISMATCH`).
- One sidecar per library, as in A. Fields common to both libraries are repeated, because a
  sample-level and a library-level sidecar cannot both exist in one directory.

## 4. Derivatives (Cell Ranger ARC)

| Cell Ranger ARC output (`outs/`) | BIDS file |
|---|---|
| `raw_` / `filtered_feature_bc_matrix.h5` (genes + peaks) | `*_sample-<label>_desc-raw_counts.h5` / `..._desc-filtered_counts.h5` (no `lib-`) |
| `gex_possorted_bam.bam` (+ `.bai`) | `*_lib-gex_alignment.bam` (+ `.bam.bai`) |
| `atac_possorted_bam.bam` (+ `.bai`) | `*_lib-atac_alignment.bam` (+ `.bam.bai`) |
| `gex_molecule_info.h5` | `*_lib-gex_molecules.h5` |
| `atac_fragments.tsv.gz` (+ `.tbi`) | `*_lib-atac_fragments.tsv.gz` (+ `.tsv.gz.tbi`) |
| `atac_peaks.bed` | `*_lib-atac_peaks.bed` |
| `atac_peak_annotation.tsv` | `*_lib-atac_peakannotation.tsv` |
| `atac_cut_sites.bigwig` | `*_lib-atac_cutsites.bw` |
| `per_barcode_metrics.csv` | `*_cells.tsv` (converted; no `lib-`) |
| `summary.csv` | `*_qc.tsv` (converted; no `lib-`) |
| `web_summary.html`, `cloupe.cloupe`, `analysis/` | `.source/` only |

- `lib-` becomes OPTIONAL on `counts`, `cells` and `qc`: without it, the file covers all
  libraries of the sample (a joint matrix or table). Files about one library carry `lib-`.
- In multiome, GEX and ATAC barcodes are different sequences paired by a fixed translation
  table. `cell_id` is the GEX barcode; the new `atac_barcode` column in `cells.tsv` gives the
  paired ATAC barcode.

## 5. Open questions

- None yet.

## 6. Decision log

| Date | Decision |
|------|----------|
| 2026-12-10 | Suffix is the assay: `multiome` for both libraries of a multiome experiment (lib-gex, lib-atac). |
| 2026-12-10 | Standalone single-cell ATAC is in scope, with suffix `scatac` and lib-atac. |
| 2026-12-10 | `lib-` is OPTIONAL on `counts` (and `cells`, `qc`); without it the file combines all libraries of the sample, as Cell Ranger ARC's joint matrix does. |
| 2026-12-10 | Cell Ranger ARC outputs with BIDS names: joint counts, per-library BAMs, GEX molecule info, fragments + index, peaks, peak annotation, cut-site bigWig, per-barcode metrics (as cells.tsv), summary (as qc.tsv). |

## 7. Draft status

- Schema: `atac` library value; `multiome`, `scatac` raw suffixes (rule `multiome_scatac` in
  `rules/files/raw/seq.yaml`, sidecar table `MultiomeScatacLibrary`); derivative suffixes
  `fragments`, `peaks`, `peakannotation`, `cutsites` (rule `seq_atac`) with extensions `.bed`,
  `.bw`, `.tsv.gz.tbi`; `SeqAtac` sidecar (`ReferenceGenome` required); `atac_barcode` column;
  `lib-` made OPTIONAL on `counts`, `cells`, `qc`.
- Checks: `SEQ_LIBRARY_ASSAY_MISMATCH` (allowed `lib-` per suffix, including A's `scrna`) and
  `SEQ_ATAC_DERIVATIVE_LIBRARY` (ATAC derivatives must be `lib-atac`).
- Spec page: `src/modality-specific-files/single-cell-multiome-and-atac-sequencing.md`.
- Example: `examples/multiome/` (sub-01 multiome, sub-02 scATAC; `cellranger-arc` and
  `cellranger-atac` derivatives with `.source/` + symlinks). Validates with bids-validator 3.1.0
  (`--recursive`) with no errors; broken copies trigger both new checks.
- Effects on A: since `lib-` has one global value list, A's `scrna` template now shows
  `lib-<gex|atac>`; `SEQ_LIBRARY_ASSAY_MISMATCH` keeps `scrna` to `gex`. A's page still describes
  `lib-` as present on its derivatives, which remains correct for single-library data.
