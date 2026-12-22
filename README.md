# radian-data

Public reference files for [Radian](https://github.com/mcha1999/radian), a local-first personal genomics app. The app downloads a file from here only by an address pinned to one commit, and checks it against the length and SHA-256 pinned in the app's build before using it, so every copy of Radian asks for the same files and nothing personal is sent.

Only files that may be shared freely are kept here, each in its own folder with a README that names its sources, how it was made and its license. Files that their publishers keep at a stable address (ClinVar releases, PharmCAT, the GRCh38 reference) are downloaded from the publisher, not from here.

| Folder | What it is | License |
| --- | --- | --- |
| `chip-markers-dbsnp-b157-grch38/` | GRCh38 addresses for the markers on consumer DNA test kits, from NCBI dbSNP build 157 | Public domain (US government work) |
| `gnomad-v3-grch38-clinvar-sites/` | gnomAD v3 genomes allele frequencies at ClinVar sites | CC BY 4.0 (gnomAD, via Zenodo record 3957637) |
| `kit-unreliable-spots-grch38/` | Exact changes consumer DNA test kits report falsely, from 18 public Personal Genome Project kit files | CC0 1.0 |
| `estimation-panel-1kg30x-grch38/` | Reference genomes (3,202 people of the 1000 Genomes 30x panel) at the spots Radian uses, for estimating spots a DNA kit did not read | Free to use without restriction (1000 Genomes / IGSR) |
| `score-reference-1kg-grch38/` | The comparison group for combined scores: effect-letter frequencies and score spreads in the five 1000 Genomes groups | CC BY 4.0 (1000 Genomes data, freely available) |
| `ancestry-reference-hgdp-1kg-grch38/` | Allele frequencies in seven broad ancestry groups at 21,640 spots, for working out what mix of groups a person's DNA fits | CC BY 4.0 (gnomAD, released without restriction) |

Nothing here is personal data, and nothing here is medical advice.
