# Trials and Tribulations of Assignment #1 Work Through

The final product can be found in [this directory](https://github.com/bcb420-2024/Harrison_Deng/tree/9ba8c33054f0a053e62d45536c956df6eff5bf7e/Homework/Assignment%201) and the [notebook here](https://github.com/bcb420-2024/Harrison_Deng/blob/f19565862335d99884744041cd543e73f8a8c83f/Homework/Assignment%201/a1_deng_yunyang.nb.html).

This assignment was my first time jumping into gene expression analysis. Previously, I only had experience working on the genetic level, looking at genetic variations and performing statistical studies on these. Furthermore, these studies typically were not very visual and a lot more statistical.

Problems:

1. Roughly, the steps involved setting up RStudio, and downloading required packages. Just this step already involved some problems where R kept reporting that there were write permission errors. I eventually fixed this by doing a clean reinstall of R. Specifically, when doing this, it was important to delete all R related files at the user `AppData` `Roaming`, `Local`, and the program files `R` folder. My best explanation for why this happened was that at some point, perhaps through a Windows update, or a RStudio reinstall or something akin to that.

2. Next was identifying the right data set to use. This involved some digging as the original paper made no mention of the supplementary materials (typically this is the case). The Gene Expression Omnibus (GEO) metadata was useful for this. It clearly identified which each supplementary file contained, and the abbreviations used in the filenames. This was accessed via iterating over all values for `data_processing` at `header$data_processing`.

3. RStudio crashing. There's not much I can say about this yet as I still don't exactly know what the problem was, but it kept occurring when I tried to merge the metadata data with the expression data, but it didn't always occur exactly on running that block of code. I know it stopped crashing once I stopped trying to do that. The randomness and inconsistencies make me believe it was some sort of resource leak... I will update this if I ever find out exactly what was the cost.

4. Combining multiple graphs into 1 was a bit interesting, I'm used to using Pandas and Matplotlib on the Python side of things, so using the `par` function was new to me.

5. Interpreting the density plot initially had me a bit confused, the trick is to remember what was learned in statistics course and think about it in terms of probability density chart. It's obviously not exactly that, but the organization is similar.

6. Multi dimensional scaling plots are a new technique I learned while going over the lectures for this assignment. They are useful in that they are a form of dimensional reduction similar to principal component analysis. Once it finds the "key" components, it graphs the samples on a 2D plot based on the distances of these components. Hence, the plot can be very superficially interpreted by visualizing clusters and how different data may be clustered differently.

---

In all, I learned a lot of material here and there are definitely parts I'm only starting to understand.