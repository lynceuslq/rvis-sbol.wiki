Welcome to the rvis-sbol wiki!

## Concerning rvis-sbol

Thanks for considering rvis-sbol, I hope you find it helpful with your work. Rvis-sbol was developed to visualise standardised genomic features of synthetic biology (SBOL3 standards) and demonstrate functionalities of genetic circuits. Functions to plot those elements can be easily called in the same way as other ggplot2 functions, with high flexibility to add those elements as annotations to visualise NGS data analysis. Currently, Rvis-sbol allows you to plot those features below:
1. genes or CDS (`geom_cds()`)
2. terminators (`geom_terminator()`)
3. polymers (`geom_polymer()`)
4. promoters (`geom_promoter()`)
5. ribozyme binding sites (`geom_rbs()`)
6. activation (`geom_activation()`)
7. repression (`geom_repression()`)

![](https://github.com/lynceuslq/rvis-sbol/blob/main/example/features1.png)
***

Notice: The package is still under development to demonstrate more cellular components and interactions.

## Manual

### Drawing genomic features and regulation units
First of all, you need to prepare a data frame containing the information of features and regulations to plot. Usually, those information can be extracted from a GFF, GTF or GB file, or you can build from your own designs. A data frame for rvis-sbol to plot may look like this picture below, 

![](https://github.com/lynceuslq/rvis-sbol/blob/main/example/datatype.png)

which can be extracted from Gff file in the example directory in the repo with the codes below,
```{r}
gff_file <- read.table("induction.cir.gff", header=F, sep="\t")
gene_tab_plot <- subset(gff.proc.func(gff_file))
gene_tab_plot <- gene_tab_plot[,c(2:5,7)]
```

Once you have some table of genetic elements and their loci to play with, let's draw a simple figure indicating the positions of CDS and promoters along the chromosome with the codes below,
```{r}
ggplot() + 
geom_cds(data = subset(gene_tab_plot, chr == "0x41v70" & type == "gene"), 
         aes(xmin=start, xmax=end, y=0, group = gene, label = gene , fill =gene), 
         fontsize=5, h =0.01, show.legend = F) + 
geom_promoter(data = subset(gene_tab_plot, chr == "0x41v70" & type == "promoter"), 
              aes(x=start, y=0, label = gene, col = gene), 
              show.legend = F)
```
and you should see this plot,

![](https://github.com/lynceuslq/rvis-sbol/blob/main/example/Rplot07.png)

Here, the y option in aes() only corresponds to the height (y axis) to plot our features, you can use this wisely to align features with NGS analyses and adjust the position of feature layers easily.

### Themes and facets
Just as other Ggplot graphs, you can apply themes and other ornaments to the layer of genetic features. To make your plots prettier, you can use the theme called `theme_gc()` in this package (codes adapted from Gggenes package), in which y in `aes()` of each geoms can be selected from (-2, -1.5, -1, -0.5, 0) to adjust the position of elements. Facets can also be applied or inherited, they work particular well when plotting features from different chromosomes. You may try the codes below to adjust themes and facets,
```{r}
ggplot() + 
geom_cds(data = subset(gene_tab_plot, type == "gene"), 
         aes(xmin=start, xmax=end, y=0, group = gene, label = gene , fill =gene), 
         fontsize=5, h =0.01, show.legend = F) + 
geom_promoter(data = subset(gene_tab_plot, type == "promoter"), 
              aes(x=start, y=0, label = gene, col = gene), 
              show.legend = F) +
facet_wrap(~chr) + 
theme_gc()
```
Then you may get this plot,

![](https://github.com/lynceuslq/rvis-sbol/blob/main/example/Rplot08.png)

### Demonstrate gene regulation networks
`geom_repression()` and `geom_activation` allow you apply genetic regulations to your graphs, yet, the data frame you feed those function can be a little different. The `xmin` in `aes()` options for regulation geoms should be the position of donor of regulation signals and `xmax` for the receptor elements. Therefore, a data frame indicating genetic regulations may look like this:

![](https://github.com/lynceuslq/rvis-sbol/blob/main/example/regulation_datatype.png)

With this `regulation_tab`, you can apply repression effects on the plots with CDS and promoters we drew above. Try the codes below,
```{r}
ggplot() +
  geom_repression(data = regulation_tab, 
                  aes(xmin=donorloc, xmax=receptorloc , y=0, col =gene), 
                  fontsize=5, h =0.07, show.legend = F) +
  geom_cds(data = subset(gene_tab_plot, type=="gene"), 
           aes(xmin=start, xmax=end, y=0, group = gene, label = gene , fill =gene), 
           fontsize=5, h =0.01, show.legend = F) +
  geom_promoter(data = subset(gene_tab_plot, type=="promoter"), 
                aes(x=start, y=0, label = gene, col = gene), 
                fontsize=4, r = 0.01, show.legend = F) +
  geom_text_repel(data = subset(gene_tab_plot, type=="promoter"), 
                  aes(x=start, y=0, label = gene), 
                  check_overlap = F, show.legend = F, size=2, nudge_y = -0.005, angle = 0,
                  segment.color = 'grey'
                  ) + 
  theme_gc() + facet_wrap(~chr)
```

And below is the figure you may get,

![](https://github.com/lynceuslq/rvis-sbol/blob/main/example/Rplot09.png)

Please note that here we engaged `geom_text_repel()` from ggrepel package to label those promoters and you can also apply this useful functions to label other features.

### Apply the layers of genetic features to the plots of other analyses
The elements of Rvis-sbol was designed to fit in any plots of genomics and synthetic biology as annotations. Here, I use RNAP flux analysis on the synthetic genetic circuits as an example. The RNAP flux data was obtained from the article by Borujeni 2020, in which RNAP flux was characterised from transcription profiles of RNA-seq. The example data can be found in the example directory as "RNAP_flux_profile.tsv". You can use the codes below to align  rvis-sbol features and RNAP flux profile by positions on the plasmid.
```{r}
plot2 <- read.table(file="RNAP_flux_profile.tsv", header=T, sep = "\t")
post=-round(max(plot2$value) / 10)
ggplot(plot2) + geom_line(aes(x=loci , y=value, color=label), show.legend = F) + 
  facet_wrap(~label, ncol=1, scales = "free_y") +
   geom_cds(data = subset(gene_tab_plot, type =="gene" & chr == "0x41v70"), aes(xmin=start, xmax=end, y=post, group = gene, label = gene , fill =gene), h =0.01, show.legend = F) +
    geom_promoter(data = subset(gene_tab_plot, type =="promoter" & chr == "0x41v70"), aes(x=start, y=post, label = gene, col = gene), fontsize=2, r = 0.01, show.legend = F) +
   geom_text_repel(data = subset(gene_tab_plot, type =="promoter" & chr == "0x41v70"), aes(x=start, y=post*1.5, label = gene), check_overlap = F, show.legend = F, size=2, nudge_y = -0.05, angle = 0, segment.color = 'grey')
```
Then you may get this plot,

![](https://github.com/lynceuslq/rvis-sbol/blob/main/example/Rplot10.png)


### Acknowledgment 
Lots of thanks to gggenes package, which gave me the idea to develop the package for better visualisation of data analyses of synthetic biology. And huge thanks to the study Borujeni 2020 from Voigt lab, from which I adapted circuit designs and RNA-seq datasets. 

### Citation
It is such an honour for me if you find rvis-sbol helpful in your work, please just cite this page and recommend it to your friends and colleagues. 