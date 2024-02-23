# Data Selection on NCBI
Date Feb 02, 2024

# Steps
1. Go to NCBI website and open [Advanced Search](https://www.ncbi.nlm.nih.gov/gds/advanced/) option.
2. Curate the search criteria desired.
`Search (("Homo sapiens"[Organism] AND ("2022"[PDAT] : "2023/09/01"[PDAT]) AND high throughput sequencing) AND "Homo sapiens"[porgn:__txid9606]) AND "Severe acute respiratory syndrome coronavirus 2"[porgn:__txid2697049]`
3. Go through the 527 results found and pick one that's interesting to me. 
4. Post the selected GEO dataset on [student wiki](https://github.com/bcb420-2024/Student-wiki/wiki/BCB420--2024-Student-Wiki) for feedback.

# Final selection
[Transcriptional profiling of organoid glomeruli isolated from human kidney organoids modelling congenital nephrotic syndrome](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE205647)

# Selected data checklist
- with good coverage ✅ More than 60000 genes with unique Ensembl ID included.
- not much older than ten years (quality!) ✅ Data published on Sep 07, 2022 to GEO.
- with sufficient numbers of replicates ✅ There are 27 samples in total. 
- collected under interesting conditions ✅ Conditions relevant to the research. Point mutation was studied in the iPSC fibroblast cell line (5 of them), and two conditions, including one control, in the patient cell line.
- Contains at least 2 classes, or conditions to enable differential expression calculation ✅ Two cell lines/ condition included. One control iPSC fibroblast cell line and another is iPSC lines from patient blood samples. 
- mapped to unique human gene identifiers ✅ Ensembl gene ID is used. It came with the gene symbol.

# Citation and References (if any)
Dorison A, Ghobrial I, Graham A, Peiris T et al. Kidney Organoids Generated Using an Allelic Series of NPHS2 Point Variants Reveal Distinct Intracellular Podocin Mistrafficking. J Am Soc Nephrol 2023 Jan 1;34(1):88-109. PMID: [36167728](https://www.ncbi.nlm.nih.gov/pubmed/36167728)