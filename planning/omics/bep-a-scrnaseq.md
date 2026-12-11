# BEP outline A: Single-cell and single-nucleus RNA sequencing

Status: outline draft. Settled decisions are in the decision log (section 8). Everything else
marked **TBD** or listed under "Open questions" is undecided.

## 1. Scope

In scope:

- Droplet-based single-cell (scRNA-seq) and single-nucleus (snRNA-seq) RNA sequencing,
  starting with the most common case: 10x Genomics 3'/5' gene expression.
- Raw data: FASTQ files, one set per subject, sample and library type.
- Pooled libraries (cell hashing, genotype multiplexing): the pooled FASTQs go in `sourcedata/`,
  and per-subject demultiplexed FASTQs are the raw data.
- Gene-expression libraries (suffix `scrna`), one per reaction (`lib-<index>`). Later BEPs add
  library types as new suffixes (`scatac`, `sb`) that share the reaction's `lib-<index>`.
- Derivatives: alignment (BAM/CRAM), per-donor count matrices, multi-donor merged count
  matrices (in `cohort-<label>/`), per-cell metadata, QC reports.

Out of scope (later BEPs or future work):

- ATAC and multiome (BEP B), spatial barcodes (BEP C; it adds the `sb` suffix), spatial
  transcriptomics (BEP D).
- Bulk RNA-seq (it could follow the same layout cheaply; consider adding it at the end).
- Sequencer run folders / BCL files.
- Plate-based / full-length protocols (e.g. Smart-seq), which produce one FASTQ pair per cell.
- Feature-barcode libraries as raw data: hashing (`hto`), antibody capture (`adt`), CRISPR
  guides (`crispr`). They can be added later as new suffixes. Hashing reads used for
  demultiplexing still live in `sourcedata/` (see 3.2).

## 2. Use cases to validate the design

1. One subject, one tissue sample, one 10x GEX library sequenced on two lanes.
2. Same subject, two brain regions (two samples), each with its own GEX library.
3. Longitudinal: organoid line sampled at several time points (`ses-`), several organoids per
   session (`sample-`).
4. Pooled: four donors hashed into one 10x lane, then demultiplexed per donor.
5. Dataset shared with derivatives only (raw reads under controlled access).

## 3. Proposed file layout (draft)

### 3.1 Single-subject library (use case 1)

```text
dataset_description.json
participants.tsv
samples.tsv
samples.json
sub-01/
  ses-01/
    seq/
      sub-01_ses-01_sample-ctx01_lib-1_scrna.json             # sidecar for all reads of the library
      sub-01_ses-01_sample-ctx01_lib-1_lane-1_read-R1_scrna.fastq.gz
      sub-01_ses-01_sample-ctx01_lib-1_lane-1_read-R2_scrna.fastq.gz
      sub-01_ses-01_sample-ctx01_lib-1_lane-1_read-I1_scrna.fastq.gz
      sub-01_ses-01_sample-ctx01_lib-1_lane-1_read-I2_scrna.fastq.gz
      sub-01_ses-01_sample-ctx01_lib-1_lane-2_read-R1_scrna.fastq.gz
      ...
```

### 3.2 Pooled library (use case 4)

The pooled reads are kept as they came off the sequencer, in `sourcedata/`, the way DICOMs are
kept beside converted NIfTI files. The raw data under `sub-*/` are the per-subject FASTQs
produced by demultiplexing.

```text
sourcedata/
  seq/
    pool-p01/
      pool-p01_lib-1_lane-1_read-R1_scrna.fastq.gz
      pool-p01_lib-1_lane-1_read-R1_hto.fastq.gz       # hashing reads: sourcedata only
      ...
      pool-p01_assignments.tsv          # cell barcode -> participant_id / doublet / unassigned
sub-01/ses-01/seq/
  sub-01_ses-01_sample-blood01_scrna.json        # includes the Demultiplexing object (5.2)
  sub-01_ses-01_sample-blood01_lib-1_read-R1_scrna.fastq.gz
  ...
sub-02/ses-01/seq/
  ...
```

`sourcedata/` is not validated by BIDS, so the layout above is only RECOMMENDED. What
matters normatively is that the raw files record which pool they came from (`pool_id` in
`samples.tsv`) and how they were demultiplexed (sidecar `Demultiplexing` object).

Consequences to state in the spec:

- Doublets and unassigned cells exist only in `sourcedata/`. The per-subject FASTQs contain
  only reads whose cell barcode was assigned to that subject.
- Demultiplexed FASTQs from the same pool share one cell-barcode space. Barcodes are unique
  within a pool but not across pools.
- Hashing (HTO) reads are only used for demultiplexing and stay in `sourcedata/`; there is no
  `hto` suffix in this BEP.
- Genotype-based demultiplexing (e.g. souporcell, vireo, demuxlet) needs genotype data.
  Reference it via the Genetic Descriptor and note that it is controlled-access.

### 3.3 Filename template (raw)

```text
sub-<label>/[ses-<label>/]seq/
  sub-<label>[_ses-<label>]_sample-<label>[_acq-<label>]_lib-<index>[_run-<index>][_lane-<index>]_read-<label>_<suffix>.fastq.gz
```

Notes:

- `sample-` is REQUIRED (each library comes from a physical sample described in `samples.tsv`).
  Dissociated cell or nuclei suspensions are their own sample rows, with `derived_from`
  pointing at the tissue.
- `lib-<index>` is REQUIRED on data files and identifies the reaction (GEM well, Flex
  probe-barcode partition), `lib-1` when there is only one. The library type is the suffix
  (`scrna`; later `scatac`, `sb`), so libraries of one reaction share `lib-<index>`.
  (Revised during BEP C; it was a fixed list of library types, `lib-gex`.)
- `run-<index>` is OPTIONAL and distinguishes sequencing runs of one library (re-sequencing
  for depth); all-or-none within a library.
- `read-` is REQUIRED on FASTQ files: `R1`, `R2`, `R3`, `I1`, `I2`.
- `lane-` is OPTIONAL (Q3, decided): used on every FASTQ of a library when its reads are kept
  split by lane, omitted when lanes were concatenated. Never on sidecars; `run-` MUST NOT be used
  for lanes.
- Suffix = assay (`scrna`). Sidecars never carry `read-`: one sidecar applies to all reads of a
  library. A sidecar with `lib-` (`..._lib-1_scrna.json`) covers one reaction's library;
  without it, every reaction of the sample. A sample-level and a library-level sidecar
  MUST NOT both exist in the same directory. That would break the inheritance principle
  ("There MUST NOT be multiple metadata files applicable to a data file at one level",
  `src/common-principles.md`), and the validator reports `MULTIPLE_INHERITABLE_FILES`.
- `acq-` distinguishes chemistries or protocols if one sample is processed twice.

## 4. New schema objects (draft)

| Kind | Name | Purpose |
|------|------|---------|
| datatype | `seq` | sequencing-based data (shared with BEPs B and C) |
| entity | `lib` | reaction (GEM well, Flex probe-barcode partition), index, REQUIRED on raw files |
| entity | `read` | FASTQ read type: `R1`, `R2`, `R3`, `I1`, `I2` |
| entity | `lane` | sequencer lane, index, OPTIONAL on FASTQs |
| suffix | `scrna` | single-cell / single-nucleus RNA-seq |
| extension | `.fastq.gz` | raw reads |
| column (`samples.tsv`) | `pool_id` | pool the sample's cells were sequenced in |
| directory rule | `cohort-<label>/` at derivative root | today `cohort` is only allowed inside `tpl-<label>/` (`src/schema/rules/directories.yaml`); allow it as a top-level, `sub`-like folder in derivatives |
| derivative suffixes | `counts`, `cells`, `molecules`, `qc`; aligned reads keep the raw suffix (`_scrna.bam`) | processed outputs |
| derivative extensions | `.h5`, `.h5ad`, `.bam`, `.bam.bai`, `.cram`, `.cram.crai` (no MTX directories) | |

Entity order (draft): `sub`, `ses`, `sample`, `acq`, `lib`, `run`, `lane`, `read`.
Check this against the global entity order in `src/schema/rules/entities.yaml`.

## 5. Metadata (draft)

### 5.1 `samples.tsv` (extended columns, all OPTIONAL)

| Column | Example | Notes |
|--------|---------|-------|
| `sample_type` | `tissue`, `primary cell`, `organoid` | existing column and values; no new values in this BEP |
| `tissue` | `UBERON:0001870` | ontology CURIE |
| `dissociation_method` | `enzymatic` | |
| `cell_viability` | `0.92` | fraction |
| `time_to_processing` | `45` | minutes, units in `samples.json` |
| `pool_id` | `pool-p01` | `n/a` if not pooled; matches a pool in `sourcedata/seq/` |
| `derived_from` | `sample-ctx` | existing |

### 5.2 Sidecar (`*_scrna.json`)

| Field | Level | Example |
|-------|-------|---------|
| `AssayType` | REQUIRED | `10x 3' v3.1` (+ EFO CURIE in `AssayOntologyTerm`) |
| `CellOrNucleus` | REQUIRED | `nucleus` |
| `Manufacturer` / `ManufacturersModelName` | RECOMMENDED | sequencer, reusing existing BIDS fields |
| `LibraryKitName` / `LibraryKitVersion` | RECOMMENDED | per `lib-` sidecar |
| `ReadStructure` | RECOMMENDED | `{"R1": 28, "I1": 10, "I2": 10, "R2": 90}` |
| `TargetCellCount` | RECOMMENDED | `10000` |
| `Demultiplexing` | REQUIRED if `pool_id` is not `n/a` | see below |
| `SequencingDate` | OPTIONAL | follows BIDS date rules / scrubbing |

`Demultiplexing` object:

```json
{
  "Demultiplexing": {
    "PoolID": "pool-p01",
    "Method": "cell hashing",
    "Software": "cellranger multi",
    "SoftwareVersion": "9.0.0",
    "Parameters": "...",
    "SourceFiles": ["sourcedata/seq/pool-p01/"],
    "HashtagReference": "sourcedata/seq/pool-p01/pool-p01_hashtags.csv",
    "CellsAssigned": 2412
  }
}
```

`Method` enum (draft): `cell hashing`, `genotype`, `cell hashing + genotype`.

### 5.3 Derivatives

- `cells.tsv`: one row per barcode: `cell_id`, `participant_id`, `pool_id`, `n_counts`,
  `n_genes`, `pct_mito`, `cell_type` (CL CURIE), ...
- Count matrix sidecar: `ReferenceGenome` (e.g. `GRCh38`), `Annotation` (GENCODE version),
  `Filtered` (bool); pipeline recorded via `GeneratedBy` in the derivative's
  `dataset_description.json`.
- No pool-level count matrices: processing (alignment, counting) is done per donor, from the
  demultiplexed per-subject FASTQs.
- Merged multi-donor count matrices are expected to be the norm (all donors combined into one
  matrix for analysis). They go in a `cohort-<label>/` folder at the root of the derivative
  dataset, which takes the place of `sub-<label>/`. This reuses the existing `cohort` entity
  ("a set of subjects sharing one or more common characteristics"), so no new entity is needed.

```text
derivatives/cellranger/
  dataset_description.json
  cohorts.tsv                                   # cohort membership
  sub-01/ses-01/seq/
    sub-01_ses-01_sample-ctx01_lib-1_desc-filtered_counts.h5
    sub-01_ses-01_sample-ctx01_lib-1_desc-filtered_counts.json
    sub-01_ses-01_sample-ctx01_lib-1_cells.tsv
    sub-01_ses-01_sample-ctx01_lib-1_scrna.bam
    sub-01_ses-01_sample-ctx01_lib-1_qc.tsv
  sub-02/...
  cohort-all/
    seq/
      cohort-all_desc-merged_counts.h5ad
      cohort-all_desc-merged_counts.json   # Sources, batch correction / integration
      cohort-all_desc-merged_cells.tsv     # participant_id, session_id, sample_id per cell
```

  `cohorts.tsv`, at the derivative root: one row per member, with columns `cohort_id`,
  `participant_id`, `session_id`, `sample_id`. A row may name a whole subject (`session_id` and
  `sample_id` = `n/a`), one session, or a single sample, so a cohort can include some samples
  from a subject but not others. Every cell row in the merged `cells.tsv` carries
  `participant_id`, `session_id` and `sample_id`, so each cell traces back to its raw files.
  Cell IDs must be made unique across donors when merging (e.g. prefix the barcode with the
  sample label), since barcodes from different pools can collide.

## 6. Prior art to align with

- MINSEQE and GEO / ArrayExpress (MAGE-TAB / SDRF) submission requirements
- Human Cell Atlas metadata schema
- CZ CELLxGENE dataset schema (`.h5ad` obs/var conventions)
- 10x Genomics feature types and feature reference CSV (source of the `FeatureTypes` values)
- AnnData / `.h5ad`, 10x HDF5 and Matrix Market formats
- BIDS microscopy (`sample-`, `samples.tsv`), Genetic Descriptor, and `sourcedata/` conventions
- No existing BEP for single-cell or transcriptomic data found so far; confirm on the BEP list
  and GitHub issues before opening ours.

## 7. Open questions

- **Q6: Controlled access.** What is the minimum a public BIDS dataset must contain when FASTQs
  are withheld?

## 8. Decision log

| Date | Decision |
|------|----------|
| 2026-12-10 | Pooled libraries are stored in `sourcedata/` (as with DICOM); demultiplexed per-subject FASTQs are the raw data; the source pool is tracked per sample. |
| 2026-12-10 | Use a shared `seq/` datatype; assay given by suffix. |
| 2026-12-10 | `read-` entity is REQUIRED on FASTQ files; `lane-` is an open question. |
| 2026-12-10 | Library types (`gex`, `hto`, `adt`, ... and later `sb`) are values of a `lib-` entity rather than separate suffixes. Superseded below. |
| 2026-12-10 | Q7: entity is named `lib-` (not `feature-`); its values are a fixed, schema-validated list. Superseded below. |
| 2026-12-10 | Q8: `lib-gex` is always included, even when GEX is the only library. Superseded below. |
| 2026-12-10 | Q9: the `sourcedata/seq/pool-<label>/` layout is RECOMMENDED, not normative. |
| 2026-12-10 | Q10: no pool-level count matrices; matrices are made per donor, and merged multi-donor matrices are a normal derivative (Q11). |
| 2026-12-10 | No new `sample_type` values (e.g. cell/nucleus suspension) for now. |
| 2026-12-10 | `lib-` values in this BEP: `gex` only. `hto`, `adt` and `crispr` are out of scope for now. Superseded below. |
| 2026-12-10 | Q5: plate-based protocols (Smart-seq) are out of scope for now. |
| 2026-12-10 | Q6: controlled-access minimum stays open. |
| 2026-12-10 | Q11: merged multi-donor derivatives go in `cohort-<label>/` folders at the derivative root, reusing the `cohort` entity. |
| 2026-12-10 | Q12: membership is a `cohorts.tsv` at the derivative root; rows can list subjects, sessions or individual samples. |
| 2026-12-10 | Q13: merged vs integrated `desc-` labels stays open. |
| 2026-12-10 | Q13 closed: no rule; `desc-` labels for merged or integrated matrices are left to the user. |
| 2026-12-10 | No upstream validator reports for now; the limitations below are kept as notes only. |
| 2026-12-10 | Scope stays GEX-only: CITE-seq/`adt` and other feature-barcode libraries are out, alongside multiome and spatial; the spec page says so. |
| 2026-12-10 | Derivatives are documented on the modality page for now. |
| 2026-12-10 | Q3: new OPTIONAL `lane-<index>` entity (after `run`, before `read`) on FASTQ files; all-or-none within a library; not on sidecars or derivatives. |
| 2026-12-10 | Derivatives: one derivative dataset per tool (`cellranger`, `cellbender`); CellBender refers to Cell Ranger's raw matrix via `DatasetLinks` and `Sources`. Only `cellranger count` is covered (not `multi`). |
| 2026-12-10 | Native tool outputs are kept unchanged in a hidden `.source/<run-id>/` directory next to the BIDS files (`sub-*/[ses-*/]seq/.source/`), not in `sourcedata/` and not in a bidsignored `source/`; BIDS-named files are relative symlinks to them. Converted files (`qc.tsv`, `cells.tsv`) are regular files. |
| 2026-12-10 | In scope: raw/filtered counts, BAM/CRAM + index, `molecule_info.h5`, metrics; CellBender denoised (all droplets and cells only), cell calls, metrics. Out of scope: HTML reports (kept in `.source/` only), `.cloupe`, Cell Ranger `analysis/`, MTX directories, CellBender posterior. |
| 2026-12-10 | (During BEP C) `run-<index>` = separate reactions of one sample (GEM wells, Flex probe-barcode partitions); libraries of one reaction share it; re-sequencing a library is concatenated, not a new run. Superseded below. |
| 2026-12-10 | (During BEP C) `lib-<index>` = the reaction (GEM well, Flex probe-barcode partition), REQUIRED (`lib-1` with one reaction); libraries of different types from one reaction share it and the suffix gives the type. Supersedes Q7/Q8 and the `gex`/`hto`/`adt` value list. |
| 2026-12-10 | (During BEP C) `run-<index>` = sequencing run of a library (re-sequencing for depth), OPTIONAL, all-or-none within a library; `lane-` is all-or-none within a run. |
| 2026-12-10 | (During BEP C) The `alignment` suffix is dropped: aligned reads keep the raw suffix (`*_lib-1_scrna.bam`), as processed imaging data keep theirs. |
| 2026-12-10 | (During BEP C) 10x Flex in scope: `Demultiplexing.Method` `"probe barcode"`, `Demultiplexing.ProbeBarcodes`, `ProbeSet` sidecar field, `cellranger multi` `per_sample_outs/` mapping. |
| 2026-12-10 | One sidecar per library (`..._lib-1_scrna.json`), with no `read-`; a sample-level and a library-level sidecar can't both exist in one directory (required by the inheritance principle, found during validation). |
| 2026-12-10 | (Review of A–C) Cell tables get a `library_id` column (`lib-<index>`), REQUIRED when the filename has no `lib-` (`SEQ_CELLS_LIBRARY_ID_MISSING`); `cohorts.tsv` gets an optional `library_id` so a cohort can include single reactions. |
| 2026-12-10 | (Review of A–C) `cell_id`: the barcode in single-reaction files; otherwise prefixed with the identifiers that vary in the file, in the order `participant_id`, `session_id`, `sample_id`, `library_id`, joined with `_` (SHOULD). |
| 2026-12-10 | (Review of A–C) A sample belongs to at most one pool. Aliquots of one suspension loaded into different pools (or a pool and alone) are separate samples with `derived_from`. |
| 2026-12-10 | (Review of A–C) `lib-<index>` is numbered within a sample, whatever `acq-`; `acq-` is a descriptive label only, shared by all libraries of a reaction. |
| 2026-12-10 | (Review of A–C) `AssayType` describes one library (the assay it was prepared with); libraries of one experiment are linked by shared `sample-` and `lib-`. |
| 2026-12-10 | (Review of A–C) New RECOMMENDED `ReadContents` (role of each read: cell barcode, UMI, cDNA, ...), because read labels depend on the FASTQ-writing software. New RECOMMENDED `FeatureTypes` on count matrices (10x `feature_type` values). |
| 2026-12-10 | (Review of A–C) Per-subject `counts`/`cells` require `sample-`; cohort-level `counts`/`cells` have their own rule (`cohort` required; `acq-`, `desc-` optional). Run all-or-none is checked (`SEQ_RUN_MIXED`). |
| 2026-12-10 | (Review of A–C, C4) Flex: per-sample FASTQs stay the raw data (pooled raw data would need a pool-level raw directory, a core change). Splitting the pooled reads by probe barcode is RECOMMENDED; `bamtofastq` output lacks reads not in the BAM and SHOULD be named in `Demultiplexing.Software`. |

## 9. Schema draft status

Drafted in `src/schema/` (passes the schema test suite and yamllint):

| Piece | Where |
|-------|-------|
| `seq` datatype and modality | `objects/datatypes.yaml`, `objects/modalities.yaml`, `rules/modalities.yaml` |
| `lib-` entity (index: reaction), `read-` entity (enum: `R1 R2 R3 I1 I2`) | `objects/entities.yaml`, `objects/enums.yaml`; order in `rules/entities.yaml` (`lib` after `acq`, `read` after `run`) |
| `scrna`, `counts`, `cells` suffixes; `.fastq.gz`, `.h5`, `.h5ad` extensions | `objects/suffixes.yaml`, `objects/extensions.yaml` |
| Raw file rules (FASTQ: `read-` required; sidecar: no `read-`, `lib-` optional) | `rules/files/raw/seq.yaml` |
| Derivative file rules (`counts`, `cells`, with optional `cohort-`) | `rules/files/deriv/sequencing.yaml` |
| `cohorts.tsv` (derivatives only) | `rules/files/common/tables.yaml`, `rules/tabular_data/derivatives/common_derivatives.yaml` |
| `cohort-<label>/` at derivative root; `cohort` entity description | `rules/directories.yaml`, `objects/entities.yaml` |
| Sidecar fields (`AssayType`, `CellOrNucleus`, `ReadStructure`, `Demultiplexing`, ...) | `objects/metadata.yaml`, `rules/sidecars/seq.yaml` |
| Derivative sidecar fields (`ReferenceGenome`, `GenomeAnnotation`, `CellsFiltered`) | `rules/sidecars/derivatives/common_derivatives.yaml` |
| `pool_id` column in `samples.tsv`; `cells.tsv` columns | `objects/columns.yaml`, `rules/tabular_data/...` |
| `samples.tsv` required for `seq` datasets | `rules/checks/dataset.yaml` |

Validated with the Deno `bids-validator` 3.1.0 against the exported draft schema
(`bst export`), on a small example dataset (single-subject library, two hashed donors with
`Demultiplexing`, `sourcedata/` pool, derivatives with per-sample and `cohort-all/` matrices and
`cohorts.tsv`). Result: no errors. A deliberately broken copy was rejected for:
missing `read-`, two sidecars at one level, bad `Demultiplexing.Method`, missing required
sidecar field, and a `cohort_id` that doesn't match `cohort-<label>`.

Validator 3.1.0 limitations found (not schema problems):

- It checks entity labels against the label format only, not against entity enums, so a bad
  `read-` value (for example, `read-R4`) is not rejected (the `bidsschematools` regexes do reject it).
- `dataset.modalities` is never populated from the files, so `SAMPLES_TSV_MISSING`
  (already defined for microscopy, now also for `seq`) never fires.

Notes and gaps:

- `lane-` entity added (Q3). The example's `sub-01` library is split over two lanes. The
  all-or-none rule within a library is enforced by `SEQ_LANE_MIXED` (see Validator checks below).
- `SequencingDate` was dropped from the sidecar: BIDS records acquisition time in `scans.tsv`
  (`acq_time`).
- `Demultiplexing` is OPTIONAL in the schema with a "required if pooled" note; it is enforced by
  `SEQ_DEMULTIPLEXING_MISSING`, which needs the new `subject.samples` context (see below).
- Derivatives for Cell Ranger (`count`) and CellBender (`remove-background`) are in the schema
  and spec page: aligned reads with the raw suffix (`_scrna.bam`/`.bam.bai`/`.cram`/`.cram.crai`), `molecules` (.h5), `qc` (.tsv,
  `metric`/`value` columns), plus `IncludeIntrons` and `AmbientRNARemoved` on count matrices and
  a `cell_probability` column in `cells.tsv`. The example dataset has both derivative datasets,
  with native outputs in a hidden `sub-*/ses-*/seq/.source/<run-id>/` directory and BIDS-named
  symlinks beside them. Hidden files and directories are not validated (common principles,
  "Filenames"), so no schema rule or `.bidsignore` is needed and `--recursive` works; validator
  3.1.0 follows the links and still reports a broken one as `SYMLINK_BROKEN`. Risk: some copy
  and upload tools skip hidden directories, leaving dangling links; the spec page warns about it.
- `qc` is a TSV rather than JSON because the validator flags any JSON that no data file loads
  as a sidecar (`SIDECAR_WITHOUT_DATAFILE`); only `dataset_description.json` and
  `genetic_info.json` are exempt.
- The `bidsschematools` regex helper only treats `sub-`/`ses-` as directory entities, so it
  cannot model `cohort-<label>/` paths (nor existing `tpl-<label>/` paths). The Deno validator
  accepts them.
- Prettier: new and changed schema content is clean. `columns.yaml`, `metadata.yaml` and
  `suffixes.yaml` already fail `prettier --check` on `master`, and running `prettier --write`
  produces formatting that yamllint rejects, so do not run `make formatschema` blindly.
- Spec page drafted: `src/modality-specific-files/single-cell-rna-sequencing.md` (nav entry in
  `mkdocs.yml`). Tables and the raw filename template come from the schema; the derivative
  template is hand-written, since the `deriv` filename-template renderer can't handle
  `cohort-<label>/` and fails on derivative rules without `datatypes`. Derivatives sit on this
  page for now and can move to `src/derivatives/` later.
- `Demultiplexing` sub-fields are defined as `*__Demultiplexing` metadata objects (as with
  `GeneratedBy`) so the spec can render them; `Software`, `SoftwareVersion`, `SourceFiles` and
  `CellsAssigned` are RECOMMENDED inside the object.
- Not done: example dataset for `bids-examples`.

### Validator checks (`src/schema/rules/checks/seq.yaml`)

| Code | Level | Catches |
|------|-------|---------|
| `SEQ_DEMULTIPLEXING_MISSING` | error | pooled sample (`pool_id` not `n/a`) without a `Demultiplexing` object |
| `SEQ_DEMULTIPLEXING_POOL_MISMATCH` | error | `Demultiplexing.PoolID` differs from `pool_id`, or `Demultiplexing` on an unpooled sample |
| `SEQ_LANE_MIXED` | error | a library with FASTQs both with and without `lane-` |
| `COHORTS_TSV_MISSING` | error | files in `cohort-<label>/` but no `cohorts.tsv` |
| `COHORT_DIRECTORY_MISMATCH` | error | filename `cohort-` entity missing or differs from its directory |
| `COHORT_DIRECTORY_MISSING` | warning | a `cohort_id` in `cohorts.tsv` with no matching directory |
| `SEQ_DERIVATIVE_SUBJECT_OR_COHORT` | error | a seq derivative with neither or both of `sub-` and `cohort-` |

- The two `Demultiplexing` checks read a new context field, `subject.samples` (the current
  subject's rows of `samples.tsv`, added to `meta/context.yaml`). Validator 3.1.0 does not fill
  it, so it skips these rules (it does not fail them). The validator change is ~20 lines:
  `planning/omics/validator/subject-samples-context.patch` (against tag `3.1.0`). Tested with
  that patch applied.
- The other checks use only existing context and work with stock 3.1.0. Derivative checks need
  `--recursive`, and `--json` output omits derivative results.
- The validator evaluates rules on directories too, so path selectors must match files only.
- Entities in the context are keyed by short names (`sub`, `lane`), not long names. Existing
  upstream checks in `checks/channels.yaml` use `"acquisition" in entities`, which never
  matches.
- Not checkable with the expression language: that every `cohort-<label>/` directory is listed
  in `cohorts.tsv` (no directory listing), and that every lane of a library has the same reads.

## 10. Deliverables

1. Settle the open questions above (issue or discussion with maintainers).
2. Schema: `src/schema/objects/{datatypes,entities,suffixes,extensions,metadata,columns}.yaml`,
   `src/schema/rules/files/raw/seq.yaml`, sidecar and tabular rules.
3. Spec page: `src/modality-specific-files/single-cell-rna-sequencing.md` and `mkdocs.yml` nav.
4. Example datasets: use cases 1, 2 and 4 (tiny FASTQs) for `bids-examples`.
5. Validator support via the schema; test against the examples.
