> 1. Explain the reasons for using each of the above parameters.

The minimum gene set size of 15 is to prevent bias towards small gene sets where one or two genes in a small gene set may be considered very significant and therefore skew results. Similarly, gene sets that are too large may result in several genes not considered significant despite being numerous, solely due to the sheer size of the gene set. Thus, the max gene set size was set to 200.

The gene set permutation parameter is a form of multiple hypothesis testing correction. Furthermore, the greater the permutations parameter, the more accurate the resulting P-value. As per recommendation of the GSEA documentation, 1000 permutations was selected.

> 2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:
> - What is its pvalue, ES, NES and FDR associated with it.
> - How many genes in its leading edge?
> - What is the top gene associated with this geneset.

For the Mesenchymal sub type:

The top gene set returned was the `HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION`. 
- The P-value is 0; FDR p-value was 0; The ES, and NES, are 0.86538, 2.540406 respectively.
- There were 82 genes in it's leading edge (core enrichment).
- FBN1 was the top gene associated with this geneset.


For the Immunoreactive subtype:

The top gene set returned was the `HALLMARK_INTERFERON_ALPHA_RESPONSE`.
- The P-value is 0; FDR p-value was 0; The ES, and NES, are -0.8557666, -2.903968 respectively.
- There were 52 genes in it's leading edge (core enrichment).
- PROCR was the top gene associated with this geneset.