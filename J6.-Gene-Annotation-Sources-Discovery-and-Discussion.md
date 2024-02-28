# Discovery and Discussion of Gene Annotation Sources

1. What sort of data is it? What sort of information does it offer us?

IntOGen, or Integrative Oncogenomics is a interactive database of different mutations occurring within different genes at different frequencies. It does this with a ingress process involving pre-processing, and several methods for determining cancer driver genes and the associated mutations within. The product is the determination of whether or not a specific gene is a cancer driver, and the mutations within the gene for such an identification to be made. It displays the mutation frequency in association with the different known coding regions of the gene for an insightful picture of what mutations may be located where, and how it may be associated with which cancers.

2. When and where was it published? Was it published?

It was published in the Nature Reviews Cancer Cancer in the 10th of August 2020. Despite being published in 2020, the latest version was released in 2023 with project change tracking performed by [BitBucket at their Intogen page](https://bitbucket.org/intogen/workspace/repositories/).

3. Is this annotation set updated regularly or is it a static source?

The pipeline generating the annotations may update and change, along with the method of browsing the annotations. Such changes are all tracked, as previously mentioned, by their [BitBucket at their Intogen page](https://bitbucket.org/intogen/workspace/repositories/).

4. Where can I find this data? (link to the download web address or ftp site or publication where it can be found)

IntOGen's main UI is a search page where gene identifiers may be searched for along with several other capabilities. This page can be found at [www.intogen.org](https://www.intogen.org/).

5. How is the data formatted and released? Does it exist in some sort of standard file format?

The entire catalog of driver genes can be downloaded in a tab separated values (TSV) file format for browsing. It also seems several therapeutic agents interaction catalogue data sets are available in similar formats.

Further, more specific data regarding separate genes, the mutations within, and the associated consequence may also be downloaded as a TSV file. Graphical versions of data is also made publicly available for download as various common formats such as PNG, JPEG, SVG, and PDF.

6. What identifiers are associated with these annotations?

Ensembl ID and HUGO symbols are both associated with all genes. Downloaded datasets, as of the latest version seem to primarily use HUGO symbols. 