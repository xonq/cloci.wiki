## Input dataset
*CLOCI* inputs a tab-delimitted file of genome metadata with the following columns: 

```
#genus	species	strain	assembly_path	gffpath
```

or a preassembled [MycotoolsDB](https://github.com/xonq/mycotools). It is important
to adequately sample a cluster's distribution to detect it. I thus generally 
recommend implementing *CLOCI* at least at the subphylum-level. This varies
depending on the lineage's rate of microsynteny decay and the phylogenetic distance 
with which horizontal transfer occurs. 

*CLOCI* fundamentally relies on reconstructing an microsynteny phylogeny that
accurately depicts divergence in gene order between genomes. While *CLOCI*
attempts to automatically detect near single-copy gene families for
reconstructing this tree, it is recommended to explicitly input these
near single-copy genes using the `-f` argument referencing a file of reference genes,
separated by lines. Ideally, these same genes would be used to reconstruct a
phylogenomic tree and the microsynteny topology will be constrained to this
reference phylogenomic tree via the `-c` argument in conjunction with `-r`
for selecting genomes to derive the outgroup branch from.

## Hyperparameters
*CLOCI* default parameters have been tuned for our initial dataset on ~2,250
fungi across the kingdom. These should suffice for circumscribing homologous
loci in most analyses, though the gene cluster family filtering parameters
are ideally determined referencing known clusters from your particular dataset. 
By default, thresholds for all proxies of coordinated gene evolution are set to 0. 
These thresholds will vary for the type of clusters of interest and the
lineage. I recommend compiling a dataset of known cluster reference genes,
running *CLOCI*, identifying those genes in the output, determining the
values for the reference cluster proxies, and then implementing the thresholds.

There are numerous hyperparameters that will drastically affect output quality. 
I suspect our pilot study reached a local maximum in terms of output quality, 
though a global maximum perhaps lies with further hyperparameter tuning. 

## Example
Extract a MycotoolsDB of Agaricomycotina
```bash
mtdb e -l Agaricomycotina > agaricomycotina.mtdb
```

Run *CLOCI* rooting upon the MRCA of two inputted genomes
```bash
cloci -d agaricomycotina.mtdb --root "<OME1>,<OME2>"
```
