Chip marker addresses on GRCh38, used by Radian to place the markers of consumer DNA test kit files (23andMe, AncestryDNA and others) by marker name.

- File: `chip-markers.grch38.vcf` (plain text, 55,665,665 bytes, sha256 `fab066d77601f9d061dd9fb747e9ee29ba7f43e36fc6846f73ff8f1724d6aad7`), 1,211,151 rows.
- Made from NCBI dbSNP build 157 (GCF_000001405.40), cut to the rs names on six public Illumina design lists (GSA-24v1-0_A1, GSAMD-24v1-0_20011747_A1, HumanOmniExpress-12v1_H, HumanOmniExpress-12v1-1_A, InfiniumOmniExpressExome-8v1-6_A1, HumanExome-12v1-1_A). The design lists supply marker names only.
- Built with `scripts/data/build_chip_marker_pack.py` in the Radian repository; the same inputs give the same bytes.
- License: dbSNP is a US government work in the public domain (https://www.ncbi.nlm.nih.gov/home/about/policies/). Contains no personal data.
