#General workflow
The general analysis workflow I've been using is as follows. I assume here that we're starting with a set of broadband continuous voltage signals from an electrode array. Most of these functions could be applied with spike data recorded as pre-extracted waveform 'snippets' as well.

1. Pick a set of recording 'blocks' to try automated clustering algo (from scratch) on each probe. I usually do one block towards the beginning, one in the middle, and one towards the end of the recording, to have a better chance of catching clusters that might only be apparent at certain points in the recording.
    
    The function _run_initial_clustering_ does this. Calling the function _detect_and_cluster_init_ on each probe, for the desired set of test blocks