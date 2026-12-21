# Reference genomes for estimating the spots a DNA kit did not read (GRCh38)

A consumer DNA kit reads about 600,000 spots. Radian uses these files, with the Beagle program, to estimate other spots a kit skipped, so that combined (polygenic) scores can count them. Radian keeps an estimate only when Beagle is at least 90% sure, marks every one as estimated, and never uses estimates for rare changes, findings or medicine results. Not medical advice.

| | |
|---|---|
| People | 3,202 (the 1000 Genomes Project's 2,504 unrelated people and 698 relatives) |
| Spots | 2,033,012 two-letter changes on chromosomes 1 to 22 |
| Size | about 1.7 GB in all |
| License | Free to use without restriction (1000 Genomes / IGSR data reuse policy) |

## Files

- `sites.tsv.gz`: every spot in the panel, one per line: chromosome, GRCh38 position, reference letter, other letter.
- `chrN.vcf.gz`: the phased genotypes of all 3,202 people at those spots on chromosome N, genotype only (`GT`), no other fields.
- `chrN.vcf.gz.part1`, `.part2`: chromosomes 1 to 7 are too large to keep as one file here, so each is cut into byte slices under 100 MB. Joining the parts in order (`cat chr1.vcf.gz.part1 chr1.vcf.gz.part2 > chr1.vcf.gz`) gives the file back exactly.

Each file's length and SHA-256 are pinned in Radian's registry (`fixtures/genomics/packs/registry.json`).

## How it was made

1. Source: the 1000 Genomes 30x phased panel, release 20220422 (`1kGP_high_coverage_Illumina.chrN.filtered.SNV_INDEL_SV_phased_panel.vcf.gz` at https://ftp.ebi.ac.uk/1000g/ftp/data_collections/1000G_2504_high_coverage/working/20220422_3202_phased_SNV_INDEL_SV/). Each download was checked against the MD5 in that folder's `20220804_manifest.txt` (chromosomes 4, 5, 7, 8, 9 and 10 were checked by full decompression instead, before the manifest check was added).
2. Spots kept: the union of the GRCh38 positions of consumer DNA kit markers (`chip-markers-dbsnp-b157-grch38/` in this repository) and every position of the combined scores Radian installs from the PGS Catalog (2,039,355 positions asked for; 2,033,012 are two-letter changes in the panel).
3. `bcftools view -T positions -v snps,indels -m2 -M2 | bcftools annotate -x INFO,^FORMAT/GT -Oz`, then `split -b 90000000` for files over 95 MB.

Keeping only these spots changes nothing measurable: on chromosome 22, a heart score estimated from a kit agreed with the person's sequenced genome as well with the trimmed panel (correlation 0.976) as with the full one (0.974), at 1/40 of the size.

## Measured accuracy (chromosome 22, 18 people held out of the panel, 10 populations)

- Common changes: r² 0.86 (African ancestry) to 0.92 (European ancestry).
- Rare changes: carriers found only 19 to 38% of the time, which is why Radian never uses estimates for them.
- At 90% sure, 85% of common estimates are kept and 97% of those are right.

## Source and citation

Byrska-Bishop M, et al. "High-coverage whole-genome sequencing of the expanded 1000 Genomes Project cohort including 602 trios." Cell 185, 3426-3440 (2022). Data from the International Genome Sample Resource, freely available without restriction (https://www.internationalgenome.org/IGSR_disclaimer). The 1000 Genomes participants gave consent for their data to be shared openly; no names or other identifying information are included.

Beagle itself is not here: Radian downloads it from its author's site (https://faculty.washington.edu/browning/beagle/, GPL-3.0). Browning BL, Tian X, Zhou Y, Browning SR. "Fast two-stage phasing of large-scale sequence data." Am J Hum Genet 108, 1880-1890 (2021).
