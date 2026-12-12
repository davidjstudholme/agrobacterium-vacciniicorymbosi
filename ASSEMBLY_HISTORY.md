# Assembly history and version provenance

[Repository overview](README.md) · [Publication guide](PUBLICATION_GUIDE.md)

| Stage | Strain | Genome resource |
| --- | --- | --- |
| Published species description (2025) | BA1120 / NCPPB 4800 / CFBP 9290 | [GCA_040427045.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_040427045.1/), GCF_040427045.1; [PRJNA1126269](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1126269) |
| Post-publication genome resources | NCPPB 4800 and NCPPB 4801 (BA2520 / CFBP 9291) | [PRJNA1437147](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1437147); [central assembly catalogue](https://github.com/davidjstudholme/assembling-bacterial-genomes/tree/main/PRJNA1437147-agrobacterium) |

The original publication reports a SPAdes draft. Later Hybracter assemblies are archived separately in the central catalogue. The updated genomes are not substitutes for historical inputs when reproducing the paper. Exact public assembly accessions, assembly statistics and sequence equivalence for the updated genomes have not been established in this documentation.

## Published draft quality

| Statistic | Paper | QUAST 14 May 2025 |
| --- | ---: | ---: |
| Contigs | 34 | 34 |
| Total length (bp) | 4963342 | 4963342 |
| N50 (bp) | 323000 (rounded) | 323037 |
| GC (%) | 57.5 | 57.30 |

Source: [retained QUAST TSV](quast/quast_results/results_2025_05_14_12_05_25/transposed_report.tsv), labelled GCF_040427045.1. The GC discrepancy is unresolved; neither value is silently corrected. The earlier [2024 QUAST results](08_quast/) concern a distinct comparator dataset, not the BA1120 draft.

Historical [SPAdes records](spades_assembly/) contain B6, DA1 and DAN6 labels. Do not equate these files with specific public assembly versions without checking provenance.
