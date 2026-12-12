# Assembly history and version provenance

[Repository overview](README.md) · [Publication guide](PUBLICATION_GUIDE.md)

| Stage | Strain | Genome resource |
| --- | --- | --- |
| Published species description (2025) | BA1120 / NCPPB 4800 / CFBP 9290 | [GCA_040427045.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_040427045.1/), GCF_040427045.1; [PRJNA1126269](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1126269) |
| Post-publication genome resources | NCPPB 4800 and NCPPB 4801 (BA2520 / CFBP 9291) | [PRJNA1437147](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1437147); [central assembly catalogue](https://github.com/davidjstudholme/assembling-bacterial-genomes/tree/main/PRJNA1437147-agrobacterium) |

The original publication reports a SPAdes draft. Later Hybracter assemblies are archived separately in the central catalogue. The updated genomes are not substitutes for historical inputs when reproducing the paper. The retained summary establishes assembly statistics for both later strains; sequence equivalence has not been established.

## Published draft quality

| Statistic | Paper | QUAST 14 May 2025 |
| --- | ---: | ---: |
| Contigs | 34 | 34 |
| Total length (bp) | 4963342 | 4963342 |
| N50 (bp) | 323000 (rounded) | 323037 |
| GC (%) | 57.5 | 57.30 |

Source: [retained QUAST TSV](quast/quast_results/results_2025_05_14_12_05_25/transposed_report.tsv), labelled GCF_040427045.1. The GC discrepancy is unresolved; neither value is silently corrected. The unrelated 2024 Xanthomonas QUAST and CheckM directories have been removed from the current repository tree.

Historical [SPAdes records](spades_assembly/) contain B6, DA1 and DAN6 labels. Do not equate these files with specific public assembly versions without checking provenance.

## Comparison of published and later assemblies

| Statistic | Published BA1120 draft (QUAST) | Later NCPPB 4800 | Later NCPPB 4801 |
| --- | ---: | ---: | ---: |
| Total assembly length (bp) | 4,963,342 | 4,996,079 | 4,996,025 |
| Contigs | 34 | 3 | 3 |
| Status | Draft | Complete (Hybracter) | Complete (Hybracter) |

Source for the later assemblies: [retained Hybracter summary](https://github.com/davidjstudholme/assembling-bacterial-genomes/blob/main/PRJNA1437147-agrobacterium/hybracter-hybrid/FINAL_OUTPUT/hybracter_summary.tsv). These are reported assembly-level statistics, not independent measurements of sequence accuracy. The later type-strain assembly is 32,737 bp longer than the original draft, and the two later assemblies differ in total length by 54 bp. Similar lengths do not establish sequence identity.

## Public database reconciliation

The UCSC bacterial assembly hub lists [GCF_056392075.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_056392075.1/) for NCPPB 4800, with three contigs and a length of 4,996,079 bp, matching the retained Hybracter summary. See [UCSC assembly statistics](https://hgdownload3.gi.ucsc.edu/hubs/bacteria/asmStats.html). This is metadata-level agreement, not a checksum-based sequence verification. The GenBank counterpart and NCPPB 4801 public assembly accession remain to be independently reconciled; the [BioProject](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1437147) is the project-level reference. Direct NCBI Datasets retrieval was unavailable during this review (12 December 2026).
