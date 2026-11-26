# Reproduction Log

Dated, append-only. One entry per run, fix or decision. Newest at the bottom.

**Template:**
```
### YYYY-MM-DD: short title (who)
- What: command / change
- Settings: attack, m, split, fm_grace, ad_grace, lr, git commit, Kitsune-py commit
- Result: AUC / EER (or error)
- Decision / next step:
```

---

### 2026-11-19: Starter pipeline tested on synthetic data (setup)
- What: `src/run_kitnet.py` run end to end on a fake 30,000-packet attack with the authors' KitNET.
- Result: pipeline works; about 1,200 packets/s on one CPU core, so the estimates are Mirai ~10 min, SYN DoS / ARP ~35 to 40 min per run.
- **R1, compatibility fix:** the authors' `KitNET/dA.py` uses `numpy.Inf`, which was removed in NumPy 2.0. `run_kitnet.py` sets `np.Inf = np.inf` before import. No change to the math.
- Next: run on real data (Week 1).

### 2026-11-24: Team environments (GaelA893)
- Gael: Windows, Python 3.15.2, numpy 2.5.5, sklearn 1.9.1, pandas 3.1.1
- L1PsterGram: Windows, Python 3.12.0, numpy 2.5.5, sklearn 1.9.1, pandas 3.1.1
- meggy: Windows, Python 3.12.1, numpy  2.5.5, sklearn 1.9.1, pandas  3.1.1
- Result: everyone reporting so far is on Python ≥ 3.10 with identical numpy/sklearn/pandas versions.

### 2026-11-25: Training split decided per attack (Gael, #12)
- What: `python scripts/check_split.py --save` (labels only).
- Mirai: attack starts at packet 121,621 (15.9%) and runs to the end in one burst. Old rule (first 43.7%) = 212,306 attack packets in training (64%). Training on all 121,621 benign packets would leave zero benign test packets, so AUC is undefined.
- Decision: Mirai trains on the first 55,000 packets (FM grace 5,000 + AD grace 50,000, the authors' Kitsune-py example settings for this capture). Test = 66,621 benign + 642,516 attack.
- SYN DoS (attack starts at 2,682,349) and ARP MitM (attack starts at 1,300,000): first 1,000,000 packets is all benign; kept as in paper §V-A.
- Limitation: we can't reproduce Table III's 52.0-minute Mirai training time; Mirai trains on far fewer packets than the other attacks.