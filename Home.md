Welcome to the rvis-sbol wiki!

## Concerning rvis-sbol

Thanks for considering rvis-sbol, I hope you find it helpful with your work. Rvis-sbol was developed to visualise standardised genomic features of synthetic biology (SBOL3 standards) and demonstrate functionalities of genetic circuits. Functions to plot those elements can be easily called in the same way as other ggplot2 functions, with high flexibility to add those elements as annotations to visualise NGS data analysis. Currently, Rvis-sbol allows you to plot those features below:
1. genes or CDS (geom_cds())
2. terminators (geom_terminator())
3. polymers (geom_polymer())
4. promoters (geom_promoter())
5. ribozyme binding sites (geom_rbs())
6. activation (geom_activation())
7. repression (geom_repression())

![](https://github.com/lynceuslq/rvis-sbol/blob/main/example/features1.png)
***

Notice: The package is still under development to demonstrate more cellular components and interactions.

## Manual

### Drawing genomic features and regulation units according to their loci
First of all, you need to prepare a data frame containing the information of features and regulations to plot. Usually, those information can be extracted from a GFF, GTF or GB file, or you can build from your own designs. A data frame for rvis-sbol to plot may look like this picture below, 

![](https://github.com/lynceuslq/rvis-sbol/blob/main/example/datatype.png)

which can be extracted from off file in the example directory with the codes below,
```{r}
gff_file <- read.table("induction.cir.gff", header=F, sep="\t")
gene_tab_plot <- subset(gff.proc.func(gff_file))
gene_tab_plot <- gene_tab_plot[,c(2:5,7)]
```