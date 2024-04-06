# Procedure Summary

The overall procedure for finishing the project involved the following parts

1. Importing the data from the previous assignment in a non-intrusive and intuitive way.
2. Once the data was imported, decide on which categorical variables of the metadata to model and test.
3. Perform the actual modeling and testing.
4. Generate volcano plot representative of the statistical results.
5. Generate heatmap representative of the changes in gene expression between different variables of categories.
6. Generate a list of genes for use with g:Profiler to perform over-representation analysis.
7. Use g:Profiler to perform over-representation analysis.

# Problems and Solutions

1. For importing the data, there were multiple approaches that were not discussed within the assignment itself due to efforts in limiting scope and topic. For example, one method would have been to simply export the dataframes necessary as spreadsheets and load them in assignment two. This approach would have been the cleanest, however, may have increased complexity in that some variables that were not worth completely exporting may need to be redefined and their values regenerated. The other option is to simply duplicate and extending the contents of the first assignment with the second. This would arguably result in a reduction in navigability and therefore, ultimately, readability as much of the previous content would need to be skipped past before reaching the new material. Finding specific pieces of information may also be harder. Lastly, and the option I went with, was essentially generating a `RData` file automatically at the start of a new document for this assignment and saving it. Furthermore, the document will check if the data is already loaded and skip the described generation process. I liked this method as it's a blend of both the first and second options lending to increased legibility and also including all data and functions generated and written in the first assignment. The negatives include bloated work environment due to potentially various large, unused pieces of data being loaded, as well as relying on correct pathing. These negatives were determined to be rather unimportant as the former won't be an issue for the actual submission as the exported version is being submitted, and the latter for similar reasoning.

2. Deciding on the variable to fit the model and ultimately analyze was fairly simple as a majority of the decision has already been made and justified in assignment 1. To elaborate, in assignment one, we already decided upon focusing on the various phenotypes present in the sample metadata due to their significance in the field. Furthermore, I've elaborated in assignment 1 my personal interests in such phenotypes and their associated gene expressions. An additional category was modeled upon for increased resolution and understanding for the quasi-likelihood gene expression differential analysis.

3. The actual modeling and testing resulted in very little trouble. A majority of time was spent on better understanding the process. Specifically, the `~` function for formulation was researched (left side of the tilde represents the dependent and the right side the independent variables or predictors). Functions such as `model.matrix` and `glmQLFit` were also looked into via the R documentation.

4. This step wasn't too bad as once you understand that a volcano plot is simply a scatter plot whether the y-axis is p-value and the x-axis is the change of what your plotting, it's simply a matter of creating such a scatter plot with pre-existing tools such as `ggplot2`, selecting a scale, labeling, colouring, and interpreting.

5. `ComplexHeatmaps` was a great library that vastly simplified the process of heatmap generation. There were not many hiccups other then the generation taking a long time. After pruning the data via thresholding and rescaling the heatmap, it was able to load much faster.

6. Not many issues here. Stored the product lists for future reference.

7. The `gost` function of the `gprofiler2` was very convenient and returned exactly the required results formatted nicely. I ran into an issue where the results seemed incorrect due to the query set always being of size one and there only being an intersection of size one. Turns out the query object I passed in was a list type which the function didn't understand. `unlist`ing the passed in object resolved the issue. Additionally, also cached the results to speed up compilation times.