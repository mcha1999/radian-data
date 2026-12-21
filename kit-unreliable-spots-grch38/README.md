# DNA-kit spots known to be unreliable (GRCh38)

Changes that consumer DNA test kits report but that are probably not there. Radian uses the list to avoid showing them as findings. Not medical advice. A spot that is not listed has not been shown to be reliable.

| | |
|---|---|
| File | `kit-unreliable-spots.grch38.tsv` |
| Rows | 841 |
| Bytes | 60959 |
| SHA-256 | `f3562790fc11ac16c3219fe5a20ba14da615254a88cf8a7a3c521f8a9010ace8` |
| License | CC0 1.0 (public domain) for the list itself |

Each row is one change (`chrom`, `pos`, `ref`, `alt`), not a whole position. Match on all four. `people_count` is how many of the 18 kits read the change. `chips` gives the company and chip version with its count; versions are inferred from the number of markers in the file. The file holds no participant ids and no per-person genotypes.

## Sources

- 18 public-domain DNA-kit files from the Personal Genome Project (8 23andMe, 8 AncestryDNA, 2 FTDNA), all from different, unrelated people, and public-domain genomes for four of them.
- gnomAD v3 genomes allele frequencies (via Zenodo record 3957637, CC BY 4.0), used to decide which changes are rare. No frequencies are copied into the list.

## Counts by reason

| reason | rows |
|---|---|
| `repeats_across_people` only | 424 |
| `kit_genome_disagree` only | 343 |
| both | 72 |
| `repeats_across_people_x_linked` | 2 |

17 rows are pathogenic or likely pathogenic in ClinVar (2026-12-15, exact change).

## Method

- **`repeats_across_people`**: gnomAD frequency under 1 in 10,000, or absent, yet read in 2 or more of the 18 kits. Left out: areas gnomAD reads poorly, the Y chromosome, mitochondrial DNA, changes a carrier's own genome confirms, and changes at 1 in 1,000 or more in one ancestry group.
- **`kit_genome_disagree`**: one person's kit reads a change that the same person's genome does not have, at a change under 1% frequency in gnomAD. Spots the genome filtered, or that lie under a deletion, were skipped. Changes read by only one of the 18 kits were dropped (33 rows), so every row was read by at least 2 kits.
- **`repeats_across_people_x_linked`**: two changes, in HPRT1 and TIMM8A, that failed the gnomAD area check but are listed by judgement. A serious X-linked change is very unlikely to repeat in 3 unrelated people on the same chip version.

## Limits

- 18 kits is a small set, and the area cutoffs were chosen on the same data.
- 241 of the 496 repeat rows that passed the area check have no carrier with a genome to check against. Where a genome could judge, it contradicted 80 to 95% of repeats, depending on the group, so a few listed changes are probably real.
- The genome used for `kit_genome_disagree` lists differences only, so a missing row can also mean the spot was not read.
