**CHANDRA** stands for Conserved-domain, Host-independent Assembly and Nucleic-acid Diagnostics from RNA-seq Archives. It is a specialized, two-tier bioinformatics pipeline engineered to mine high-throughput sequencing archives for viral pathogen discovery without relying on host reference genomes.

Step-by-Step Architecture:-
**Data Fetching :** Python Requests API + ENA Portal API (for automated accession querying and streaming). 

**Quality Control & Trimming:** fastp (for ultra-fast adapter detection, poly-G tail trimming, and quality filtering). 

T**ier-1 Pan-Viral Screening:** DIAMOND (blastx mode) against sliced Pfam conserved motifs (database prepared using HMMER (hmmsearch / domtblout) and NCBI Entrez/SeqIO). 

**Taxonomic Scoring & Filtering:** Custom Pandas dataframes and regex parsing engines. 

**Tier-2 Deep Recruitment:** DIAMOND (makedb & blastx) against user-uploaded multi-sequence family FASTA databases. 

**De Novo Assembly:** SPAdes (spades.py) configured with paired-end inputs and optimized k-mer stringency (-k 77). 

**Diagnostic Validation & Reporting**: DIAMOND (blastx vs family reference at strict 1e-10 E-value), Pandas reporting, and automated Excel export (pandas.to_excel). 
