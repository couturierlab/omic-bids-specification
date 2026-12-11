# Extending BIDS to omics and in vitro electrophysiology: roadmap

Status: planning draft (branch `omics-extension`). Not part of the rendered specification.

## Goal

Make it possible to organize single-cell, spatial, proteomic and multi-electrode array (MEA)
data with the same subject / session / sample structure BIDS already uses, so these data can
sit beside imaging and electrophysiology from the same subjects and samples.

## Guiding principles

1. **One BEP per data family, delivered one at a time.** Each BEP should be reviewable and
   mergeable on its own.
2. **No hidden dependencies.** A BEP may only depend on (a) the current core specification or
   (b) an earlier BEP in this family that it explicitly *extends* (e.g. Trekker on top of
   scRNA-seq). Independent BEPs must not need each other.
3. **Reuse before invent.** Reuse existing BIDS machinery wherever it fits:
   - `sample-<label>` entity and `samples.tsv` (with `derived_from`), added by the microscopy BEP;
   - `channels.tsv` / `electrodes.tsv` / `events.tsv` / `coordsystem.json` from EEG/iEEG;
   - the `micr` datatype and its coordinate conventions for any image-based data;
   - the Genetic Descriptor (`Genetics` in `dataset_description.json`) for pointers to
     controlled-access genetic data.
4. **Raw data in BIDS, processed data in derivatives.** For sequencing, raw = demultiplexed
   FASTQ; count matrices, BAMs, fragments files and cell coordinates are derivatives.
5. **Align with community standards, don't compete with them.** Link to or reuse vocabularies and
   formats already accepted in each field (see "Prior art" in each outline).

## The BEP family

| # | Working title | Builds on | Can start independently? |
|---|---------------|-----------|--------------------------|
| A | Single-cell / single-nucleus RNA sequencing | core only | yes, **proposed first** |
| B | Single-cell multiome (gene expression + ATAC) | A | after A's design settles |
| C | Trekker single-cell spatial transcriptomics | A (and B for multiome input) | after A |
| D | Spatial transcriptomics (sequencing- and imaging-based) | core (+ `micr`) | yes |
| E | Proteomics (mass spectrometry, affinity, multiplexed imaging) | core (+ `micr`) | yes |
| F | Multi-electrode array (MEA) electrophysiology | core (EEG/iEEG conventions) | yes, can run in parallel with A |

```text
core BIDS ──┬── A scRNA-seq ──┬── B multiome
            │                 └── C Trekker (accepts A or B as input)
            ├── D spatial transcriptomics   (uses micr for images)
            ├── E proteomics                (uses micr for imaging proteomics)
            └── F MEA electrophysiology     (uses EEG/iEEG sidecars)
```

### Why A first

A sets the conventions B and C reuse: how sequencing libraries, reads and lanes appear in file
names, how sample preparation is described, and how pooled (multiplexed) libraries are handled.
Settling those once avoids three slightly different answers later.

F (MEA) shares none of these questions and is closest to existing BIDS, so it can be developed in
parallel by anyone who wants to.

## Cross-cutting questions (decide during A, reuse after)

1. **Datatype granularity.** *Decided:* one shared sequencing datatype `seq/`, with the assay
   given by the suffix (`_scrna`, ...). B and C extend it rather than adding folders.
2. **Library identity.** *Decided:* the suffix names the library type (`scrna`, `scatac`,
   `sb`); `lib-<index>` (REQUIRED) names the reaction (GEM well, Flex probe-barcode
   partition), shared by all libraries of that reaction. A multiome or Trekker reaction is
   several libraries with the same `sample-` and `lib-`. Aligned reads keep the raw suffix
   (`_scrna.bam`).
3. **Reads, lanes and runs.** *Decided:* `read-` entity, required on FASTQs. `run-<index>`
   OPTIONAL, for sequencing runs of one library (re-sequencing). `lane-<index>` OPTIONAL, for
   reads of a run kept split by lane.
4. **Pooled libraries.** *Decided:* pooled FASTQs live in `sourcedata/` (like DICOM); raw data
   are per-subject demultiplexed FASTQs; `pool_id` in `samples.tsv` plus a sidecar
   `Demultiplexing` object record where they came from.
   Merged multi-donor derivatives go in `cohort-<label>/` folders at the derivative root.
5. **Non-human and in vitro subjects.** Cell lines, organoids and cultures (common for MEA and
   scRNA-seq). Check how far `participants.tsv` (`species`, `strain`) and `samples.tsv`
   (`sample_type` already includes `cell line`, `in vitro differentiated cells`, `organoid`)
   already cover this.
6. **Privacy.** Raw reads contain genetic information. Raw FASTQ files will often need
   controlled access; the spec should allow a dataset to contain derivatives only, with a
   Genetic Descriptor pointing to where the raw reads are stored.
7. **Ontologies.** Prefer CURIEs from UBERON (tissue), CL (cell type), EFO (assay),
   NCBITaxon (species), MONDO (disease) in `samples.tsv` and sidecars.

## Process

1. Draft each outline in this folder (`bep-<letter>-<name>.md`).
2. Before submitting anything, check the current list of BIDS Extension Proposals for overlapping
   work (e.g. upstream microelectrode electrophysiology work for F) and contact those teams.
3. Turn a settled outline into a Google Doc BEP draft per the BIDS extension process, then into
   schema changes (`src/schema/`) plus a spec page (`src/modality-specific-files/`) and example
   datasets for `bids-examples`.

## Outlines

- [A: Single-cell / single-nucleus RNA-seq](bep-a-scrnaseq.md): drafted (schema, spec page,
  validator checks, derivatives). Remaining: Q6 (controlled access, left to maintainers) and
  `bids-examples` datasets from a real dataset.
  - Schema draft in `src/schema/`; example dataset in [`examples/scrna/`](examples/scrna/)
- [B: Single-cell multiome](bep-b-multiome.md): drafted (schema, spec page, checks,
  example in [`examples/multiome/`](examples/multiome/)).
- [C: Trekker spatial barcoding](bep-c-trekker.md): drafted (schema, spec page, checks,
  example in [`examples/trekker/`](examples/trekker/)). Open: bead-file format (C1),
  ambiguous positions (C2), Flex per-sample FASTQs (C4).
- D to F: stubs to be written one at a time
