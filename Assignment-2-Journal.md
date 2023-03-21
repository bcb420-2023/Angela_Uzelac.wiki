# Assignment 2 - [Differential Gene expression and Over-Representation Analysis](https://q.utoronto.ca/courses/294979/assignments/990545)

## Objective
* document progress while working on assignment 2

## Duration

Day 1: 5 hrs

Day 2: 5 hrs

Day 3: 7 hrs

Day 4: 3 hrs

Day 5: 5 hrs

## Procedure

* re-run previous assignment
* use write.table to save the data from the final normalized counts data into a file
* got an error with ComplexHeatmap::Heatmap() so tried using pheatmap, stats::heatmap, and gplots::heatmap.2() instead
* whenever I try to specify the color or color ramp I get this error: "Error in color[1] : object of type 'closure' is not subsettable"


* the gene of interest here is actually IGF2 (which is also the HGNC symbol which works nicely) - ENSG00000167244
* we have this in the table of normalized counts, can use this to do t-test to determine null and alt hypothesis
* found this info at [GeneCards](https://www.genecards.org/cgi-bin/carddisp.pl?gene=IGF2)

* take expression data for only igf2
* separate samples into control, bipolar, and schizo
* t(): pass a df or matrix, returns the transpose (flipped sideways, rows become cols and cols become rows)
* combined bipol and scz sample data into combined disease samples then ran t-test between control and sample
* [t-test](https://www.investopedia.com/terms/t/t-test.asp): A t-test is an inferential used to determine if there is a significant difference between the means of two groups and how they are related. T-tests are used when the data sets follow a normal distribution and have unknown variances. Mathematically, the t-test takes a sample from each of the two sets and establishes the problem statement. It assumes a null hypothesis that the two means are equal. The assumed null hypothesis is accepted or rejected accordingly. If the null hypothesis qualifies to be rejected, it indicates that data readings are strong and are probably not due to chance.
* therefore we reject the null hypothesis




### Referencing

* added the following citations to the bibliography2.bib file in bibtex format:
    * G:profiler
    * the associated paper
    * all packages used (pheatmap, ComplexHeatmap, circlize, edgeR)---- not using complex heatmap and circlize
* had to find those citations, just typed `citation("pheatmap")` in R
* for edgeR had to do `print(citation("edgeR"), bibtex=TRUE)`

## Results


## Conclusion and Outlook
* 
*

## References

