# Data Plan

**Owner:** Gael (role A) · **Issue:** #4 · **Status:** ✅ data loads (verified 2026-11-25)

## 1. Source

**Kitsune Network Attack Dataset**, Y. Mirsky et al., released with the NDSS 2018 paper.
- UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/516/kitsune+network+attack+dataset (full archive only, ~17 GB)
- Kaggle, uploaded by the first author: https://www.kaggle.com/datasets/ymirsky/network-attack-dataset-kitsune (individual files can be downloaded)
- License: CC BY 4.0. Cite the paper when using the data.

For each attack the dataset provides three files:

| File | Contents | Do we use it? |
|---|---|---|
| `<Attack>_dataset.csv` | 115 features per packet, one row per packet, in time order | ✅ yes |
| `<Attack>_labels.csv` | 0 = benign, 1 = malicious, one per packet | ✅ yes |
| `<Attack>_pcap.pcapng` | Raw network capture (packets cut to 200 bytes) | ❌ not needed |

We use **3 of the 9 attacks**: Mirai, SYN DoS, ARP MitM. That's 6 files.

## 2. Where the files go (on each computer)

```
IDS-Project/
  data/
    raw/
      Mirai/      Mirai_dataset.csv     Mirai_labels.csv
      SYN_DoS/    SYN DoS_dataset.csv   SYN DoS_labels.csv
      ARP_MitM/   ARP MitM_dataset.csv  ARP MitM_labels.csv
```

- `.csv` or `.csv.gz` both work. **Unzip `.zip` files; leave `.gz` files as they are.**
- Folder names are flexible (`SYN_DoS`, `syn dos` and `SYN DoS` all work).
- Files must sit directly in the attack folder, not in a subfolder inside it.

## 3. How teammates get the data

The 6 files are on the team's **shared drive** (link in the group chat, not posted on GitHub because the repo is public). Download them into the layout above.

**Never commit data to Git.** GitHub rejects files over 100 MB, and `.gitignore` already blocks the `data/` folder.

## 4. Proof of loading

Command: `python scripts/check_data.py --save` (output also committed as `results/check_data.txt`)

```
attack        packets      paper  feat  malicious
ARP_MitM    2,504,267    2504267   115     45.73%
Mirai         764,137     764137   115     84.08%
SYN_DoS     2,771,276    2771276   115      0.25%
```

| Check | Result |
|---|---|
| Packet counts match paper Table III | ✅ all 3 exact |
| 115 features per packet (paper §IV) | ✅ all 3 |
| Labels line up with features (same row count) | ✅ |

*A harmless `DtypeWarning` about mixed types appears while reading the labels files; the loader converts the labels to numbers afterwards.*

## 5. Findings from the data

**⚠️ Mirai is mostly attack traffic (84.08 % malicious).** Kitsune learns what "normal" looks like from the training portion, so that portion should be benign. Our current Mirai rule trains on the first 43.7 % of packets (see [[Underspecification-Register]], U1). If the attack starts before that point, our model trains on attack traffic and will under-detect it. **Next step:** find the index of the first malicious packet in each attack and compare it with the training split (tracked in #12).

**SYN DoS is almost all benign (0.25 % malicious).** Only ~6,900 attack packets out of 2.77 M. AUC and EER are threshold-free, so this is fine, but the result rests on few attack packets. Worth a sentence in the discussion.

**ARP MitM is about half malicious (45.73 %).** About 1.36 M packets are benign in total, so the first 1,000,000 (the training portion) can be all benign only if the attack starts after packet 1,000,000. To be confirmed with the same check as Mirai.

## 6. Why we use the feature CSVs instead of the raw captures

1. They are the exact features the authors used, so any mismatch comes from the detector, not our feature extraction.
2. They skip the slowest step (feature extraction from pcap).
3. The study stays focused on the paper's claim (detection performance).

*Stretch goal:* re-extract features from the Mirai pcap with the authors' `FeatureExtractor` and compare against the provided CSV.
