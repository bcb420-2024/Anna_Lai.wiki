# GSEA Analysis
Date March 19, 2024

# Steps
1. Download the file [MesenvsImmuno_RNASeq_ranks.rnk](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk) from GitHub.
2. Open the [GESA Offical Website](https://www.gsea-msigdb.org/gsea/index.jsp) and download the software for analysis. The version GSEA_Win_4.3.3 was downloaded. 
3. Open the software,  go to run GESA Preranked, expand on the basic fields, change the max size to 200, min size to 15.

Note there is a recent update to the [Barder Lab Geneset](https://pfocr.wikipathways.org/). 

## Parameters used:

* Gene set = [Human_GOBP_AllPathways_noPFOCR_no_GO_ies_March_01_2024.gmt](http://download.baderlab.org/EM_Genesets/March_01_2024/Human/symbol/Human_GOBP_AllPathways_noPFOCR_with_GO_iea_March_01_2024_symbol.gmt) Can be found here: [Link to data folder](http://download.baderlab.org/EM_Genesets/March_01_2024/Human/)
* Chip = Huhman_AFFY_HG_U133_MSIgDB.v2023.2.Hs.chip

## Errors encountered
`After pruning, none of the gene sets passed size thresholds.`

``` 
<Error Details>

---- Full Error Message ----
Multiple rows mapped to the symbol ''RRM2'. This is not allowed in Remap_only m ...

---- Stack Trace ----
# of exceptions: 1
------Multiple rows mapped to the symbol ''RRM2'. This is not allowed in Remap_only mode.------
xtools.api.param.BadParamException: Multiple rows mapped to the symbol ''RRM2'. This is not allowed in Remap_only mode.
	at org.gsea_msigdb.gsea/edu.mit.broad.genome.alg.DatasetGenerators.collapse(DatasetGenerators.java:194)
	at org.gsea_msigdb.gsea/xtools.gsea.GseaPreranked.getRankedList(GseaPreranked.java:175)
	at org.gsea_msigdb.gsea/xtools.gsea.GseaPreranked.execute(GseaPreranked.java:97)
	at org.gsea_msigdb.gsea/edu.mit.broad.xbench.tui.TaskManager$ToolRunnable.run(TaskManager.java:391)
	at java.base/java.lang.Thread.run(Unknown Source)

```
 
# Questions and Answers
1. Explain the reasons for using each of the above parameters.
2. What is the top gene set returned for the Mesenchymal sub type? 

* What is its pvalue, ES, NES and FDR associated with it.
* How many genes in its leading edge?
* What is the top gene associated with this geneset.

3. What is the top gene set returned for the Immunoreactive subtype? 

* What is its pvalue, ES, NES and FDR associated with it.
* How many genes in its leading edge?
* What is the top gene associated with this geneset.
        
# References (if any)
https://baderlab.github.io/Cytoscape_workflows/EnrichmentMapPipeline/Protocol2_createEM.html
https://baderlab.github.io/CBW_Pathways_2023/gsea_mod3.html

