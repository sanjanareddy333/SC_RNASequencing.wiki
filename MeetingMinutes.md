Welcome to the SC_RNASequencing MeetingMinutes!

###  Date: Jan 23

## Things discussed:

Reviewed the PCA plots in the New_PCA_Analysis_JAN23 folder, which contain the latest outputs requested by Streeter.

Discussed next analysis steps to improve interpretability of PCA clustering and treatment-level separation.

## Things I have to do (Sanjana):

Do this DE before working on figuring out how to use female PC1/2 to do PCA for males? - **DONE**(**FEMALE_ITS2_DE_ANALYSIS FOLDER**
WT vs Rev, Rev vs RRAC, WT vs RRAC)

Create Venn diagrams with counts and list the top 10 genes for the left, middle, and right overlaps. **DONE**

Use only female-filtered PC1 and PC2 genes to plot both male and female samples.(Need to make changes)

For PCA ellipses, perform unbiased clustering using K-means, and include unknown samples.

Investigate samples 49-1A and 49-1B: Either use genes from PCA loadings, or Use the most highly expressed genes.Explore performing PCA at the spot level instead of slice level.

Sample groupings:

WT: 315A, 315B, 312A, 312B, 317, 314A, 321A, 321B

REV: 42A, 42B, 44-3A, 44-3B, 45-4A, 45-4B

RR: 49-1A, 49-1B

RRAC: 46-2A, 46-2B, 44-2, 45-1A, 45-1B, 45-1C, 45-1D, 45-2A, 45-2B, 45-2C

Unknown: 318, 45-3A, 45-3B, UKA, UKB1, UKB2, UKB3

## Things Streeter will do:

Send a note to Jen: Female-filtered PC1 gene heatmaps by treatment appear the most cohesive. RRAC samples show expression patterns similar to WT for top genes, with distinct or novel expression patterns among lower-ranked genes.



###  Date: Jan 23

## Things discussed:

Went through the venn diagrams and female guided analysis

## Things I have to do (Sanjana):

Remake scatter plot using female PCs, filter out myo and Hb gene first
Labels:
Male triangle
Instead of control, label WT
Female circles
WT1 and 2 can just be WT
Reversa -> REV
RevRev -> RR
RRAC226-> RRAC
 
Sanjana: Avg slices for each treatment group and do PCA (females).
Then use these to do heat maps for the slices.
 
Me: make a treatment group score based on extremes of Venn diagrams to discriminate between groups.
 
For the volcan plots: filter out myocardial and hemoglobin genes
 
Clusters vs clusters: Build gene list for each cluster separately:
-Cluster 4 WT,  REV,  RRAC
-Cluster 5 WT, REV,  RRAC
-Cluster 7 WT, REV, RRAC
-Average of Cluster 4, Average of Cluster 5, Average of Cluster 7
% spots in each cluster ex WT 30% REV 35% RRAC 45%, multiply this percent by each gene expression level to get a weighted average
 
I’m not convinced 45-1 A. B.C.D is RRAC. To see which genes are most differentially expressed in 45-1 vs other RRAC, do differential expression between them. This may help us find genes that are good at discriminating between treatment groups
 
491A and B are adjacent slices but don’t sort next to each other on the heat map by male PCs. It appears this is because B has more macrophages, so it expresses more similarly to Rev than RRAC.

How many unique genes do we have: ~32,000
What is the number of unique genes per spot (e.g. 10,000-32,000)
What is the average UMI per spot? (Is this the unit for Heatmaps Genes Expressed?)

## Things Streeter will do:
Me: make a treatment group score based on extremes of Venn diagrams to discriminate between groups.

 