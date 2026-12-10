# Example scRNA-seq dataset (draft seq BEP)

Minimal example for the draft single-cell RNA sequencing extension
(see `planning/omics/bep-a-scrnaseq.md`).

- `sub-01`: one tissue sample (`sample-ctx`) dissociated into nuclei (`sample-ctx01`),
  one gene-expression library (`lib-gex`) with reads R1, R2, I1 and I2.
- `sub-02`, `sub-03`: two donors hashed into one pooled library (`pool-p01`).
  The pooled reads are kept in `sourcedata/seq/pool-p01/`; the raw data are the
  per-donor demultiplexed FASTQs, described by the `Demultiplexing` sidecar object.
- `derivatives/cellranger`: per-sample count matrix and cell table, plus a merged
  matrix for all donors in `cohort-all/`, with membership listed in `cohorts.tsv`.

All FASTQ files contain a single dummy read, and the `.h5` / `.h5ad` files are text
placeholders, not real HDF5 files. They exist only to exercise the file-naming and metadata rules.
