Once you have made a good set of Reference Clusters, the next step is to apply them to the entire recording. The Reference Cluster for each probe can be selected from any block (whatever block provides the best clustering for that probe, you don't need to use the same block to make refClusters for all probes). These need to be stored in a file RefClusters.mat The script _apply_refclusters_ will then apply these cluster models to each recording in a given dataset, and will generate some summary plots which are useful.

Pretty much all the action here happens in the function _apply_clustering_. This function can do several different things, depending on what you pass into the flag "fixed" (sidenote, this should be changed so that this functionality is more transparent!). The default behavior, though, does pretty much the same things that _detect_and_cluster_init_ does, but in a more focused/constrained way. 
* It will detect and extract spike waveforms (using the params specified in the probe's RefCluster file).
* It will then extract the desired set of spike features (again, using the features specified in the supplied RefCluster)
* It then fits a GMM on the data in that feature-space, using the RefClusters GMM model for initialization
* **NOTE** it will maintain a fixed mapping from Gaussian components to clusters, which might not work if there's substantial non-stationarity across blocks. There is a final function at the end of the script that handles this though.

After running through all probes and blocks, the script will generate a set of summary plots.

Finally, it will call the function _check_cluster_alignment_ for each probe that has multiple SUs. This function looks across all blocks and tries to make sure the clusters are labeled consistently across all blocks (it does so by matching up the avg spike waveforms). This seems to work quite well.
