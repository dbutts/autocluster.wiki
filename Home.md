#Intro
The Autocluster package provides a set of functions for performing semi-supervised spike detection and spike sorting. The clustering uses Gaussian mixture models (GMMs). It uses a fairly involved, but basically heuristic, strategy for automatically finding useful spike waveform features, and identifying a good initial clustering. It still typically requires supervision to guide and improve the initial automated results, and to successfully apply cluster 'templates' across a long (potentially non-stationary) recording. Rather than having users interact with the clustering by manually drawing hard cluster boundaries, the UI is centered around having users apply specific operations (e.g. split/merge/delete) on the GMM components that are then used to initialize a new GMM fit. The advantage is that the clustering is always based on a GMM fit, rather than user-defined boundaries, allowing for more reproducibility, flexibility, and additional tools for evaluating cluster quality, uncertainty, etc.

For more details on specific components of the clustering procedure, see the corresponding pages of the WIKI:

1. **Spike detection and extraction**
2. **Feature selection**
3. **Gaussian Mixture Model Clustering**
4. **Manipulating GMMs**
5. **Applying template GMMs**

The page **General Workflow** outlines the approach I've used to cluster large multi-electrode datasets.
