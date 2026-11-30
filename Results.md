> Paper vs ours for all six runs, then one section per attack with figures. Copied from [`report/comparison.md`](https://github.com/GaelA893/IDS-Project/blob/main/report/comparison.md), [`report/results-mirai.md`](https://github.com/GaelA893/IDS-Project/blob/main/report/results-mirai.md), [`report/results-syn-dos.md`](https://github.com/GaelA893/IDS-Project/blob/main/report/results-syn-dos.md), [`report/results-arp-mitm.md`](https://github.com/GaelA893/IDS-Project/blob/main/report/results-arp-mitm.md) on `main`; edit the repo file, not this page (#45).

# Comparison: paper vs ours

**Owner:** meggy

Reproduced = AUC and EER both within ±0.02 of the paper.

| Attack | m | Train packets | Paper AUC | Our AUC | Δ AUC | Paper EER | Our EER | Δ EER | Reproduced? | File |
|---|---:|---:|---:|---:|---:|---:|---:|---:|:-:|---|
| ARP_MitM | 10 | 1,000,000 | 0.58423 | 0.62454 | +0.0403 | 0.45239 | 0.42027 | -0.0321 | ❌ | `main_ARP_MitM_m10_train1000000_fm100000_ad900000_lr0.1_hr0.75.json` |
| ARP_MitM | 1 | 1,000,000 | 0.79499 | 0.53149 | -0.2635 | 0.23152 | 0.48990 | +0.2584 | ❌ | `main_ARP_MitM_m1_train1000000_fm100000_ad900000_lr0.1_hr0.75.json` |
| Mirai | 10 | 55,000 | 0.99919 | 0.94786 | -0.0513 | 0.00317 | 0.09686 | +0.0937 | ❌ | `main_Mirai_m10_train55000_fm5000_ad50000_lr0.1_hr0.75.json` |
| Mirai | 1 | 55,000 | 0.99857 | 0.95156 | -0.0470 | 0.00320 | 0.09733 | +0.0941 | ❌ | `main_Mirai_m1_train55000_fm5000_ad50000_lr0.1_hr0.75.json` |
| SYN_DoS | 10 | 1,000,000 | 0.95024 | 0.97301 | +0.0228 | 0.07735 | 0.05358 | -0.0238 | ❌ | `main_SYN_DoS_m10_train1000000_fm100000_ad900000_lr0.1_hr0.75.json` |
| SYN_DoS | 1 | 1,000,000 | 0.92289 | 0.79766 | -0.1252 | 0.13557 | 0.29031 | +0.1547 | ❌ | `main_SYN_DoS_m1_train1000000_fm100000_ad900000_lr0.1_hr0.75.json` |

## Summary of findings

Across all six main configurations, zero out of six runs reproduced the paper's targets within the strict ±0.02 tolerance on both metrics simultaneously. SYN DoS at m = 10 came closest to the paper, missing the strict threshold by only ~0.003 (ΔAUC = +0.0228, ΔEER = -0.0238) while actually outperforming the paper's accuracy. ARP MitM at m = 1 was the furthest off (ΔAUC = -0.2635, ΔEER = +0.2584), and all three m = 1 runs experienced substantial performance drops, contradicting the paper's claim of graceful degradation with a single autoencoder.

---

# Results: Mirai

**Owner:** Gael

## Numbers

| m | Paper AUC | Our AUC | Δ | Paper EER | Our EER | Δ | Reproduced? |
|---|---:|---:|---:|---:|---:|---:|:-:|
| 10 | 0.99919 | 0.94786 | -0.0513 | 0.00317 | 0.09686 | +0.0937 | ❌ |
| 1 | 0.99857 | 0.95156 | -0.0470 | 0.0032 | 0.09733 | +0.0941 | ❌ |

## Figures
![Mirai ROC curve (m = 10)](https://github.com/GaelA893/IDS-Project/blob/main/figures/main_Mirai_m10_train55000_fm5000_ad50000_lr0.1_hr0.75_roc.png?raw=true)
![Mirai anomaly-score timeline (m = 10)](https://github.com/GaelA893/IDS-Project/blob/main/figures/main_Mirai_m10_train55000_fm5000_ad50000_lr0.1_hr0.75_rmse.png?raw=true)

## What we see
Mirai did not reproduce: with m = 10 we got AUC 0.9479 and EER 0.0969, against the paper's 0.9992 and 0.0032, a gap well outside our ±0.02 rule. The m = 1 run gave almost the same result (AUC 0.9516, EER 0.0973), so ensemble size makes little difference on this capture. The timeline shows why the gap is not a weak detector: once the infection starts at packet 121,621, about 88% of attack packets score far above every benign packet (two bands near RMSE 7 and 35), and at zero false alarms the detector already catches 87.7% of them (the vertical start of the ROC curve). The remaining ~12% of "attack" packets score in the same range as normal traffic. The labels mark every packet from 121,621 to the end as malicious in one continuous burst, so this band is likely ordinary traffic that kept flowing during the infection; if so, no detector could separate it, and it alone would cap AUC near 0.95. Mirai is also the only attack where we could not follow the paper's training rule (first 1M packets; see `report/method.md` and #12), so a different split or labelling in the original evaluation may account for the rest. Settings: train on the first 55,000 packets (feature-mapping grace 5,000, anomaly-detector grace 50,000), learning rate 0.1, hidden ratio 0.75; 709,137 test packets (90.6% labelled malicious); the m = 10 run took 638.9 s (10.6 min) and the m = 1 run 3,274.1 s (54.6 min).

---

# Results: SYN DoS

**Owner:** L1PsterGram

## Numbers

| m | Paper AUC | Our AUC | Δ | Paper EER | Our EER | Δ | Reproduced? |
|---|---:|---:|---:|---:|---:|---:|:-:|
| 10 | 0.95024 | 0.97301 | +0.0228 | 0.07735 | 0.05358 | -0.0238 | ❌ |
| 1 | 0.92289 | 0.79766 | -0.1252 | 0.13557 | 0.29031 | +0.1547 | ❌ |

## Figures
![SYN DoS ROC curve (m = 10)](https://github.com/GaelA893/IDS-Project/blob/main/figures/main_SYN_DoS_m10_train1000000_fm100000_ad900000_lr0.1_hr0.75_roc.png?raw=true)
![SYN DoS anomaly-score timeline (m = 10)](https://github.com/GaelA893/IDS-Project/blob/main/figures/main_SYN_DoS_m10_train1000000_fm100000_ad900000_lr0.1_hr0.75_rmse.png?raw=true)

## What we see
With m = 10, Kitsune reached AUC 0.9730 and EER 0.0536 on SYN DoS. That is slightly *better* than Mirsky et al. (2018), but both values miss our ±0.02 rule by about 0.003, so this run does not formally reproduce. With m = 1 the gap is large: AUC fell to 0.7977 and EER rose to 0.2903, against the paper's 0.9229 and 0.1356, so the small drop from m = 10 to m = 1 that the paper reports did not hold for us. In the m = 10 timeline the attack packets (red, starting at packet 2,682,349 and only 0.40% of the 1,771,276 test packets) sit above most benign traffic (median score 0.137 vs 0.0065 for benign), but they overlap the noisiest benign packets: 2.8% of benign packets score higher than the median attack packet, and only 25% of attack packets score above the top 1% of benign ones. We also saw 15 packets near packet 2.71M with scores around 10¹¹ in both runs, a numerical spike that hit 10 benign and 5 attack packets and does not change the ranking much. Settings: train on the first 1,000,000 packets (feature-mapping grace 100,000, anomaly-detector grace 900,000), learning rate 0.1, hidden ratio 0.75 (#31); the m = 10 run took 674.7 s (11.2 min) and the m = 1 run 3,411.6 s (56.9 min).

---

# Results: ARP MitM

**Owner:** meggy

## Numbers
| m | Paper AUC | Our AUC | Δ | Paper EER | Our EER | Δ | Reproduced? |
|---|---:|---:|---:|---:|---:|---:|:-:|
| 10 | 0.58423 | 0.62454 | +0.0403 | 0.45239 | 0.42027 | -0.0321 | ❌ |
| 1 | 0.79499 | 0.53149 | -0.2635 | 0.23152 | 0.48990 | +0.2584 | ❌ |

## Figures

### Ensemble Size m = 10
![ARP MitM ROC Curve (m=10)](https://github.com/GaelA893/IDS-Project/blob/main/figures/main_ARP_MitM_m10_train1000000_fm100000_ad900000_lr0.1_hr0.75_roc.png?raw=true)
![ARP MitM Anomaly Scores Timeline (m=10)](https://github.com/GaelA893/IDS-Project/blob/main/figures/main_ARP_MitM_m10_train1000000_fm100000_ad900000_lr0.1_hr0.75_rmse.png?raw=true)

### Ensemble Size m = 1 (Single Autoencoder)
![ARP MitM ROC Curve (m=1)](https://github.com/GaelA893/IDS-Project/blob/main/figures/main_ARP_MitM_m1_train1000000_fm100000_ad900000_lr0.1_hr0.75_roc.png?raw=true)
![ARP MitM Anomaly Scores Timeline (m=1)](https://github.com/GaelA893/IDS-Project/blob/main/figures/main_ARP_MitM_m1_train1000000_fm100000_ad900000_lr0.1_hr0.75_rmse.png?raw=true)

## What we see
For ensemble size $m = 10$, Kitsune achieved an AUC of 0.6245 and EER of 0.4203 on ARP MitM, slightly outperforming the paper's target AUC of 0.5842 and a lower EER than the paper (0.4203 vs 0.4524). While neither run met our strict $\pm 0.02$ reproduction threshold, the $m = 10$ result confirms the paper's baseline finding that ARP MitM produces weak anomaly separation compared to volumetric attacks like Mirai or SYN DoS. For $m = 1$, the paper's finding that $m = 1$ does much better on ARP MitM (AUC 0.7950) did not hold for us: we got 0.5315, close to random guessing. In the RMSE timeline, malicious ARP packets (red) overlap heavily with the benign traffic baseline (blue), explaining the low detection performance. The official $m = 10$ run took 25.6 minutes (1,536.3 s) and the $m = 1$ run took 131.4 minutes (7,883.1 s).
