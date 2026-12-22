# Ancestry reference (gnomAD HGDP + 1000 Genomes, GRCh38)

Allele frequencies in seven broad ancestry groups at 21,640 spots spread across chromosomes 1–22.
DNABook reads a person's own file at these spots and works out what mix of these groups best
explains the letters it finds. Nothing here is personal data: every number is a frequency in a
group of hundreds of people.

## Files

| File | What it is |
| --- | --- |
| `ancestry-frequencies.tsv.gz` | One row per spot: chromosome, position, reference letter, alternate letter, then the alternate letter's frequency in each of the seven groups. |
| `ancestry-reference.json` | How the file was made: the source, the build, the spot count, the spacing, which groups are fitted, how many people are in each group and which populations make it up. |

Positions are GRCh38 (no `chr` prefix). Frequencies are the alternate letter's, to four decimal
places.

## Where it comes from

gnomAD v3.1.2's HGDP + 1000 Genomes release, which publishes each population's allele frequency in
the VCF itself (`AF_<population>`, `AN_<population>` for 79 populations). No person's genotype is
ever read, and nothing in this folder can be traced to a person.

Source files:
`https://storage.googleapis.com/gcp-public-data--gnomad/release/3.1.2/vcf/genomes/gnomad.genomes.v3.1.2.hgdp_tgp.chrN.vcf.bgz`

## The seven groups

| Code | Group | People | Made up of |
| --- | --- | --- | --- |
| `AFR` | African | 610 | yri, gwd, esn, lwk, msl, yoruba, mandenka, biakapygmy, mbutipygmy, bantukenya, bantusafrica, san |
| `AMR` | Indigenous American | 49 | maya, pima, karitiana, surui, colombian |
| `CSA` | South and Central Asian | 656 | itu, gih, beb, stu, pjl, burusho, pathan, balochi, brahui, sindhi, makrani, kalash, hazara, uygur |
| `EAS` | East Asian | 718 | chb, jpt, chs, cdx, khv, han, tujia, yi, miao, oroqen, daur, mongola, hezhen, xibo, uygur, dai, lahu, she, naxi, tu, japanese, cambodian, northernhan |
| `EUR` | European | 648 | gbr, fin, ibs, tsi, ceu, adygei, basque, french, italian, sardinian, tuscan, orcadian, russian |
| `MID` | Middle Eastern | 115 | bedouin, palestinian, druze |
| `OCE` | Oceanian | 28 | papuan, melanesian |

Six of the seven are fitted: `AFR`, `AMR`, `CSA`, `EAS`, `EUR`, `OCE`. `MID` is published here but
is **not** fitted. The 115 Middle Eastern people sit between the European, South Asian and African
groups, and including them made the answers worse for everyone else — one Mexican person came out
40% Middle Eastern, and a British person lost 13 points of European. So the column is here for a
later, larger reference to turn on, and until then DNABook tells a person whose letters fit the
Middle Eastern group best that it is holding its answer back, rather than giving them a confident
wrong one.

## How the spots were chosen

`scripts/data/build_ancestry_reference.py` in the app's repository, which reads 200 kb stretches
spread evenly over chromosomes 1–22 (leaving out 10 Mb at each end), keeps biallelic
single-letter PASS spots where every fitted group was read on at least 70% of its usual copies,
scores each spot by Wright's Fst across the fitted groups, and keeps the best spot in each 10 kb.
The Fst score is worked out on frequencies pulled toward the pooled frequency by 8 pseudo-counts,
so a small group's noise cannot win a place; the pull is only used for choosing, and the
frequencies written here are the plain ones. 1,068 stretches (214 Mb) gave 21,640 spots with a
median Fst of 0.24.

## License

gnomAD data is released without restriction
([terms](https://gnomad.broadinstitute.org/terms)). This summary is shared under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Please cite:

- Koenig Z, Yohannes MT, Nkambule LL, et al. A harmonized public resource of deeply sequenced
  diverse human genomes. *Genome Research* 34:796–809 (2024).
- Bergström A, McCarthy SA, Hui R, et al. Insights into human genetic variation and population
  history from 929 diverse genomes. *Science* 367:eaay5012 (2020).
- 1000 Genomes Project Consortium. A global reference for human genetic variation.
  *Nature* 526:68–74 (2015).
