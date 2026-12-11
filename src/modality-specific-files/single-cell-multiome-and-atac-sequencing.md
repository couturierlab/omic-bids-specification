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
the `seq/` data type, the `sample-<label>`, `lib-<label>`, `read-<label>` and
`lane-<index>` entities, pooled libraries and the `Demultiplexing` object,
the required Samples file, and the layout of derivatives
(native outputs in `.source/`, merged data in `cohort-<label>/`).

The following are out of scope:

-   Plate-based and combinatorial-indexing ATAC protocols (for example, sci-ATAC-seq),
    and bulk ATAC sequencing.

-   Downstream analysis objects, such as Signac or ArchR projects, motif matrices or
    gene-activity matrices.

## Single-cell multiome and ATAC data

<!--
This block generates a filename templates.
The inputs for this macro can be found in the directory
  src/schema/rules/files/raw
and a guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_filename_template("raw", datatypes=["seq"], suffixes=["multiome", "scatac"]) }}

### Modality suffixes

The suffix identifies the assay, and the [`lib-<label>`](../appendices/entities.md#lib)
entity the library within it.
Both libraries of a multiome experiment use the `multiome` suffix,
so that they are recognized as one experiment.

<!--
This block generates a suffix table.
The definitions of these fields can be found in
  src/schema/objects/suffixes.yaml
and a guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_suffix_table(["multiome", "scatac"]) }}

### Library types

This section adds the `atac` value (chromatin accessibility library) to the
[`lib-<label>`](../appendices/entities.md#lib) entity.
Each assay allows the following library types:

| Suffix     | Allowed `lib-<label>` values |
| ---------- | ---------------------------- |
| `scrna`    | `gex`                        |
| `multiome` | `gex`, `atac`                |
| `scatac`   | `atac`                       |

### Reads

ATAC libraries are usually sequenced as `R1` (genomic read 1), `R2` (cell barcode),
`R3` (genomic read 2) and one or two index reads (`I1`, `I2`),
as named by the sequencer's demultiplexing software.
Each read MUST be stored in its own file, with the
[`read-<label>`](../appendices/entities.md#read) entity.
The `ReadStructure` field of the sidecar gives the length of each read.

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
            "sub-01_ses-01_sample-ctx01_lib-atac_multiome.json": "",
            "sub-01_ses-01_sample-ctx01_lib-atac_read-I1_multiome.fastq.gz": "",
            "sub-01_ses-01_sample-ctx01_lib-atac_read-R1_multiome.fastq.gz": "",
            "sub-01_ses-01_sample-ctx01_lib-atac_read-R2_multiome.fastq.gz": "",
            "sub-01_ses-01_sample-ctx01_lib-atac_read-R3_multiome.fastq.gz": "",
            "sub-01_ses-01_sample-ctx01_lib-gex_multiome.json": "",
            "sub-01_ses-01_sample-ctx01_lib-gex_read-I1_multiome.fastq.gz": "",
            "sub-01_ses-01_sample-ctx01_lib-gex_read-I2_multiome.fastq.gz": "",
            "sub-01_ses-01_sample-ctx01_lib-gex_read-R1_multiome.fastq.gz": "",
            "sub-01_ses-01_sample-ctx01_lib-gex_read-R2_multiome.fastq.gz": "",
            },
         },
      },
   "sub-02": {
      "ses-01": {
         "seq": {
            "sub-02_ses-01_sample-ctx01_lib-atac_read-I1_scatac.fastq.gz": "",
            "sub-02_ses-01_sample-ctx01_lib-atac_read-R1_scatac.fastq.gz": "",
            "sub-02_ses-01_sample-ctx01_lib-atac_read-R2_scatac.fastq.gz": "",
            "sub-02_ses-01_sample-ctx01_lib-atac_read-R3_scatac.fastq.gz": "",
            "sub-02_ses-01_sample-ctx01_lib-atac_scatac.json": "",
            },
         },
      },
   }
) }}

## Single-cell multiome and ATAC metadata (sidecar JSON)

As for single-cell RNA sequencing, one sidecar applies to all reads and lanes of a library.
In multiome data, fields shared by both libraries are repeated in each library's sidecar,
because a sample-level and a library-level sidecar MUST NOT both exist in the same directory.

<!-- This block generates a metadata table.
These tables are defined in
  src/schema/rules/sidecars
The definitions of the fields specified in these tables may be found in
  src/schema/objects/metadata.yaml
A guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_sidecar_table("seq.MultiomeScatacLibrary") }}

The sequencer fields (`Manufacturer`, `ManufacturersModelName`, `SoftwareVersions`)
of the [Single-cell RNA Sequencing](single-cell-rna-sequencing.md#hardware-information)
section also apply.

Example (`sub-01_ses-01_sample-ctx01_lib-atac_multiome.json`):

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
                sub-<label>[_ses-<label>]_sample-<label>[_acq-<label>]_lib-atac[_run-<index>][_desc-<label>]_fragments.<tsv.gz|tsv.gz.tbi|json>
                sub-<label>[_ses-<label>]_sample-<label>[_acq-<label>]_lib-atac[_run-<index>][_desc-<label>]_peaks.<bed|json>
                sub-<label>[_ses-<label>]_sample-<label>[_acq-<label>]_lib-atac[_run-<index>][_desc-<label>]_peakannotation.<tsv|json>
                sub-<label>[_ses-<label>]_sample-<label>[_acq-<label>]_lib-atac[_run-<index>][_desc-<label>]_cutsites.<bw|json>
```

### Files covering several libraries

The `lib-<label>` entity is OPTIONAL on count matrices (`counts`), cell tables (`cells`)
and quality-control tables (`qc`).
A file without `lib-<label>` covers all libraries of the sample:
for example, a multiome count matrix holding both gene and peak features,
or a cell table with metrics from both libraries.
A file about a single library MUST carry `lib-<label>`.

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

Cell Ranger ARC (`cellranger-arc count`) outputs map to BIDS files as follows:

| Cell Ranger ARC output (`outs/`)                       | BIDS file                                      |
| ------------------------------------------------------ | ---------------------------------------------- |
| `raw_feature_bc_matrix.h5`                             | `*_desc-raw_counts.h5` (no `lib-<label>`)      |
| `filtered_feature_bc_matrix.h5`                        | `*_desc-filtered_counts.h5` (no `lib-<label>`) |
| `gex_possorted_bam.bam`, `gex_possorted_bam.bam.bai`   | `*_lib-gex_alignment.bam`, `.bam.bai`          |
| `atac_possorted_bam.bam`, `atac_possorted_bam.bam.bai` | `*_lib-atac_alignment.bam`, `.bam.bai`         |
| `gex_molecule_info.h5`                                 | `*_lib-gex_molecules.h5`                       |
| `atac_fragments.tsv.gz`, `atac_fragments.tsv.gz.tbi`   | `*_lib-atac_fragments.tsv.gz`, `.tsv.gz.tbi`   |
| `atac_peaks.bed`                                       | `*_lib-atac_peaks.bed`                         |
| `atac_peak_annotation.tsv`                             | `*_lib-atac_peakannotation.tsv`                |
| `atac_cut_sites.bigwig`                                | `*_lib-atac_cutsites.bw`                       |
| `per_barcode_metrics.csv`                              | `*_cells.tsv` (converted, no `lib-<label>`)    |
| `summary.csv`                                          | `*_qc.tsv` (converted, no `lib-<label>`)       |
| `web_summary.html`, `cloupe.cloupe`, `analysis/`       | (`.source/` only)                              |

and Cell Ranger ATAC (`cellranger-atac count`) outputs as follows:

| Cell Ranger ATAC output (`outs/`)                | BIDS file                                    |
| ------------------------------------------------ | -------------------------------------------- |
| `raw_peak_bc_matrix.h5`                          | `*_lib-atac_desc-raw_counts.h5`              |
| `filtered_peak_bc_matrix.h5`                     | `*_lib-atac_desc-filtered_counts.h5`         |
| `possorted_bam.bam`, `possorted_bam.bam.bai`     | `*_lib-atac_alignment.bam`, `.bam.bai`       |
| `fragments.tsv.gz`, `fragments.tsv.gz.tbi`       | `*_lib-atac_fragments.tsv.gz`, `.tsv.gz.tbi` |
| `peaks.bed`                                      | `*_lib-atac_peaks.bed`                       |
| `singlecell.csv`                                 | `*_lib-atac_cells.tsv` (converted)           |
| `summary.csv`                                    | `*_lib-atac_qc.tsv` (converted)              |
| `web_summary.html`, `cloupe.cloupe`, `analysis/` | (`.source/` only)                            |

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
                  "sub-01_ses-01_sample-ctx01_cells.tsv": "",
                  "sub-01_ses-01_sample-ctx01_desc-filtered_counts.h5": "-> .source/.../filtered_feature_bc_matrix.h5",
                  "sub-01_ses-01_sample-ctx01_desc-filtered_counts.json": "",
                  "sub-01_ses-01_sample-ctx01_desc-raw_counts.h5": "-> .source/.../raw_feature_bc_matrix.h5",
                  "sub-01_ses-01_sample-ctx01_desc-raw_counts.json": "",
                  "sub-01_ses-01_sample-ctx01_lib-atac_alignment.bam": "-> .source/.../atac_possorted_bam.bam",
                  "sub-01_ses-01_sample-ctx01_lib-atac_alignment.bam.bai": "-> .source/.../atac_possorted_bam.bam.bai",
                  "sub-01_ses-01_sample-ctx01_lib-atac_alignment.json": "",
                  "sub-01_ses-01_sample-ctx01_lib-atac_cutsites.bw": "-> .source/.../atac_cut_sites.bigwig",
                  "sub-01_ses-01_sample-ctx01_lib-atac_fragments.json": "",
                  "sub-01_ses-01_sample-ctx01_lib-atac_fragments.tsv.gz": "-> .source/.../atac_fragments.tsv.gz",
                  "sub-01_ses-01_sample-ctx01_lib-atac_fragments.tsv.gz.tbi": "-> .source/.../atac_fragments.tsv.gz.tbi",
                  "sub-01_ses-01_sample-ctx01_lib-atac_peakannotation.tsv": "-> .source/.../atac_peak_annotation.tsv",
                  "sub-01_ses-01_sample-ctx01_lib-atac_peaks.bed": "-> .source/.../atac_peaks.bed",
                  "sub-01_ses-01_sample-ctx01_lib-gex_alignment.bam": "-> .source/.../gex_possorted_bam.bam",
                  "sub-01_ses-01_sample-ctx01_lib-gex_alignment.bam.bai": "-> .source/.../gex_possorted_bam.bam.bai",
                  "sub-01_ses-01_sample-ctx01_lib-gex_alignment.json": "",
                  "sub-01_ses-01_sample-ctx01_lib-gex_molecules.h5": "-> .source/.../gex_molecule_info.h5",
                  "sub-01_ses-01_sample-ctx01_qc.tsv": "",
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
