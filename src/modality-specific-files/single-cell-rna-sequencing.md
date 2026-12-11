# Single-cell RNA Sequencing

!!! warning "Draft"

    This page is a draft of a BIDS Extension Proposal (BEP) and is not part of the released
    specification. Points still under discussion are listed in
    [Open questions](#open-questions).

This section covers droplet-based single-cell (scRNA-seq) and single-nucleus (snRNA-seq)
RNA sequencing, such as 10x Genomics 3' and 5' gene expression.
Data are stored in the `seq/` [data type](../glossary.md#data_type-common_principles)
directory, which is shared by sequencing-based modalities;
the assay is identified by the [suffix](../glossary.md#suffix-common_principles) (`scrna`).

This section covers gene-expression libraries only.
The following are out of scope here:

-   Feature-barcode libraries (cell hashing, antibody capture, CRISPR guides) as raw data.
    Hashing reads used to demultiplex a pool are kept in `sourcedata/`
    (see [Pooled libraries](#pooled-libraries)).

-   Single-cell multiome (gene expression and chromatin accessibility) and
    spatial transcriptomics.

-   Plate-based, full-length protocols (for example, Smart-seq) and bulk RNA sequencing.

-   Sequencer run folders and BCL files.

## Single-cell RNA sequencing data

<!--
This block generates a filename templates.
The inputs for this macro can be found in the directory
  src/schema/rules/files/raw
and a guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_filename_template("raw", datatypes=["seq"], suffixes=["scrna"]) }}

### File formats

Reads MUST be stored as gzip-compressed [FASTQ](https://en.wikipedia.org/wiki/FASTQ_format)
files (`.fastq.gz`), one file per read, as produced by the sequencer's demultiplexing software
(for example, Illumina BCL Convert).

Files MAY be kept split by sequencer lane, as the demultiplexing software writes them,
or concatenated across lanes (see the [`lane-<index>`](#filename-entities) entity).

### Modality suffixes

<!--
This block generates a suffix table.
The definitions of these fields can be found in
  src/schema/objects/suffixes.yaml
and a guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_suffix_table(["scrna"]) }}

### Filename entities

The [`sample-<label>`](../appendices/entities.md#sample) entity is REQUIRED.
Each library is prepared from a physical sample described in the
[Samples file](#required-samples-file).
A cell or nucleus suspension made by dissociating a tissue is its own sample,
with `derived_from` pointing at the tissue sample.

The [`lib-<label>`](../appendices/entities.md#lib) entity is REQUIRED on data files and
gives the type of sequencing library.
Its values come from a fixed list; the only value defined in this section is `gex`
(gene expression).
`lib-gex` MUST be used even when gene expression is the only library prepared from the sample.
Several libraries made from one sample share the same cell barcodes,
so the entity keeps them together under one `sample-<label>`.

The [`read-<label>`](../appendices/entities.md#read) entity is REQUIRED on FASTQ files and
names the read stored in the file: `R1`, `R2` and `R3` for sequencing reads,
`I1` and `I2` for index reads.
All reads of one library MUST share every other entity.

The [`acq-<label>`](../appendices/entities.md#acq) entity MAY be used to distinguish
libraries from the same sample made with different chemistries or protocols.

The [`run-<index>`](../appendices/entities.md#run) entity MAY be used when the same
library type is prepared more than once from the same sample with identical parameters.

The [`lane-<index>`](../appendices/entities.md#lane) entity is OPTIONAL and gives the
sequencer lane the reads were sequenced on.
If a library's reads are kept split by lane, every FASTQ file of that library MUST carry
`lane-<index>`; if they were concatenated across lanes, none of them carries it.
Lane indices start at 1 and follow the sequencer's lane numbering
(for example, `L001` in Illumina filenames becomes `lane-1`).
Splitting a library across lanes does not make separate runs:
`run-<index>` MUST NOT be used to distinguish lanes.

For example, one subject with a cortical tissue sample (`sample-ctx`) dissociated into a
nucleus suspension (`sample-ctx01`) and sequenced as a 10x gene-expression library
on two lanes:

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
            "sub-01_ses-01_sample-ctx01_lib-gex_lane-1_read-I1_scrna.fastq.gz": "",
            "sub-01_ses-01_sample-ctx01_lib-gex_lane-1_read-I2_scrna.fastq.gz": "",
            "sub-01_ses-01_sample-ctx01_lib-gex_lane-1_read-R1_scrna.fastq.gz": "",
            "sub-01_ses-01_sample-ctx01_lib-gex_lane-1_read-R2_scrna.fastq.gz": "",
            "sub-01_ses-01_sample-ctx01_lib-gex_lane-2_read-I1_scrna.fastq.gz": "",
            "sub-01_ses-01_sample-ctx01_lib-gex_lane-2_read-I2_scrna.fastq.gz": "",
            "sub-01_ses-01_sample-ctx01_lib-gex_lane-2_read-R1_scrna.fastq.gz": "",
            "sub-01_ses-01_sample-ctx01_lib-gex_lane-2_read-R2_scrna.fastq.gz": "",
            "sub-01_ses-01_sample-ctx01_lib-gex_scrna.json": "",
            },
         },
      },
   }
) }}

### Sidecar JSON files

One sidecar applies to all reads and lanes of a library, so sidecar filenames never carry
the `read-<label>` or `lane-<index>` entities.
The sidecar is RECOMMENDED to carry `lib-<label>` (`*_lib-gex_scrna.json`).
It MAY omit `lib-<label>` to apply to every library of the sample,
but a sample-level and a library-level sidecar MUST NOT both exist in the same directory,
as per the [inheritance principle](../common-principles.md#the-inheritance-principle).

### Pooled libraries

Cells from several subjects are often pooled into one library and assigned back to
their subjects afterwards, by cell hashing, by genotype, or both.
In that case:

-   The pooled reads, as they came off the sequencer, are kept in
    [`sourcedata/`](../common-principles.md#source-vs-raw-vs-derived-data),
    in the same way DICOM files are kept beside converted NIfTI files.
    The layout `sourcedata/seq/pool-<label>/` is RECOMMENDED.

-   The raw data under each `sub-<label>/` directory are the per-subject FASTQ files
    produced by demultiplexing.
    They contain only reads whose cell barcode was assigned to that subject;
    doublets and unassigned cells remain only in `sourcedata/`.

-   Each sample's pool MUST be recorded in the `pool_id` column of `samples.tsv`,
    and the `Demultiplexing` object MUST be present in the sidecar of every library from a pool.

-   Cell barcodes are unique within a pool but not across pools.

-   Hashing reads are used only for demultiplexing and stay in `sourcedata/`.

-   Genotype-based demultiplexing relies on genotype data from the subjects.
    Such data SHOULD be described with the [Genetic Descriptor](genetic-descriptor.md),
    noting any access restrictions.

For example, two subjects hashed into one pool (`pool-p01`):

<!-- This block generates a file tree.
A guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_filetree_example(
   {
   "samples.tsv": "",
   "sourcedata": {
      "seq": {
         "pool-p01": {
            "pool-p01_assignments.tsv": "",
            "pool-p01_hashtags.csv": "",
            "pool-p01_lib-gex_read-R1_scrna.fastq.gz": "",
            "pool-p01_lib-gex_read-R2_scrna.fastq.gz": "",
            "pool-p01_lib-hto_read-R1_scrna.fastq.gz": "",
            "pool-p01_lib-hto_read-R2_scrna.fastq.gz": "",
            },
         },
      },
   "sub-02": {
      "ses-01": {
         "seq": {
            "sub-02_ses-01_sample-blood01_lib-gex_read-R1_scrna.fastq.gz": "",
            "sub-02_ses-01_sample-blood01_lib-gex_read-R2_scrna.fastq.gz": "",
            "sub-02_ses-01_sample-blood01_lib-gex_scrna.json": "",
            },
         },
      },
   "sub-03": {
      "ses-01": {
         "seq": {
            "sub-03_ses-01_sample-blood01_lib-gex_read-R1_scrna.fastq.gz": "",
            "sub-03_ses-01_sample-blood01_lib-gex_read-R2_scrna.fastq.gz": "",
            "sub-03_ses-01_sample-blood01_lib-gex_scrna.json": "",
            },
         },
      },
   }
) }}

Since `sourcedata/` is not validated, its layout is only RECOMMENDED.
What is normative is that the raw files record which pool they came from (`pool_id`)
and how they were demultiplexed (`Demultiplexing`).

## Single-cell RNA sequencing metadata (sidecar JSON)

### Hardware information

<!-- This block generates a metadata table.
These tables are defined in
  src/schema/rules/sidecars
The definitions of the fields specified in these tables may be found in
  src/schema/objects/metadata.yaml
A guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_sidecar_table("seq.SeqHardware") }}

`Manufacturer` and `ManufacturersModelName` describe the sequencer, and
`SoftwareVersions` the software that produced the FASTQ files.

### Library information

<!-- This block generates a metadata table.
These tables are defined in
  src/schema/rules/sidecars
The definitions of the fields specified in these tables may be found in
  src/schema/objects/metadata.yaml
A guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_sidecar_table("seq.ScrnaLibrary") }}

The date and time of sequencing are not recorded in the sidecar.
As for other modalities, they MAY be given in the `acq_time` column of the
[Scans file](../modality-agnostic-files/data-summary-files.md#scans-file).

### Demultiplexing

The `Demultiplexing` object has the following fields:

<!-- This block generates a table describing subfields within a metadata field.
The definitions of these fields can be found in
  src/schema/objects/metadata.yaml
and a guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_subobject_table("metadata.Demultiplexing") }}

### Example sidecar JSON files

A library from a single subject (`sub-01_ses-01_sample-ctx01_lib-gex_scrna.json`):

```JSON
{
    "AssayType": "10x Genomics Chromium Single Cell 3' v3.1",
    "AssayOntologyTerm": "EFO:0009922",
    "CellOrNucleus": "nucleus",
    "Manufacturer": "Illumina",
    "ManufacturersModelName": "NovaSeq X",
    "SoftwareVersions": "BCL Convert 4.2",
    "LibraryKitName": "Chromium Next GEM Single Cell 3' Kit",
    "LibraryKitVersion": "v3.1",
    "ReadStructure": {
        "R1": 28,
        "I1": 10,
        "I2": 10,
        "R2": 90
    },
    "TargetCellCount": 10000
}
```

A library demultiplexed from a hashed pool (`sub-02_ses-01_sample-blood01_lib-gex_scrna.json`):

```JSON
{
    "AssayType": "10x Genomics Chromium Single Cell 3' v3.1",
    "CellOrNucleus": "cell",
    "Demultiplexing": {
        "PoolID": "pool-p01",
        "Method": "cell hashing",
        "Software": "cellranger multi",
        "SoftwareVersion": "9.0.0",
        "SourceFiles": ["sourcedata/seq/pool-p01/"],
        "HashtagReference": "sourcedata/seq/pool-p01/pool-p01_hashtags.csv",
        "CellsAssigned": 2412
    }
}
```

## Required Samples file

For single-cell RNA sequencing data, the
[Samples file](../modality-agnostic-files/data-summary-files.md#samples-file)
`samples.tsv` is REQUIRED and its associated sidecar `samples.json` file is RECOMMENDED.

The `pool_id` column gives the pool each sample's cells were sequenced in,
of the form `pool-<label>`, or `n/a` if the sample was not pooled.

`samples.tsv` example:

```tsv
sample_id	participant_id	sample_type	derived_from	pool_id
sample-ctx	sub-01	tissue	n/a	n/a
sample-ctx01	sub-01	primary cell	sample-ctx	n/a
sample-blood01	sub-02	primary cell	n/a	pool-p01
sample-blood01	sub-03	primary cell	n/a	pool-p01
```

Additional columns MAY be used to describe the samples, for example the tissue
(as an [UBERON](https://www.ebi.ac.uk/ols4/ontologies/uberon) term),
the dissociation method, cell viability, or the time from collection to processing.
Such columns SHOULD be described in `samples.json`.

## Derivatives

This section describes the most common processed outputs of single-cell RNA sequencing:
count matrices, per-cell tables, alignments, per-molecule tables and quality-control metrics.
The pipeline that produced the outputs is recorded with `GeneratedBy` in the derivative
dataset's [`dataset_description.json`](../modality-agnostic-files/dataset-description.md#derived-dataset-and-pipeline-description).
Each processing tool SHOULD have its own derivative dataset
(for example, `derivatives/cellranger/` and `derivatives/cellbender/`);
a dataset that processes the outputs of another one SHOULD list it in `SourceDatasets`
and `DatasetLinks`, and refer to its files with [BIDS URIs](../common-principles.md#bids-uri)
in `Sources`.

Processing is done per subject, from the demultiplexed per-subject FASTQ files;
there are no pool-level count matrices.

Template:

```Text
<pipeline_name>/
    [cohorts.tsv]
    sub-<label>/
        [ses-<label>/]
            seq/
                [.source/]
                sub-<label>[_ses-<label>]_sample-<label>[_acq-<label>]_lib-<label>[_run-<index>][_desc-<label>]_counts.<h5|h5ad|json>
                sub-<label>[_ses-<label>]_sample-<label>[_acq-<label>]_lib-<label>[_run-<index>][_desc-<label>]_cells.<tsv|json>
                sub-<label>[_ses-<label>]_sample-<label>[_acq-<label>]_lib-<label>[_run-<index>][_desc-<label>]_alignment.<bam|bam.bai|cram|cram.crai|json>
                sub-<label>[_ses-<label>]_sample-<label>[_acq-<label>]_lib-<label>[_run-<index>][_desc-<label>]_molecules.<h5|json>
                sub-<label>[_ses-<label>]_sample-<label>[_acq-<label>]_lib-<label>[_run-<index>][_desc-<label>]_qc.<tsv|json>
    cohort-<label>/
        seq/
            cohort-<label>[_acq-<label>]_lib-<label>[_desc-<label>]_counts.<h5|h5ad|json>
            cohort-<label>[_acq-<label>]_lib-<label>[_desc-<label>]_cells.<tsv|json>
```

### Native pipeline outputs

Processing tools write their outputs in their own layout and with their own filenames.
These native outputs MAY be kept, unchanged, in a hidden `.source/` directory next to the
BIDS files that are made from them (`sub-<label>/[ses-<label>/]seq/.source/`),
in one directory per library
(for example, `.source/sub-01_ses-01_sample-ctx01_lib-gex/`, as given to
`cellranger count --id`).
As a hidden directory, `.source/` is not subject to BIDS validation
(see [Filenames](../common-principles.md#filenames)).
The BIDS-named files MAY then be symbolic links to the native files.
Symbolic links SHOULD be relative, so that the derivative dataset can be moved or copied as a
whole.
Files that are converted rather than renamed, such as quality-control tables and cell tables,
MUST be regular files.

Native outputs that have no BIDS equivalent, such as HTML reports, Loupe files (`.cloupe`)
or log files, are kept in `.source/` only.

!!! warning "Copying datasets with hidden directories"

    Some file browsers, shell globs and upload tools skip hidden directories.
    If `.source/` is left behind when a dataset is copied or shared,
    the symbolic links to it are broken.
    Validators report broken links as errors.

For example, Cell Ranger outputs map to BIDS files as follows:

| Cell Ranger output (`outs/`)                               | BIDS file                                |
| ---------------------------------------------------------- | ---------------------------------------- |
| `raw_feature_bc_matrix.h5`                                 | `*_desc-raw_counts.h5`                   |
| `filtered_feature_bc_matrix.h5`                            | `*_desc-filtered_counts.h5`              |
| `possorted_genome_bam.bam`, `possorted_genome_bam.bam.bai` | `*_alignment.bam`, `*_alignment.bam.bai` |
| `molecule_info.h5`                                         | `*_molecules.h5`                         |
| `metrics_summary.csv`                                      | `*_qc.tsv` (converted)                   |
| `web_summary.html`, `cloupe.cloupe`, `analysis/`           | (`.source/` only)                        |

and CellBender `remove-background` outputs as follows:

| CellBender output                                    | BIDS file                           |
| ---------------------------------------------------- | ----------------------------------- |
| `output.h5`                                          | `*_desc-denoised_counts.h5`         |
| `output_filtered.h5`                                 | `*_desc-denoisedfiltered_counts.h5` |
| `output_cell_barcodes.csv` (with cell probabilities) | `*_cells.tsv` (converted)           |
| `output_metrics.csv`                                 | `*_qc.tsv` (converted)              |
| `output_report.html`, `output_posterior.h5`, logs    | (`.source/` only)                   |

<!-- This block generates a file tree.
A guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_filetree_example(
   {
   "derivatives": {
      "cellbender": {
         "dataset_description.json": "",
         "sub-01": {
            "ses-01": {
               "seq": {
                  ".source": {
                     "sub-01_ses-01_sample-ctx01_lib-gex": {
                        "output.h5": "",
                        "output_cell_barcodes.csv": "",
                        "output_filtered.h5": "",
                        "output_metrics.csv": "",
                        "output_report.html": "",
                        },
                     },
                  "sub-01_ses-01_sample-ctx01_lib-gex_cells.tsv": "",
                  "sub-01_ses-01_sample-ctx01_lib-gex_desc-denoised_counts.h5": "-> .source/.../output.h5",
                  "sub-01_ses-01_sample-ctx01_lib-gex_desc-denoised_counts.json": "",
                  "sub-01_ses-01_sample-ctx01_lib-gex_desc-denoisedfiltered_counts.h5": "-> .source/.../output_filtered.h5",
                  "sub-01_ses-01_sample-ctx01_lib-gex_desc-denoisedfiltered_counts.json": "",
                  "sub-01_ses-01_sample-ctx01_lib-gex_qc.tsv": "",
                  },
               },
            },
         },
      "cellranger": {
         "dataset_description.json": "",
         "sub-01": {
            "ses-01": {
               "seq": {
                  ".source": {
                     "sub-01_ses-01_sample-ctx01_lib-gex": {
                        "outs": {
                           "filtered_feature_bc_matrix.h5": "",
                           "metrics_summary.csv": "",
                           "molecule_info.h5": "",
                           "possorted_genome_bam.bam": "",
                           "possorted_genome_bam.bam.bai": "",
                           "raw_feature_bc_matrix.h5": "",
                           "web_summary.html": "",
                           },
                        },
                     },
                  "sub-01_ses-01_sample-ctx01_lib-gex_alignment.bam": "-> .source/.../outs/possorted_genome_bam.bam",
                  "sub-01_ses-01_sample-ctx01_lib-gex_alignment.bam.bai": "-> .source/.../outs/possorted_genome_bam.bam.bai",
                  "sub-01_ses-01_sample-ctx01_lib-gex_alignment.json": "",
                  "sub-01_ses-01_sample-ctx01_lib-gex_cells.tsv": "",
                  "sub-01_ses-01_sample-ctx01_lib-gex_desc-filtered_counts.h5": "-> .source/.../outs/filtered_feature_bc_matrix.h5",
                  "sub-01_ses-01_sample-ctx01_lib-gex_desc-filtered_counts.json": "",
                  "sub-01_ses-01_sample-ctx01_lib-gex_desc-raw_counts.h5": "-> .source/.../outs/raw_feature_bc_matrix.h5",
                  "sub-01_ses-01_sample-ctx01_lib-gex_desc-raw_counts.json": "",
                  "sub-01_ses-01_sample-ctx01_lib-gex_molecules.h5": "-> .source/.../outs/molecule_info.h5",
                  "sub-01_ses-01_sample-ctx01_lib-gex_qc.tsv": "",
                  },
               },
            },
         },
      },
   }
) }}

### Count matrices

A count matrix (`counts`) holds molecule (UMI) counts per feature and per cell.
It MUST be stored either in the 10x Genomics feature-barcode matrix HDF5 layout (`.h5`)
or as an [AnnData](https://anndata.readthedocs.io/) file (`.h5ad`).
The [`desc-<label>`](../appendices/entities.md#desc) entity MAY be used to distinguish
variants of a matrix, such as `desc-raw` and `desc-filtered`, or `desc-denoised` for a matrix
corrected for ambient RNA.
The sidecar fields below record what distinguishes the variants, so tools do not need to
interpret `desc-<label>`.

<!-- This block generates a metadata table.
These tables are defined in
  src/schema/rules/sidecars
The definitions of the fields specified in these tables may be found in
  src/schema/objects/metadata.yaml
A guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_sidecar_table("derivatives.common_derivatives.SeqCounts") }}

Example from Cell Ranger (`sub-01_ses-01_sample-ctx01_lib-gex_desc-filtered_counts.json`):

```JSON
{
    "ReferenceGenome": "GRCh38",
    "GenomeAnnotation": "GENCODE v44",
    "CellsFiltered": true,
    "IncludeIntrons": true,
    "AmbientRNARemoved": false
}
```

Example from CellBender, run on the Cell Ranger raw matrix
(`sub-01_ses-01_sample-ctx01_lib-gex_desc-denoisedfiltered_counts.json`):

```JSON
{
    "ReferenceGenome": "GRCh38",
    "GenomeAnnotation": "GENCODE v44",
    "CellsFiltered": true,
    "IncludeIntrons": true,
    "AmbientRNARemoved": true,
    "Sources": [
        "bids:cellranger:sub-01/ses-01/seq/sub-01_ses-01_sample-ctx01_lib-gex_desc-raw_counts.h5"
    ]
}
```

### Alignments

Aligned reads (`alignment`) MUST be stored as coordinate-sorted BAM (`.bam`) or CRAM (`.cram`)
files.
An index file (`.bam.bai` or `.cram.crai`) with the same name SHOULD be provided.
A CRAM file can only be decoded with the reference genome it was compressed against,
which SHOULD be identified in the sidecar.

<!-- This block generates a metadata table.
These tables are defined in
  src/schema/rules/sidecars
The definitions of the fields specified in these tables may be found in
  src/schema/objects/metadata.yaml
A guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_sidecar_table("derivatives.common_derivatives.SeqAlignment") }}

### Molecule information

A per-molecule table (`molecules`) records, for each detected molecule, its cell barcode,
UMI, feature and read count.
It is needed, for example, to aggregate libraries with Cell Ranger `aggr` or to downsample
by read depth.
It MUST be stored in the 10x Genomics molecule info HDF5 layout (`.h5`).

### Quality-control metrics

Quality-control metrics reported by the processing software are stored in a two-column
table (`qc.tsv`), with one row per metric.
Metric names SHOULD be kept as the software reports them.

<!-- This block generates a columns table.
The definitions of these fields can be found in
  src/schema/rules/tabular_data
and a guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_columns_table("derivatives.common_derivatives.SeqQC") }}

Example, converted from Cell Ranger's `metrics_summary.csv`:

```tsv
metric	value
Estimated Number of Cells	5021
Mean Reads per Cell	48210
Median Genes per Cell	2210
Sequencing Saturation	0.712
```

### Cell tables

A cell table (`cells.tsv`) has one row per cell, giving the subject, session and sample
each cell came from, and MAY hold any per-cell metadata, such as quality-control metrics
or cell-type labels.
Tools that call cells, such as CellBender, SHOULD report the probability that each barcode
holds a cell in the `cell_probability` column.

<!-- This block generates a columns table.
The definitions of these fields can be found in
  src/schema/rules/tabular_data
and a guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_columns_table("derivatives.common_derivatives.SeqCells") }}

Example:

```tsv
cell_id	participant_id	session_id	sample_id	pool_id	n_counts	n_genes
ctx01_AAACCTGAGAAACCAT-1	sub-01	ses-01	sample-ctx01	n/a	5321	2210
ctx01_AAACCTGAGAAACCGC-1	sub-01	ses-01	sample-ctx01	n/a	4107	1893
```

### Merged multi-subject derivatives

Count matrices combining several subjects, sessions or samples go in a
[`cohort-<label>`](../appendices/entities.md#cohort) directory at the root of the derivative
dataset, which takes the place of `sub-<label>/`.
Their filenames start with `cohort-<label>` instead of `sub-<label>`.

The members of each cohort MUST be listed in a `cohorts.tsv` file at the root of the derivative
dataset.
Each row names a whole subject (`session_id` and `sample_id` set to `n/a`),
one session of a subject, or a single sample,
so a cohort can include some samples of a subject and leave out others.

<!-- This block generates a columns table.
The definitions of these fields can be found in
  src/schema/rules/tabular_data
and a guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_columns_table("derivatives.common_derivatives.Cohorts") }}

Every row of a merged `cells.tsv` MUST give the `participant_id` and `sample_id`
(and `session_id`, if sessions are used) of the cell, so each cell can be traced back to its
raw files.
Cell barcodes from different pools can collide, so `cell_id` MUST be made unique when
merging, for example by prefixing the barcode with the sample label.
The `Sources` field of the merged count matrix's sidecar SHOULD list the per-sample count
matrices that were combined.

For example, a merged matrix of the three subjects shown above:

<!-- This block generates a file tree.
A guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_filetree_example(
   {
   "derivatives": {
      "cellranger": {
         "cohort-all": {
            "seq": {
               "cohort-all_lib-gex_desc-merged_cells.tsv": "",
               "cohort-all_lib-gex_desc-merged_counts.h5ad": "",
               "cohort-all_lib-gex_desc-merged_counts.json": "",
               },
            },
         "cohorts.tsv": "",
         "dataset_description.json": "",
         "sub-01": {
            "ses-01": {
               "seq": {
                  "sub-01_ses-01_sample-ctx01_lib-gex_cells.tsv": "",
                  "sub-01_ses-01_sample-ctx01_lib-gex_desc-filtered_counts.h5": "",
                  "sub-01_ses-01_sample-ctx01_lib-gex_desc-filtered_counts.json": "",
                  },
               },
            },
         "sub-02": {},
         "sub-03": {},
         },
      },
   }
) }}

`cohorts.tsv` example:

```tsv
cohort_id	participant_id	session_id	sample_id
cohort-all	sub-01	ses-01	sample-ctx01
cohort-all	sub-02	n/a	n/a
cohort-all	sub-03	n/a	n/a
```

`cohort-all_lib-gex_desc-merged_counts.json` example:

```JSON
{
    "ReferenceGenome": "GRCh38",
    "Sources": [
        "bids::sub-01/ses-01/seq/sub-01_ses-01_sample-ctx01_lib-gex_desc-filtered_counts.h5",
        "bids::sub-02/ses-01/seq/sub-02_ses-01_sample-blood01_lib-gex_desc-filtered_counts.h5",
        "bids::sub-03/ses-01/seq/sub-03_ses-01_sample-blood01_lib-gex_desc-filtered_counts.h5"
    ]
}
```

## Open questions

!!! note "Under discussion"

    -   **Controlled access.** What a public dataset must contain when the FASTQ files are
        withheld.

    -   **Merged and integrated matrices.** Whether a batch-corrected or integrated matrix
        needs its own `desc-<label>` convention, separate from plain concatenation
        (`desc-merged`).

    -   **Reports.** HTML reports (for example, Cell Ranger `web_summary.html`) have no BIDS
        file type; they are kept in `.source/` only.
