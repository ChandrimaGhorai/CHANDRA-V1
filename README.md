<img width="1886" height="226" alt="image" src="https://github.com/user-attachments/assets/c579a94c-a928-4951-b0ce-6ad679b62198" /># CHANDRA-V1
CHANDRA stands for Conserved-domain, Host-independent Assembly and Nucleic-acid Diagnostics from RNA-seq Archives. It is a specialized, two-tier bioinformatics pipeline engineered to mine high-throughput sequencing archives for viral pathogen discovery without relying on host reference genomes.
**Data Fetching :** Python Requests API + ENA Portal API (for automated accession querying and streaming). 
**Quality Control & Trimming:** fastp (for ultra-fast adapter detection, poly-G tail trimming, and quality filtering). 
T**ier-1 Pan-Viral Screening:** DIAMOND (blastx mode) against sliced Pfam conserved motifs (database prepared using HMMER (hmmsearch / domtblout) and NCBI Entrez/SeqIO). 
**Taxonomic Scoring & Filtering:** Custom Pandas dataframes and regex parsing engines. 
**Tier-2 Deep Recruitment:** DIAMOND (makedb & blastx) against user-uploaded multi-sequence family FASTA databases. 
**De Novo Assembly:** SPAdes (spades.py) configured with paired-end inputs and optimized k-mer stringency (-k 77). 
**Diagnostic Validation & Reporting**: DIAMOND (blastx vs family reference at strict 1e-10 E-value), Pandas reporting, and automated Excel export (pandas.to_excel). 
<img width="1886" height="226" alt="image" src="https://github.com/user-attachments/assets/2f3d2f3d-95df-45df-9865-6c07511989f2" />
