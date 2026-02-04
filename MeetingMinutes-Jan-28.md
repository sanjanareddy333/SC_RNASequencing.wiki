
###  Date: Jan 28

## Things discussed:

Went through the venn diagrams and female guided analysis

## Things I have to do (Sanjana):

Remake scatter plot using female PCs, filter out myo and Hb gene first **(DONE : path for result folder FEMALE_GUIDED_COMBINED_PCA_RESULTS )**
Labels:
Male triangle
Instead of control, label WT
Female circles
WT1 and 2 can just be WT
Reversa -> REV
RevRev -> RR
RRAC226-> RRAC

 
 
For the volcan plots: filter out myocardial and hemoglobin gene DE anlaysis **(DONE : path for result folder FEMALE_ITS2_DE_RESULTS )**
 
Clusters vs clusters: Build gene list for each cluster separately:
-Cluster 4 WT,  REV,  RRAC
-Cluster 5 WT, REV,  RRAC
-Cluster 7 WT, REV, RRAC
-Average of Cluster 4, Average of Cluster 5, Average of Cluster 7
% spots in each cluster ex WT 30% REV 35% RRAC 45%, multiply this percent by each gene expression level to get a weighted average
**(DONE : path for result folder CLUSTER_ANALYSIS )**
 
I’m not convinced 45-1 A. B.C.D is RRAC. To see which genes are most differentially expressed in 45-1 vs other RRAC, do differential expression between them. This may help us find genes that are good at discriminating between treatment groups
**(DONE : path for result folder RRAC226_DE_ANALYSIS )**
 
491A and B are adjacent slices but don’t sort next to each other on the heat map by male PCs. It appears this is because B has more macrophages, so it expresses more similarly to Rev than RRAC.

Sanjana: Avg slices for each treatment group and do PCA (females).
Then use these to do heat maps for the slices.( Pending)
 

How many unique genes do we have: ~32285
What is the number of unique genes per spot (e.g. 10,000-32,000)
What is the average UMI per spot? (Is this the unit for Heatmaps Genes Expressed?)

## Things Streeter will do:
Me: make a treatment group score based on extremes of Venn diagrams to discriminate between groups.
