# Creating a Docker Image to Host RStudio and Using It

This homework assignment introduced the idea of creating `Dockerfile`s and how to use them. I created a `Dockerfile` to build on top of `bcb420-base-image:winter2024` image with R packages `DESeq2` and `pheatmap`. The created image was then used to create a short RNotebook to calculate the log fold change of some gene expression data.

## Steps to Creating an Image

1. Create a `Dockerfile` ( a file literally called `Dockerfile`). It's important to make sure there is no extension such as `.txt`.
2. Add the line `FROM risserlin/bcb420-base-image:winter2024` where the `FROM` docker command indicates we are starting with the `risserlin/bcb420-base-image:winter2024` image.
3. Then, the `RUN` Docker command was used as follows:

```R
RUN R -e 'install.packages(c("pheatmap"))'
RUN R -e 'BiocManager::install(c("DESeq2"))'
```
Where the command run was `R` with the argument `-e` to indicate to the R shell that we want to run the string `install.packages(c("pheatmap"))`. This was repeated except with the `BiocManager::install` R function for `DESeq2`.
4. The command `docker build -t hw1 <path to folder containing the docker file>` builds the image from the previously created docker file. The `-t hw1` assigns the name `hw1` to the created image.

## Using the Image to Instantiate an RStudio Instance

The next steps are to instantiate a container from the created image by using the `docker run` command (similar to entries in J1). The password of the instance will be whatever is set by the `PASSWORD` environment variable passed to the container via `-e`. In this case, the password is `changeit`.

```bash
docker run -e PASSWORD=changeit  -v ${pwd}:/home/rstudio/projects -p 8787:8787 hw1
```

## Creating a RNotebook and Using Libraries

The RStudio instance can be accessed via `http://localhost:8787` and signed in with the username `rstudio` and the password set by the `PASSWORD` environment variable.

## Additional Notes

Figuring out how to do the fold change was harder than expected. My initial instinct was to simply calculate the difference between the conditioned values and the control values but checking the [`DESeq2` Bioconductor page](https://bioconductor.org/packages/release/bioc/html/DESeq2.html) revealed a paper mentioning a fold change calculation. I then checked the `DESeq2` documentation via `?DESeq` in R. This revealed the steps needed to perform the fold change calculations. To see each step, checkout the `.Rmd` file under `Homework/Assignment 1/Projects/`.
