<html><body>
<!--StartFragment--><html><head></head><body><h1>Data Plan</h1>
<p><strong>Owner:</strong> Gael (role A) · <strong>Issue:</strong> #4 · <strong>Status:</strong> ✅ data loads (verified 2026-11-25)</p>
<h2>1. Source</h2>
<p><strong>Kitsune Network Attack Dataset</strong>, Y. Mirsky et al., released with the NDSS 2018 paper.</p>
<ul>
<li>UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/516/kitsune+network+attack+dataset (full archive only, ~17 GB)</li>
<li>Kaggle, uploaded by the first author: https://www.kaggle.com/datasets/ymirsky/network-attack-dataset-kitsune (individual files can be downloaded)</li>
<li>License: CC BY 4.0. Cite the paper when using the data.</li>
</ul>
<p>For each attack the dataset provides three files:</p>

File | Contents | Do we use it?
-- | -- | --
<Attack>_dataset.csv | 115 features per packet, one row per packet, in time order | ✅ yes
<Attack>_labels.csv | 0 = benign, 1 = malicious, one per packet | ✅ yes
<Attack>_pcap.pcapng | Raw network capture (packets cut to 200 bytes) | ❌ not needed


<p><em>A harmless <code>DtypeWarning</code> about mixed types appears while reading the labels files; the loader converts the labels to numbers afterwards.</em></p>
<h2>5. Findings from the data</h2>
<p><strong>⚠️ Mirai is mostly attack traffic (84.08 % malicious).</strong> Kitsune learns what "normal" looks like from the training portion, so that portion should be benign. Our current Mirai rule trains on the first 43.7 % of packets (see [[Underspecification-Register]], U1). If the attack starts before that point, our model trains on attack traffic and will under-detect it. <strong>Next step:</strong> find the index of the first malicious packet in each attack and compare it with the training split (tracked in #12).</p>
<p><strong>SYN DoS is almost all benign (0.25 % malicious).</strong> Only ~6,900 attack packets out of 2.77 M. AUC and EER are threshold-free, so this is fine, but the result rests on few attack packets. Worth a sentence in the discussion.</p>
<p><strong>ARP MitM is about half malicious (45.73 %).</strong> About 1.36 M packets are benign in total, so the first 1,000,000 (the training portion) can be all benign only if the attack starts after packet 1,000,000. To be confirmed with the same check as Mirai.</p>
<h2>6. Why we use the feature CSVs instead of the raw captures</h2>
<ol>
<li>They are the exact features the authors used, so any mismatch comes from the detector, not our feature extraction.</li>
<li>They skip the slowest step (feature extraction from pcap).</li>
<li>The study stays focused on the paper's claim (detection performance).</li>
</ol>
<p><em>Stretch goal:</em> re-extract features from the Mirai pcap with the authors' <code>FeatureExtractor</code> and compare against the provided CSV.</p></body></html><!--EndFragment-->
</body>
</html>