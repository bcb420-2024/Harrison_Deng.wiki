# The General Outline of Steps

1. Load previous research data and summarize. There wasn't much issue here. See a more detailed explanation in the journal entry for assignment 2. This time, there were more options for importing another notebook's data, but I continued using my previously explained method for the same reasons as previously explained.

2. We calculated the rank by the following formula: `-log(pval, base = 10) * sign(logFC)`. There was no significant issues other than understanding that the `sign` function simply returns a vector of the sign of the input in the form of negative, and positive `1`'s.

3. Running GSEA was practically very similar to the practice run in the journal entry for learning how to use GSEA. 

4. Cytoscape. Asides from the large problem in cytoscape as described in the below section regarding the overarching problems that caused the most headaches. Editing in cytoscape was very different from what I typically expect from a graph editor. Ultimately, I ended up using a combination of the annotation suite and simply exporting as an SVG and editing the SVG. Cytoscape has many great extensions such as EnrichmentMap which I'm sure I will continue to use in the future.

5. Annotate the SVG. This step was rather simple as well given the suite of extensions, critically, the AutoAnnotate extension. A small issue I had was that sometimes, the word's selected for the title of a grouping didn't necessarily contain a key part of a title, for example, `2 signaling pathway` was meant to be `IL 2 signaling pathway`, which is a lot more informative than the former. The results were simply edited to include the IL.

6. Generate Summary Enrichment network. I didn't really have a great way of presenting this until I used the stack layout and made some final adjustments. 

7. A post-analysis was performed. I opted to add a signature gene set dataset to the original enrichment map. This step was actually really interesting and produced some fascinating results but I ran into the issue of the text annotating each node being the link due to the description field that was being used as the visual node text being set to the description field. Changing the field to the name fixed the problem for the added signature nodes but this made the original enrichment map nodes, which relied on the description field as the name to display a cleaner name, to use less legible names. I had no solution to this and opted to keep it as is, simply moving the names around to ensure legibility.

# The Large Problems and Solutions

1. Cytoscape wouldn't launch despite installation giving no errors.

- This was actually a fairly troublesome issue. I ended up finding multiple online discussions regarding similar problems ("[Why does Cytoscape not launch for most users on a Windows system?](https://stackoverflow.com/questions/77076765/why-does-cytoscape-not-launch-for-most-users-on-a-windows-system)" and "[Cytoscape does not run on Windows 11](https://stackoverflow.com/questions/75228796/cytoscape-does-not-run-on-windows-11)" for example).

- The solution for me was less of a solution and more of a work around where going to the install directory of Cytoscape in the `program files` of windows and run the included batch command line file (`.bat` file).

2. GSEA generates paths that may be invalid on Windows when run via command line on another computer (server instance).

- GSEA seems to utilize a lot of symbols in the results folder, fine for a human to read still, but Windows and Linux seems to have different requirements, and specifically, Linux's requirements for paths seem less strict. It may also have been a file name length as some GSEA files were quite long (see [Windows 10 "Enable NTFS long paths policy" option missing](https://superuser.com/questions/1119883/windows-10-enable-ntfs-long-paths-policy-option-missing)).

- I sort of cheated in that I never solved the problem programmatically or changed any Windows restrictions. I instead opted to simply use Windows Subsystems for Linux (WSL) and run whatever local analysis on the GSEA product I needed there.