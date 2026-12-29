# everest_nf test datasets

Test data for [everest_nf](https://github.com/agudeloromero/everest_nf). These files
exist to exercise the pipeline, not to produce biological results.

Set `EVEREST_TESTDATA_BASE` to a local clone of this repository, or point the test
profiles at the raw URLs:

    https://raw.githubusercontent.com/agudeloromero/everest_nf-test-datasets/main/

## Four-sample set

| path | sample | provenance |
|---|---|---|
| `reads/shortreads/PRJEB32062/ERR3274620_R{1,2}.spike.fq.gz` | SR_PE, SR_SE | subsample of ENA run **ERR3274620** (BioProject **PRJEB32062**), with simulated phage lambda reads spiked in |
| `reads/longreads_np/LAMBDA/LAMBDALR_R1.fastq.gz` | LR_ONT | simulated Oxford Nanopore reads of phage lambda |
| `contigs/LAMBDA_contig.fasta` | CONTIG | *Enterobacteria phage lambda*, NCBI **NC_001416.1**, unmodified |

The short reads are a subsample of a public ENA run and are redistributed here for
convenience; cite ERR3274620 / PRJEB32062 rather than this repository for them.

## Lambda lysogen control

A synthetic *E. coli* K-12 MG1655 lysogen, for exercising the prophage path. Built by
`bin/build_lysogen.py` in the pipeline repository, which performs the recombination
properly rather than splicing the phage genome in linearly: lambda circularises through
its cohesive (*cos*) ends, then recombines at the 15 bp core shared by *attP* and *attB*,
so the prophage is a **permuted** form of the virion sequence flanked by *attL* and *attR*.

| file | contents |
|---|---|
| `MG1655_lambda.fasta` | full lysogen, 4,690,154 bp = `NC_000913.3` + the 48,502 bp phage genome |
| `MG1655_lambda.truth.tsv` | prophage coordinates in the full lysogen |
| `MG1655_lambda_window.fasta` | 199,999 bp window centred on the prophage, with 75,741 bp chromosomal flanks either side |
| `MG1655_lambda_window.truth.tsv` | prophage coordinates re-based to the window |
| `LYSOGEN_lr.fastq.gz` | simulated ONT reads from the window, 564 reads / 8,017,258 bp |

Prophage in the full lysogen: *attL* 807,328–807,342 | phage-only 807,343–855,829 |
*attR* 855,830–855,844. **The boundary is intrinsically ambiguous by 15 bp**, because the
*att* core is identical in host and phage; no tool can localise it more precisely. The
truth tables therefore give both the core positions and the unambiguously phage-derived
interval.

### Reproducing it

    conda env create -f envs/testdata.yml        # in the pipeline repository
    bin/build_test_data.sh <output_dir>

The script fetches `NC_000913.3` and `NC_001416.1` from NCBI, constructs the lysogen,
and simulates reads with Badread v0.4.1 at 40x, error and qscore models `nanopore2023`,
seed `1234`, piped through `seqkit seq`. Output reproduces byte for byte; see
`MANIFEST.tsv` for checksums. The two NCBI references are not redistributed here —
cite them by accession.

## Caveat

The lysogen is an *in silico* construct: one phage, one host, one insertion site, one
simulator, one seed. It demonstrates that the pipeline handles a prophage end to end.
It does not establish boundary accuracy, completeness behaviour or detector sensitivity
as general properties — that would need several phage–host pairs and insertion sites in
silico, and a real sequenced lysogen with integration confirmed across *attL* and *attR*
experimentally.

## reference/

- `GRCh38_cdna_sample.fasta` — 936 transcripts sampled from Ensembl
  `Homo_sapiens.GRCh38.cdna.all.fa` with `seqkit sample -s 1234 -p 0.002`
  (seqkit 2.2.0). Serves as the host transcriptome for the `test` profile's
  short-read host removal. It is a decoy sized for wiring checks, not a
  complete transcriptome — real host removal needs the full Ensembl file.

- `adaptors.fa` — 27 Illumina adapter records: Trimmomatic's NexteraPE-PE, TruSeq2-PE,
  TruSeq2-SE, TruSeq3-PE, TruSeq3-PE-2 and TruSeq3-SE sets combined. Recovered from a
  pipeline work directory, md5-identical across four staged copies, then repaired: the
  original was concatenated without trailing newlines, so five record headers had been
  absorbed into the preceding sequence line and did not parse, and the three `PrefixPE`
  pairs collided under one name. Newlines restored and each pair given its set name,
  keeping the `/1` and `/2` suffixes Trimmomatic uses for palindrome pairing. No sequence
  was changed. Original md5 `73b883ef6453ec4718c8ad39733b6d04`.
- `Baltimore_group_ICT_2024_20250225_v3.txt` — Baltimore group lookup, ICTV 2024 release.
  Recovered from a pipeline work directory, md5-identical across eight staged copies.
