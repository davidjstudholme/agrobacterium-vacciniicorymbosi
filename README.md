# Genome-based characterization of Agrobacterium vacciniicorymbosi

Bioinformatics analyses for:

Iličić, R., Studholme, D.J., Jelušić, A. et al. 
Isolation and characterization of Agrobacterium vacciniicorymbosi sp. nov. 
originating from crown galls in blueberry (Vaccinium corymbosum) in Serbia. _Sci Rep_ 15, 39295 (2025). 
https://doi.org/10.1038/s41598-025-23123-7

## Scientific documentation

- [Publication guide and public sequence data](PUBLICATION_GUIDE.md)
- [Published and post-publication assembly history](ASSEMBLY_HISTORY.md)
- [Historical TYGS taxonomy assessment](TYGS_NOTES.md)
- [Source-file and redundancy audit](INPUT_AUDIT.md)

## Analyses

- [QUAST results for the published draft](quast/).
- [Broad FastANI comparisons](fastANI/all_strains/README.md) and [publication-linked type-strain comparisons](fastANI/type-strains/README.md).
- [Historical genome inventory](01_genome_assemblies/) and [PhaME records](04_phame/).

## Related assemblies

The central assembly catalogue contains later Hybracter assemblies for NCPPB 4800 and NCPPB 4801 under [PRJNA1437147](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1437147). See [assembly outputs](https://github.com/davidjstudholme/assembling-bacterial-genomes/tree/main/PRJNA1437147-agrobacterium). Both later assemblies are classified as complete by Hybracter. See the [side-by-side assembly comparison](ASSEMBLY_HISTORY.md#comparison-of-published-and-later-assemblies). These are not assumed to be identical to the historical draft used in the species description.

## Related research resources

See the [central bacterial genome assembly catalogue](https://github.com/davidjstudholme/assembling-bacterial-genomes) for assembly provenance, public accession reconciliation and selection evidence, and its [companion repository index](https://github.com/davidjstudholme/assembling-bacterial-genomes/blob/main/RELATED_REPOSITORIES.md). Shared strains or projects do not establish sequence identity between assembly versions.

## Exeter sequencing QC

[Exeter project 12037](https://github.com/davidjstudholme/assembling-bacterial-genomes/tree/main/exeter-12037-12297) reports the following values for numeric labels matching the later sequencing project. The links are provisional. The reports alone cannot tie a read set to a specific deposited assembly or to the original species description.

| NCPPB number | Raw Illumina R1 (million) | Q30 bases after filtering (%) | Nanopore yield (Mb) | Read N50 (bp) |
| --- | ---: | ---: | ---: | ---: |
| 4800 | 10.0 | 97.7 | 1626 | 6161 |
| 4801 | 12.6 | 97.7 | 1680 | 7343 |

---

[David J. Studholme](https://github.com/davidjstudholme) · [Research catalogue](https://github.com/davidjstudholme/davidjstudholme/blob/main/RESEARCH_CATALOGUE.md)
