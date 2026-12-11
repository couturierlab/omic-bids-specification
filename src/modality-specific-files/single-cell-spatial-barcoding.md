# Single-cell Spatial Barcoding

!!! warning "Draft"

    This page is a draft of a BIDS Extension Proposal (BEP) and is not part of the released
    specification.

This section covers single-cell spatial barcoding, in which nuclei in a tissue section pick up
spatial barcodes from a barcoded surface (a tile) before the section is dissociated.
The nuclei are then profiled with a standard single-cell assay, and a spatial barcode library
read alongside it gives each cell's position on the tile
(for example, Takara Bio Trekker, the commercial form of Slide-tags).

It builds on [Single-cell RNA Sequencing](single-cell-rna-sequencing.md) and
[Single-cell Multiome and ATAC Sequencing](single-cell-multiome-and-atac-sequencing.md).
Everything defined there applies here unless stated otherwise.
A spatial barcoding experiment is stored as the libraries of its base assay
(`scrna`, and `scatac` for multiome) plus one spatial barcode library (`sb`).

The following base assays are covered: 10x Genomics 3' and 5' gene expression,
10x Genomics Flex (Trekker FX) and 10x Genomics Multiome.
The following are out of scope:

-   Other single-cell platforms supported by spatial barcoding kits
    (for example, BD Rhapsody, Parse Evercode, Illumina Single Cell 3' RNA Prep),
    until their base assays are described.

-   Images of the tissue section or of adjacent sections.
    They MAY be stored with the [microscopy](microscopy.md) data type.

## Spatial barcode data

<!--
This block generates a filename templates.
The inputs for this macro can be found in the directory
  src/schema/rules/files/raw
and a guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_filename_template("raw", datatypes=["seq"], suffixes=["sb"]) }}

<!--
This block generates a suffix table.
The definitions of these fields can be found in
  src/schema/objects/suffixes.yaml
and a guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_suffix_table(["sb"]) }}

The spatial barcode library and the libraries of the base assay are prepared from the same
reaction, and share its cell barcodes.
They MUST share the `sub-<label>`, `ses-<label>`, `sample-<label>`, `acq-<label>` and
[`lib-<index>`](../appendices/entities.md#lib) entities;
the suffix tells them apart.
As for other single-cell data, the sample is the nucleus suspension, and its `derived_from`
in `samples.tsv` points at the tissue section placed on the tile.

When the nuclei of one section are loaded into several 10x Genomics channels,
or split across several probe barcodes of a Flex experiment, each reaction has its own
[`lib-<index>`](single-cell-rna-sequencing.md#filename-entities).
Reads from different reactions MUST NOT be combined,
because each reaction has its own cell barcodes.
As for other libraries, [`run-<index>`](single-cell-rna-sequencing.md#filename-entities)
distinguishes sequencing runs of the same library.

For example, one section whose nuclei were loaded into two channels:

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
            "sub-01_ses-01_sample-nuc01_lib-1_read-R1_scrna.fastq.gz": "",
            "sub-01_ses-01_sample-nuc01_lib-1_read-R1_sb.fastq.gz": "",
            "sub-01_ses-01_sample-nuc01_lib-1_read-R2_scrna.fastq.gz": "",
            "sub-01_ses-01_sample-nuc01_lib-1_read-R2_sb.fastq.gz": "",
            "sub-01_ses-01_sample-nuc01_lib-2_read-R1_scrna.fastq.gz": "",
            "sub-01_ses-01_sample-nuc01_lib-2_read-R1_sb.fastq.gz": "",
            "sub-01_ses-01_sample-nuc01_lib-2_read-R2_scrna.fastq.gz": "",
            "sub-01_ses-01_sample-nuc01_lib-2_read-R2_sb.fastq.gz": "",
            "sub-01_ses-01_sample-nuc01_sb.json": "",
            "sub-01_ses-01_sample-nuc01_scrna.json": "",
            },
         },
      },
   }
) }}

with `samples.tsv`:

```tsv
sample_id	participant_id	sample_type	derived_from	pool_id
sample-hip	sub-01	tissue	n/a	n/a
sample-sec01	sub-01	tissue	sample-hip	n/a
sample-nuc01	sub-01	primary cell	sample-sec01	n/a
```

### Reads

Spatial barcode libraries are usually sequenced as `R1` (cell barcode and UMI)
and `R2` (spatial barcode), with one or two index reads.
As in other libraries, each read MUST be stored in its own file,
with the [`read-<label>`](../appendices/entities.md#read) entity.

### Flex (Trekker FX)

With 10x Genomics Flex, the spatial barcode reads of a pool are split by probe barcode
in the same way as the gene-expression reads
(for example, with Trekker's `trekkerFX_demux` script).
The pooled reads are kept in `sourcedata/`, and the per-sample files carry a
`Demultiplexing` object with `Method` `"probe barcode"` and the probe barcode in
`ProbeBarcodes` (see [Pooled libraries](single-cell-rna-sequencing.md#pooled-libraries)).

## Spatial barcode metadata (sidecar JSON)

<!-- This block generates a metadata table.
These tables are defined in
  src/schema/rules/sidecars
The definitions of the fields specified in these tables may be found in
  src/schema/objects/metadata.yaml
A guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_sidecar_table("seq.SbLibrary") }}

As for every library, `AssayType` gives the assay this library was prepared with:
the spatial barcoding kit here, while the gene-expression library of the same reaction gives
the 10x Genomics assay.
The libraries form one experiment because they share `sample-<label>` and `lib-<index>`.

The sequencer fields (`Manufacturer`, `ManufacturersModelName`, `SoftwareVersions`)
of the [Single-cell RNA Sequencing](single-cell-rna-sequencing.md#hardware-information)
section also apply.

Example (`sub-01_ses-01_sample-nuc01_sb.json`, applying to both reactions):

```JSON
{
    "AssayType": "Takara Bio Trekker Single-Cell Spatial Mapping Kit (TrekkerU_C)",
    "TileID": "U0028_003",
    "Manufacturer": "Illumina",
    "ManufacturersModelName": "NovaSeq X",
    "LibraryKitName": "Trekker Single-Cell Spatial Mapping Kit",
    "LibraryKitVersion": "v1",
    "ReadStructure": {
        "R1": 28,
        "I1": 10,
        "I2": 10,
        "R2": 50
    },
    "ReadContents": {
        "R1": ["cell barcode", "UMI"],
        "I1": ["sample index"],
        "I2": ["sample index"],
        "R2": ["spatial barcode"]
    }
}
```

## Derivatives

Derivatives follow the layout described for
[single-cell RNA sequencing](single-cell-rna-sequencing.md#derivatives):
one derivative dataset per tool, native outputs MAY be kept in a hidden `.source/` directory
next to the BIDS files, and BIDS-named files MAY be symbolic links to them.
Positioning tools read the count matrix of the base assay, so their derivative dataset
SHOULD list the base assay's derivative dataset in `SourceDatasets` and `DatasetLinks`.

Template (in addition to the files defined for single-cell RNA sequencing):

```Text
<pipeline_name>/
    sub-<label>/
        [ses-<label>/]
            seq/
                sub-<label>[_ses-<label>]_sample-<label>[_acq-<label>][_desc-<label>]_beads.<tsv|json>
```

### Bead barcodes

The positions of the spatial barcodes on the tile come from a bead barcode file
supplied by the tile's manufacturer.
They are stored only in derivatives, as a bead table (`beads.tsv`),
with one row per spatial barcode:

<!-- This block generates a columns table.
The definitions of these fields can be found in
  src/schema/rules/tabular_data/*.yaml
and a guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_columns_table("derivatives.common_derivatives.SeqBeads") }}

Its sidecar MUST give the tile in `TileID`:

<!-- This block generates a metadata table.
These tables are defined in
  src/schema/rules/sidecars
The definitions of the fields specified in these tables may be found in
  src/schema/objects/metadata.yaml
A guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_sidecar_table("derivatives.common_derivatives.SeqBeads") }}

A bead table covers one section, so it has no `lib-<index>`:
all reactions of a sample share it.

### Cell positions

Cell positions are given in the cell table (`cells.tsv`), with the columns `x` and `y`
(in micrometers, in the coordinate system of the bead table) and `spatial_locations`.
`spatial_locations` is the number of distinct locations the cell's spatial barcodes point to:
`0` if the cell could not be positioned (`x` and `y` are `n/a`),
`1` if it was positioned with confidence, and `2` or more if its position is ambiguous.

```tsv
cell_id	participant_id	session_id	sample_id	x	y	spatial_locations
AAACCCAAGCAAATGT-1	sub-01	ses-01	sample-nuc01	1210.4	2198.7	1
AAACCCAAGGTAAGAG-1	sub-01	ses-01	sample-nuc01	n/a	n/a	0
```

### Trekker outputs

The Trekker Primary Analysis Pipeline runs once per reaction (`lib-<index>`);
the Trekker Output Merger combines the reactions of one section.
Files made from one reaction carry its `lib-<index>`, and merged files omit it.
The pipeline's outputs (`output/` and `intermediates/`, prefixed with the sample ID)
map to BIDS files as follows:

| Trekker output                                                                  | BIDS file                                   |
| ------------------------------------------------------------------------------- | ------------------------------------------- |
| `${Tile_ID}_BeadBarcodes.txt` (input)                                           | `*_beads.tsv` (converted)                   |
| `output/*_ConfPositioned_anndata_matched.h5ad`                                  | `*_lib-<index>_desc-positioned_counts.h5ad` |
| `intermediates/*_Location_Nuclei.csv`                                           | `*_lib-<index>_cells.tsv` (converted)       |
| `output/*_summary_metrics.csv`                                                  | `*_lib-<index>_qc.tsv` (converted)          |
| `*_Trekker_Report.html`, Seurat objects, sparse matrices, `plots/`, other files | (`.source/` only)                           |

For example, a Trekker derivative for one section loaded into two channels:

<!-- This block generates a file tree.
A guide for using macros can be found at
 https://github.com/bids-standard/bids-specification/blob/master/macros_doc.md
-->
{{ MACROS___make_filetree_example(
   {
   "derivatives": {
      "trekker": {
         "dataset_description.json": "",
         "sub-01": {
            "ses-01": {
               "seq": {
                  ".source": {
                     "U0028_003_BeadBarcodes.txt": "",
                     "sub-01_ses-01_sample-nuc01_merged": {},
                     "sub-01_ses-01_sample-nuc01_lib-1": {
                        "intermediates": {},
                        "output": {},
                        },
                     "sub-01_ses-01_sample-nuc01_lib-2": {},
                     },
                  "sub-01_ses-01_sample-nuc01_cells.tsv": "",
                  "sub-01_ses-01_sample-nuc01_desc-positioned_counts.h5ad": "-> .source/.../*_ConfPositioned_anndata_matched.h5ad",
                  "sub-01_ses-01_sample-nuc01_desc-positioned_counts.json": "",
                  "sub-01_ses-01_sample-nuc01_beads.json": "",
                  "sub-01_ses-01_sample-nuc01_beads.tsv": "",
                  "sub-01_ses-01_sample-nuc01_lib-1_qc.tsv": "",
                  "sub-01_ses-01_sample-nuc01_lib-2_qc.tsv": "",
                  "sub-01_ses-01_sample-nuc01_lib-1_cells.tsv": "",
                  "sub-01_ses-01_sample-nuc01_lib-1_desc-positioned_counts.h5ad": "-> .source/.../*_ConfPositioned_anndata_matched.h5ad",
                  "sub-01_ses-01_sample-nuc01_lib-1_desc-positioned_counts.json": "",
                  "sub-01_ses-01_sample-nuc01_lib-2_cells.tsv": "",
                  "sub-01_ses-01_sample-nuc01_lib-2_desc-positioned_counts.h5ad": "-> .source/.../*_ConfPositioned_anndata_matched.h5ad",
                  "sub-01_ses-01_sample-nuc01_lib-2_desc-positioned_counts.json": "",
                  },
               },
            },
         },
      },
   }
) }}

A merged cell table (without `lib-<index>`) MUST have a `library_id` column, and its
`cell_id` is the barcode prefixed with the reaction
(see [Cell tables](single-cell-rna-sequencing.md#cell-tables)):

```tsv
cell_id	participant_id	session_id	sample_id	library_id	x	y	spatial_locations
lib-1_AAACCCAAGCAAATGT-1	sub-01	ses-01	sample-nuc01	lib-1	1210.4	2198.7	1
lib-2_AAACCCAAGCAAATGT-1	sub-01	ses-01	sample-nuc01	lib-2	845.0	1730.2	1
```

The count matrix sidecar lists the base assay's count matrix and the bead table in
`Sources`:

```JSON
{
    "ReferenceGenome": "GRCm39",
    "GenomeAnnotation": "GENCODE vM33",
    "FeatureTypes": ["Gene Expression"],
    "CellsFiltered": true,
    "IncludeIntrons": true,
    "Sources": [
        "bids:cellranger:sub-01/ses-01/seq/sub-01_ses-01_sample-nuc01_lib-1_desc-filtered_counts.h5",
        "bids::sub-01/ses-01/seq/sub-01_ses-01_sample-nuc01_beads.tsv"
    ]
}
```
