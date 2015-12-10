The main data structure for saving the results of clustering are the "ClusterDetails" objects, which are structs. These results are then stored in a struct array called Clusters, and saved in .mat files called _Block#_Clusters.mat_. Similarly, the reference clusters are stored as a struct array of clusterDetails objects in the file _Ref_clusters.mat_. 

Here is a quick explanation of the different elements stored in clusterDetails objects (much of this stuff is somewhat addhoc, and you can always add more things to be saved in these output files).

* .pc_vecs: array containing the first 4 principle comps
* .use_pcs: vector indicating the indices of PCs tested (usually the first 4)
* .tdims: index values indicating the set (usually length 4) of voltage samples used
* .init_space: feature space selected from among the initial group tested (before testing template scores)
* .fin_space: final selected feature space
* .LL: log likelihood of GMM
* .dprime: dprime-like measure of cluster separation (larger than 2.5 or so is potentially good)
* .template_it: number of iterations of template matching performed (negative values have different meaning)
* .template_params: struct of parameters used to specify the template scoring procedure
* .templates: the set of template waveforms tested
* .mean_spike: average spike waveform for each cluster (first element is always the background cluster). If there are multiple channels used they will be unfolded into a single vector in the first dim
* .std_spike: SD of spike waveforms for each cluster
* .comp_idx: The classification of each spike into one of the Gaussian components
* .cluster_labels: Cluster assignment for each Gaussian component (1 is background, > 1 is a putative SU)
* .gmm_fit: the gmdistribution object specifying the GMM
* .failed: boolean flag indicating whether the model fitting failed
* .Ncomps: number of Gaussian components used
* .xy_projmat: 4x2 matrix (if 4 features were used) that projects from the feature space used for clustering into a 2d space for visualization (see the funct