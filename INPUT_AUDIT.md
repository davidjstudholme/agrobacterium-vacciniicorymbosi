# Audit of additional source materials

[Repository overview](README.md)

Comparison of supplied historical files with the retained repository tree (December 2026). Git blob SHA-1 hashes were used for exact equality, not just filenames.

| Supplied file(s) | Finding |
| --- | --- |
| report.html, report.pdf, transposed_report.tsv, transposed_report.txt | Exact duplicates of the May 2024 QUAST reports in 08_quast |
| serbian-versus-all-strains.fastANI.out | Exact duplicate of the broad pairwise output |
| serbian-versus-all-strains.fastANI.out.matrix | Different Git blob and byte length from retained matrix |
| serbian-versus-type-strains.fastANI.out and .out.matrix | Different Git blobs; broader historical comparison than the publication-linked output |
| fastANI.xlsx | Six worksheets, including comparison tables and accession mappings; not duplicated |
| TYGS_job_results.pdf | Historical taxonomy report, summarised in [TYGS notes](TYGS_NOTES.md) |
| s41598-025-23123-7.pdf | Published article, linked and summarised in [publication guide](PUBLICATION_GUIDE.md) |
| descs.txt | 122 nucleotide accession description lines; not a versioned genome assembly manifest |
| step_3_result.tsv | 81 three-column historical records of query, comparison label and numeric value |
| step_5_result.tsv | 28 two-column historical records of label and numeric value |

The last two TSVs have no headers; their exact analytical provenance and interpretation remain unconfirmed. No replacement or duplication of original analysis files has been performed. Preserve distinct variants separately if archiving them in future.
