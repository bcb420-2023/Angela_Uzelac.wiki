# G:Profiler

## Objective
* 
*

## Duration

Expected: 1 hr

Actual: 

## Task

Use this list of genes:[genelist.txt](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) as your query set and run a [g:profiler](https://biit.cs.ut.ee/gprofiler/gost) enrichment analysis with the following parameters:

Data sources : Reactome, Go biological process, and Wiki pathways
Multiple hypothesis testing - Benjamini hochberg


## Procedure

* copied and pasted the gene list from https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt
* chose the specified parameters (why did we not choose no electronic annotations?)
* ran query
* chose Select Ensembl ID with most GO annotations
* for those that had no GO annotations chose the top one because it wouldn't select it automatically



## Results

### What is the top term returned in each data source?

Immune System Process

### How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

### How many genes from our query are found in the above genesets?

### Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

### Which of the 4 ovarian cancer expression subtypes do you think this list represents?

### Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?

## Conclusion and Outlook
* 
*

## References

