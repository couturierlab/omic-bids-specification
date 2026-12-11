# Single-cell Multiome and ATAC Sequencing

!!! warning "Draft"

    This page is a draft of a BIDS Extension Proposal (BEP) and is not part of the released
    specification.

This section covers droplet-based single-cell chromatin accessibility sequencing (scATAC-seq)
and single-cell multiome data, in which a gene-expression library and a chromatin
accessibility (ATAC) library are prepared from the same nuclei
(for example, 10x Genomics Single Cell Multiome ATAC + Gene Expression).

It builds on [Single-cell RNA Sequencing](single-cell-rna-sequencing.md).
Everything defined there applies here unless stated otherwise:
the `seq/` data type, the `sample-<label>`, `lib-<index>`, `run-<index>`, `read-<label>` and
`lane-<index>` entities, pooled libraries and the `Demultiplexing` object,
the required Samples file, and the layout of derivatives
(native outputs in `.source/`, merged data in `cohort-<label>/`).

The following are out of scope:

-   Plate-based and combinatorial-indexing ATAC protocols (for example, sci-ATAC-seq),
    and bulk ATAC sequencing.

-   Downstream analysis objects, such as Signac or ArchR projects, motif matrices or
    gene-activity matrices.

## Single-cell ATAC data

<!--
This block generates a filename templates.
The inputs for this macro can be found in the directory
  src/schema/rules/files/raw
and a guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_filename_template("raw", datatypes=["seq"], suffixes=["scatac"]) }}

### Modality suffixes

Each raw suffix names the assay of one library.
ATAC libraries use the `scatac` suffix, whether they come from a standalone single-cell ATAC
experiment or from a multiome experiment.

<!--
This block generates a suffix table.
The definitions of these fields can be found in
  src/schema/objects/suffixes.yaml
and a guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_suffix_table(["scatac"]) }}

### Multiome experiments

A multiome experiment is stored as two libraries of the same sample:
a gene-expression library with the `scrna` suffix
(as defined in [Single-cell RNA Sequencing](single-cell-rna-sequencing.md))
and an ATAC library with the `scatac` suffix.
Both libraries are prepared from the same reaction, so they MUST share the
`sub-<label>`, `ses-<label>`, `sample-<label>`, `acq-<label>` and
[`lib-<index>`](../appendices/entities.md#lib) entities;
the suffix tells them apart.
Each sidecar gives in `AssayType` the assay its library was prepared with,
which for both libraries is the multiome assay.

### Reads

ATAC libraries have two genomic reads, a cell barcode read and one or two sample index
reads.
Their labels depend on the software and settings that wrote the FASTQ files:
10x Genomics tools write them as `R1` (genomic), `R2` (cell barcode), `R3` (genomic) and `I1`,
while other configurations can write the cell barcode as an index read (`I2`).
Each read MUST be stored in its own file, with the
[`read-<label>`](../appendices/entities.md#read) entity, labeled as the software wrote it.
The `ReadStructure` field of the sidecar gives the length of each read,
and `ReadContents` what each read holds.

For example, one multiome experiment (`sub-01`) and one standalone scATAC experiment
(`sub-02`):

<!-- This block generates a file tree.
A guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_filetree_example(
   {
   "participants.tsv": "",
   "samples.tsv": "",
   "sub-01": {
      "ses-01": {
         "seq": {
            "sub-01_ses-01_sample-ctx01_lib-1_read-I1_scatac.fastq.gz": "",
            "sub-01_ses-01_sample-ctx01_lib-1_read-R1_scatac.fastq.gz": "",
            "sub-01_ses-01_sample-ctx01_lib-1_read-R2_scatac.fastq.gz": "",
            "sub-01_ses-01_sample-ctx01_lib-1_read-R3_scatac.fastq.gz": "",
            "sub-01_ses-01_sample-ctx01_lib-1_scatac.json": "",
            "sub-01_ses-01_sample-ctx01_lib-1_read-I1_scrna.fastq.gz": "",
            "sub-01_ses-01_sample-ctx01_lib-1_read-I2_scrna.fastq.gz": "",
            "sub-01_ses-01_sample-ctx01_lib-1_read-R1_scrna.fastq.gz": "",
            "sub-01_ses-01_sample-ctx01_lib-1_read-R2_scrna.fastq.gz": "",
            "sub-01_ses-01_sample-ctx01_lib-1_scrna.json": "",
            },
         },
      },
   "sub-02": {
      "ses-01": {
         "seq": {
            "sub-02_ses-01_sample-ctx01_lib-1_read-I1_scatac.fastq.gz": "",
            "sub-02_ses-01_sample-ctx01_lib-1_read-R1_scatac.fastq.gz": "",
            "sub-02_ses-01_sample-ctx01_lib-1_read-R2_scatac.fastq.gz": "",
            "sub-02_ses-01_sample-ctx01_lib-1_read-R3_scatac.fastq.gz": "",
            "sub-02_ses-01_sample-ctx01_lib-1_scatac.json": "",
            },
         },
      },
   }
) }}

## Single-cell ATAC metadata (sidecar JSON)

As for single-cell RNA sequencing, one sidecar applies to all reads and lanes of a library.

<!-- This block generates a metadata table.
These tables are defined in
  src/schema/rules/sidecars
The definitions of the fields specified in these tables may be found in
  src/schema/objects/metadata.yaml
A guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_sidecar_table("seq.ScatacLibrary") }}

The sequencer fields (`Manufacturer`, `ManufacturersModelName`, `SoftwareVersions`)
of the [Single-cell RNA Sequencing](single-cell-rna-sequencing.md#hardware-information)
section also apply.

Example (`sub-01_ses-01_sample-ctx01_lib-1_scatac.json`):

```JSON
{
    "AssayType": "10x Genomics Chromium Single Cell Multiome ATAC + Gene Expression",
    "CellOrNucleus": "nucleus",
    "Manufacturer": "Illumina",
    "ManufacturersModelName": "NovaSeq X",
    "LibraryKitName": "Chromium Next GEM Single Cell Multiome ATAC + Gene Expression Reagent Bundle",
    "LibraryKitVersion": "v1",
    "ReadStructure": {
        "R1": 50,
        "I1": 8,
        "R2": 24,
        "R3": 49
    },
    "ReadContents": {
        "R1": ["genomic DNA"],
        "I1": ["sample index"],
        "R2": ["cell barcode"],
        "R3": ["genomic DNA"]
    },
    "TargetCellCount": 8000
}
```

## Derivatives

Derivatives follow the layout described for
[single-cell RNA sequencing](single-cell-rna-sequencing.md#derivatives):
one derivative dataset per tool, native outputs MAY be kept in a hidden `.source/` directory
next to the BIDS files, and BIDS-named files MAY be symbolic links to them.

Template (in addition to the files defined for single-cell RNA sequencing):

```Text
<pipeline_name>/
    sub-<label>/
        [ses-<label>/]
            seq/
                sub-<label>[_ses-<label>]_sample-<label>[_acq-<label>]_lib-<index>[_run-<index>][_desc-<label>]_scatac.<bam|bam.bai|cram|cram.crai|json>
                sub-<label>[_ses-<label>]_sample-<label>[_acq-<label>]_lib-<index>[_run-<index>][_desc-<label>]_fragments.<tsv.gz|tsv.gz.tbi|json>
                sub-<label>[_ses-<label>]_sample-<label>[_acq-<label>]_lib-<index>[_run-<index>][_desc-<label>]_peaks.<bed|json>
                sub-<label>[_ses-<label>]_sample-<label>[_acq-<label>]_lib-<index>[_run-<index>][_desc-<label>]_peakannotation.<tsv|json>
                sub-<label>[_ses-<label>]_sample-<label>[_acq-<label>]_lib-<index>[_run-<index>][_desc-<label>]_cutsites.<bw|json>
```

### Files covering several libraries

Aligned ATAC reads keep the `scatac` suffix
(see [Alignments](single-cell-rna-sequencing.md#alignments)),
so the gene-expression and ATAC alignments of one multiome reaction are
`*_lib-<index>_scrna.bam` and `*_lib-<index>_scatac.bam`.
Fragments, peaks, peak annotations and cut sites come from ATAC libraries only.

Count matrices (`counts`), cell tables (`cells`) and quality-control tables (`qc`)
of a multiome reaction MAY cover both libraries:
for example, a count matrix holding both gene and peak features,
or a cell table with metrics from both libraries.
The `FeatureTypes` field of a count matrix's sidecar says which features it holds
(`["Gene Expression", "Peaks"]` for a joint matrix, `["Peaks"]` for a peak matrix).
`IncludeIntrons` and `AmbientRNARemoved` apply to gene-expression features only.

In multiome data, the gene-expression and ATAC libraries use different barcode sequences,
paired by a fixed translation table.
In a cell table, `cell_id` SHOULD be the gene-expression barcode, and the `atac_barcode`
column SHOULD give the paired ATAC barcode.

### ATAC fragments

A fragments file (`fragments.tsv.gz`) lists one unique fragment per row, with the columns
chromosome, start, end, cell barcode and number of supporting read pairs.
It MUST be block-gzipped (BGZF) and coordinate-sorted, and SHOULD be accompanied by a
tabix index (`fragments.tsv.gz.tbi`).
Lines starting with `#` are comments.

### Peaks

Peaks (`peaks.bed`) are the regions of accessible chromatin called from an ATAC library,
in BED format.
A peak annotation table (`peakannotation.tsv`) assigns peaks to nearby genes.

### Cut sites

A cut-site track (`cutsites.bw`) gives the genome-wide coverage of transposase cut sites,
in bigWig format.

### Metadata

<!-- This block generates a metadata table.
These tables are defined in
  src/schema/rules/sidecars
The definitions of the fields specified in these tables may be found in
  src/schema/objects/metadata.yaml
A guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_sidecar_table("derivatives.common_derivatives.SeqAtac") }}

### Cell Ranger ARC and Cell Ranger ATAC outputs

Cell Ranger ARC (`cellranger-arc count`) outputs for one reaction (`lib-1`) map to BIDS files as follows:

| Cell Ranger ARC output (`outs/`)                       | BIDS file                                 |
| ------------------------------------------------------ | ----------------------------------------- |
| `raw_feature_bc_matrix.h5`                             | `*_lib-1_desc-raw_counts.h5`              |
| `filtered_feature_bc_matrix.h5`                        | `*_lib-1_desc-filtered_counts.h5`         |
| `gex_possorted_bam.bam`, `gex_possorted_bam.bam.bai`   | `*_lib-1_scrna.bam`, `.bam.bai`           |
| `atac_possorted_bam.bam`, `atac_possorted_bam.bam.bai` | `*_lib-1_scatac.bam`, `.bam.bai`          |
| `gex_molecule_info.h5`                                 | `*_lib-1_molecules.h5`                    |
| `atac_fragments.tsv.gz`, `atac_fragments.tsv.gz.tbi`   | `*_lib-1_fragments.tsv.gz`, `.tsv.gz.tbi` |
| `atac_peaks.bed`                                       | `*_lib-1_peaks.bed`                       |
| `atac_peak_annotation.tsv`                             | `*_lib-1_peakannotation.tsv`              |
| `atac_cut_sites.bigwig`                                | `*_lib-1_cutsites.bw`                     |
| `per_barcode_metrics.csv`                              | `*_lib-1_cells.tsv` (converted)           |
| `summary.csv`                                          | `*_lib-1_qc.tsv` (converted)              |
| `web_summary.html`, `cloupe.cloupe`, `analysis/`       | (`.source/` only)                         |

and Cell Ranger ATAC (`cellranger-atac count`) outputs as follows:

| Cell Ranger ATAC output (`outs/`)                | BIDS file                                 |
| ------------------------------------------------ | ----------------------------------------- |
| `raw_peak_bc_matrix.h5`                          | `*_lib-1_desc-raw_counts.h5`              |
| `filtered_peak_bc_matrix.h5`                     | `*_lib-1_desc-filtered_counts.h5`         |
| `possorted_bam.bam`, `possorted_bam.bam.bai`     | `*_lib-1_scatac.bam`, `.bam.bai`          |
| `fragments.tsv.gz`, `fragments.tsv.gz.tbi`       | `*_lib-1_fragments.tsv.gz`, `.tsv.gz.tbi` |
| `peaks.bed`                                      | `*_lib-1_peaks.bed`                       |
| `singlecell.csv`                                 | `*_lib-1_cells.tsv` (converted)           |
| `summary.csv`                                    | `*_lib-1_qc.tsv` (converted)              |
| `web_summary.html`, `cloupe.cloupe`, `analysis/` | (`.source/` only)                         |

For example, a Cell Ranger ARC derivative for one multiome sample:

<!-- This block generates a file tree.
A guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_filetree_example(
   {
   "derivatives": {
      "cellranger-arc": {
         "dataset_description.json": "",
         "sub-01": {
            "ses-01": {
               "seq": {
                  ".source": {
                     "sub-01_ses-01_sample-ctx01": {
                        "outs": {},
                        },
                     },
                  "sub-01_ses-01_sample-ctx01_lib-1_cells.tsv": "",
                  "sub-01_ses-01_sample-ctx01_lib-1_desc-filtered_counts.h5": "-> .source/.../filtered_feature_bc_matrix.h5",
                  "sub-01_ses-01_sample-ctx01_lib-1_desc-filtered_counts.json": "",
                  "sub-01_ses-01_sample-ctx01_lib-1_desc-raw_counts.h5": "-> .source/.../raw_feature_bc_matrix.h5",
                  "sub-01_ses-01_sample-ctx01_lib-1_desc-raw_counts.json": "",
                  "sub-01_ses-01_sample-ctx01_lib-1_scatac.bam": "-> .source/.../atac_possorted_bam.bam",
                  "sub-01_ses-01_sample-ctx01_lib-1_scatac.bam.bai": "-> .source/.../atac_possorted_bam.bam.bai",
                  "sub-01_ses-01_sample-ctx01_lib-1_scatac.json": "",
                  "sub-01_ses-01_sample-ctx01_lib-1_cutsites.bw": "-> .source/.../atac_cut_sites.bigwig",
                  "sub-01_ses-01_sample-ctx01_lib-1_fragments.json": "",
                  "sub-01_ses-01_sample-ctx01_lib-1_fragments.tsv.gz": "-> .source/.../atac_fragments.tsv.gz",
                  "sub-01_ses-01_sample-ctx01_lib-1_fragments.tsv.gz.tbi": "-> .source/.../atac_fragments.tsv.gz.tbi",
                  "sub-01_ses-01_sample-ctx01_lib-1_peakannotation.tsv": "-> .source/.../atac_peak_annotation.tsv",
                  "sub-01_ses-01_sample-ctx01_lib-1_peaks.bed": "-> .source/.../atac_peaks.bed",
                  "sub-01_ses-01_sample-ctx01_lib-1_scrna.bam": "-> .source/.../gex_possorted_bam.bam",
                  "sub-01_ses-01_sample-ctx01_lib-1_scrna.bam.bai": "-> .source/.../gex_possorted_bam.bam.bai",
                  "sub-01_ses-01_sample-ctx01_lib-1_scrna.json": "",
                  "sub-01_ses-01_sample-ctx01_lib-1_molecules.h5": "-> .source/.../gex_molecule_info.h5",
                  "sub-01_ses-01_sample-ctx01_lib-1_qc.tsv": "",
                  },
               },
            },
         },
      },
   }
) }}

`cells.tsv` example, converted from `per_barcode_metrics.csv`:

```tsv
cell_id	participant_id	session_id	sample_id	atac_barcode	gex_umis_count	atac_fragments
AAACAGCCAAACAACA-1	sub-01	ses-01	sample-ctx01	ACAGCGGGTAGCTTTG-1	4210	9876
```
