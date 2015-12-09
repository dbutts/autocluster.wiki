This is the simplest part of the whole procedure. Here are my notes for what I do (pretty much the same as what Bruce was doing).  This is all accomplished in the beginning of a call to _detect_and_cluster_init_

_triggerSpikes_
* High-pass filter the voltage signal you're going to detect spikes on. I use 100 Hz as the LCF.
* Find peaks in the filtered signal. I look for local minima (detect negative peaks) by default, but in some cases detecting the positive peaks gives better results (you can usually catch this later and just retrigger). 
* Set a threshold for spikes to extract, based on the peak amplitudes. You could use an amplitude threshold set based on an estimate of the background noise level here, but I usually set the threshold to give a specified event rate (50 Hz). This prevents it from ever trying to pull out way to many spikes (for one thing). And you can do some checks later on to see if you need to lower the threshold to capture spikes from any SUs you pick up.

_getSpikeSnippets_
* Extract waveforms surrounding each peak. You want to of course pull out enough data before and after the peak to capture the entire spike waveform. I also pull out corresponding snippets from the channels above and below the triggering channel (for laminar probes with 50 um spacing). 

_find_spike_artifacts_
* Reject waveforms that are likely artifact events. I use Bruce's approach here that looks at a few different things.