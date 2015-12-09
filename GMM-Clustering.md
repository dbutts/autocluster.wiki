Given a set of features, a key step is fitting a good model to the data distribution in that space. Here we use Gaussian Mixture Models (GMMs) to do this, since fitting them is fast, flexible, and pretty robust. In many cases, the distribution of a given cluster is highly non-Gaussian though (particularly for the distribution of 'background' spikes), so it's VERY helpful to use multiple Gaussians to model some clusters. Thus, we'll need to carefully distinguish (and keep track of) the Gaussian **components** in the model, and the unique spike **clusters** that we care about at the end of the day (i.e., each cluster can contain multiple Gaussian components). Also, because GMMs are fit using EM, the results can be quite sensitive to how the models are initialized, so that's a very important step when trying to automatically fit good GMMs.

**Note**: The code uses Matlab's gmdistribution class, which I think needs R2014 or later.

## Initial (from scratch) clustering:
The main autoclustering pipeline is handled by _detect_and_cluster_init_. 
* After detecting spikes, this function calls _autocluster_init_. This function will try to automatically fit initial clusterings using a range of different spike features. For a given set of spike features, it will use the function _GMM_fit_ to fit a 2-component GMM (_GMM_fit_ is more general than that, see below). _autocluster_init_ then tries adding a certain number of additional Gaussian components to the model the background cluster (this is ad-hoc, but it is very often useful). _autocluster_init_ will try this for each set of spike features that it tests, and then select the features that provide the best separation. 
* After that, _detect_and_cluster_init_ will check whether its spike detection threshold is set too high (if it's missing spikes from a putative SU). If so, it will try lowering the threshold, retriggering spikes, and reapplying the current clustering, until its satisfied).
* Finally, _detect_and_cluster_init_ will try adding additional SU clusters to the model, by splitting the background cluster. Basically, it will take the set of spikes currently assigned to the background, and fit a 2-component GMM using _GMM_fit_. As long as it keeps identifying clusterable SUs it will continue doing this (up to a max number of SUs).

### _GMM_fit_:
This function is the work-horse in some sense, because it takes a set of spike features and will try to find a good initial clustering (given a specified number of components). You can also feed it either a GMM model, or a set of component assignments for a spike, and it will use those to initialize its GMM fit. When starting from scratch, the basic approach (again, adapted from Bruce's code) is to try a several different initialization strategies, and just pick the one that gives you the best clustering (again, using a dprime-like measure that's simple and robust). If you're clustering from scratch (not providing it some initial clustering information), it will do the following:

* Try fitting models with a bunch of different random initializations. 
* Try a heuristic initialization strategy based on the first 2 PCs
* Try initializing with K-means

Obviously, you could add/subtract from this list. After selecting the best clustering from these initializations, it then checks for outliers (defined with a threshold on the Mahalanobis distance of each spike to the nearest cluster). It will then try refitting the GMM after excluding outliers. Finally, it will relabel the clusters (_relabel_clusters_) so that the putative SU is assigned the label cluster 2, while the background is labeled cluster 1.

The function _GMM_fit_ also calls a subroutine _fit_GMM_ which is basically a simple wrapper around Matlab's gmdistribution fit method. _fit_GMM_ basically just checks for failures in the clustering, and handles them by storing the results as NaNs rather than throwing an error.

