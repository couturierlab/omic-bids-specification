# Example scRNA-seq dataset (draft seq BEP)

Minimal example for the draft single-cell RNA sequencing extension
(see `planning/omics/bep-a-scrnaseq.md`).

- `sub-01`: one tissue sample (`sample-ctx`) dissociated into nuclei (`sample-ctx01`),
  one gene-expression library (`lib-gex`) with reads R1, R2, I1 and I2.
- `sub-02`, `sub-03`: two donors hashed into one pooled library (`pool-p01`).
  The pooled reads are kept in `sourcedata/seq/pool-p01/`; the raw data are the
  per-donor demultiplexed FASTQs, described by the `Demultiplexing` sidecar object.
- `derivatives/cellranger`: `cellranger count` outputs. The native `outs/` folders are in
  hidden `sub-*/ses-01/seq/.source/<run-id>/` directories; the BIDS-named raw/filtered count
  matrices, alignments and molecule info under `sub-*/` are relative symlinks into them. `qc.tsv` (from `metrics_summary.csv`) and
  `cells.tsv` are converted files. Also a merged matrix for all donors in `cohort-all/`, with
  membership listed in `cohorts.tsv`.
- `derivatives/cellbender`: CellBender `remove-background` run on Cell Ranger's raw matrices,
  laid out the same way (native outputs in `seq/.source/`, symlinked `desc-denoised` and
  `desc-denoisedfiltered` count matrices, converted `cells.tsv` with `cell_probability`).

All FASTQ files contain a single dummy read, and the `.h5` / `.h5ad` / `.bam` files are text
placeholders, not real HDF5 files. They exist only to exercise the file-naming and metadata rules.
