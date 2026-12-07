# Data

Berkas data mentah (genom ±1 GB) tidak disimpan di repositori ini. Unduh sendiri dari sumber di bawah,
lalu letakkan di folder Google Drive seperti yang dibaca notebook: `Bioinformatika_RALF/dataset/...`

## Genom Cyperus (NCBI GenBank) → dataset/genome/
| Spesies | Aksesi | Berkas yang dipakai notebook |
|---|---|---|
| Cyperus iria | GCA_042767885.1 | GCA_042767885.1_ASM4276788v1_genomic.fna |
| Cyperus rotundus (assembly 1) | GCA_050947265.1 | GCA_050947265.1_ASM5094726v1_genomic.fna |
| Cyperus rotundus (assembly 2) | GCA_052426515.1 | GCA_052426515.1_ASM5242651v1_genomic.fna |
| Cyperus fuscus (5 kromosom: 4, 5, 7, 11, 14) | OZ210602.1, OZ210603.1, OZ210605.1, OZ210609.1, OZ210612.1 | seqdump_cyperus_filtered.txt |

Cara mengunduh: halaman genom NCBI (cari aksesi di ncbi.nlm.nih.gov/datasets/genome/), unduh berkas
genomik FASTA (.fna). Untuk C. fuscus, unduh kelima aksesi kromosom dari NCBI Nucleotide sebagai satu FASTA.
Kromosom C. fuscus dipilih karena memuat hit pada pencarian BLAST web awal.

## Protein (UniProt) → dataset/protein/
- Query domain C-terminal RALF1 Setaria viridis: A0A4U6TG74 (residu 64–111)
- RALF Arabidopsis thaliana: RALF23 Q9LUS7, RALF1 Q9SRY3, RALF22 Q9MA62
- RALF acuan (36 protein RALF/RALF-like A. thaliana): hasil pencarian gen RALF di UniProtKB
- Kontrol non-RALF: defensin A. thaliana (reviewed) O22866, O22867, O22869

## Profil HMM → dataset/hmm/
- Pfam PF05498 (RALF). Diunduh otomatis oleh notebook 02 dari InterPro.

## Struktur acuan
- PDB 6A5E (kompleks RALF23–FERONIA–LLG2). Diunduh otomatis oleh notebook 03 dari RCSB.
