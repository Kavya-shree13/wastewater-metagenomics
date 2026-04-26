# Wastewater Metagenomics — Multi-Pathogen Surveillance

Shotgun metagenomics pipeline for AMR detection, bacterial taxonomy, and viral community analysis from wastewater samples.

## Samples
| SRA Accession | Read Pairs | Notes |
|---|---|---|
| SRR12596165 | 405,861 | Low depth |
| SRR12596166 | 443,621 | Low depth |
| SRR12596168 | 399,547 | Low depth |
| SRR23998359 | 34,048,348 | Primary sample |

## Pipeline
1. FastQC + MultiQC — Quality control
2. Trimmomatic — Adapter trimming
3. Bowtie2 (GRCh38) — Host removal
4. MEGAHIT — Metagenomic assembly
5. MetaPhlAn4 — Bacterial taxonomy
6. Kraken2 + Bracken — Viral taxonomy
7. AMRFinderPlus — AMR detection (primary)
8. ABRicate — AMR cross-validation
9. VIBRANT — Viral contig identification

## Key Results
- 65 AMR genes detected in SRR23998359 across 13 resistance categories
- tet(X2) — tigecycline resistance at 100% identity
- 2,022 viral contigs identified by VIBRANT
- Viral community dominated by Crassvirales bacteriophages

## Repository Structure
results/amr/          — AMRFinderPlus + ABRicate outputs
results/taxonomy/     — MetaPhlAn4 + Kraken2 + Bracken
results/vibrant/      — VIBRANT viral contigs
scripts/              — Trimmomatic logs
docs/                 — MultiQC report
## Author
Kavyashree | April 2026
