# Objective

A brief guide through the usage of G:Profiler, an over-representation analysis tool (ORA).

# Questions

> 1. What is the top term returned in each data source?

- GO:BP's top term was "immune system process"

- REAC's top term was "immune system"

- WP's top term was "Allograft rejection"

> 2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

- GO:BP's top term was "immune system process" has a gene set size (T) of 2776

- REAC's top term was "immune system" has a gene set size (T) of 2052

- WP's top term was "Allograft rejection" has a gene set size (T) of 88.

> 3. How many genes from our query are found in the above genesets?

- GO:BP's top term was "immune system process" has 290 from our query within its geneset

- REAC's top term was "immune system" has 222 from our query within its geneset

- WP's top term was "Allograft rejection" 32 from our query within its geneset

> 4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

Yes, this limits the gene set minimum and maximum sizes to 5 and 200 respectively.

- GO:BP's top term is now "antigen processing and presentation" now has a size of 115 where 44 of our query is within this gene set.

- REAC's top term is now "Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell" now has a size of 181 where 47 of our query is within this gene set.

- WP's top term is still "Allograft rejection" due to it's original size being quite small but larger than 5. It still is of size 88 with 32 of our query within the gene set.

> 5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

According to [M Chen et. al.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6207081/), the 4 ovarian cancer expression subtypes are:

> (i) an immunoreactive expression subtype associated with infiltration of immune cells, (ii) a low stromal expression subtype with high levels of circulating CA125, (iii) a poor prognosis subtype displaying strong stromal response, correlating with extensive desmoplasia, and (iv) a mesenchymal subtype with high expression of N/P-cadherins.

In our case, our results closely associate with the immunoreactive expression subtype due to the large set of results containing gene sets pertinent to the immune response system.