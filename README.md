# Pipeline bioprospecting in silico peptida RALF dari genom Cyperus
Salsabila (242410103032) – Informatika, Universitas Jember

## Ringkasan
Satu paragraf: tujuan, 4 genom Cyperus, tBLASTn → HMM/motif/SignalP → klaster → ColabFold-Multimer → skor komposit.
Hasil bersifat prediksi. Validasi 6A5E tidak lolos (RMSD 11,0 Å), sehingga klaim peringkat dibatasi.

## Urutan menjalankan
1. notebooks/01_genomics.ipynb          (Tahap 1–3 awal)
2. notebooks/02_filter_klaster_filogeni.ipynb  (Tahap 3–4) – langkah manual: SignalP 6.0 web server
3. notebooks/03_validasi_peringkat.ipynb       (Tahap 5–6, GPU T4) – langkah manual: HPEPDOCK web server

## Struktur folder Google Drive yang dibaca notebook
Bioinformatika_RALF/dataset/genome, dataset/protein, dataset/hmm, results/...

## Data
Aksesi genom: GCA_042767885.1, GCA_050947265.1, GCA_052426515.1; C. fuscus OZ210602.1, OZ210603.1,
OZ210605.1, OZ210609.1, OZ210612.1. Struktur acuan: PDB 6A5E. Query: UniProt A0A4U6TG74, dll.

## Versi dan seed
ColabFold 1.6.3 (AlphaFold2-Multimer v3), BLAST+ 2.12.0, HMMER 3.4, CD-HIT 4.8.1, MAFFT 7.505,
IQ-TREE 2.0.7, Biopython 1.85, DockQ 2.1.3; seed 12345; GPU Tesla T4.

## Keterbatasan
1 model per kompleks; HPEPDOCK dipotong 30 residu; bias MSA pada kontrol acakan; skor = prioritas relatif.


Sel penetapan klade pada notebook 03 (Tingkat 2) belum menghasilkan keluaran karena label klade acuan belum dipetakan. Kandidat dikelompokkan menurut ciri motif dan RRXL (results/phylo/kelas_ciri_kandidat.csv)
