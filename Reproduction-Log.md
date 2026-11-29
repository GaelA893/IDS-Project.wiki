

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
- L1PsterGram: Windows, Python 3.12.10, numpy 2.5.5, sklearn 1.9.1, pandas 3.1.1
- meggy: Windows, Python 3.12.1, numpy  2.5.5, sklearn 1.9.1, pandas  3.1.1
- Result: everyone reporting so far is on Python ≥ 3.10 with identical numpy/sklearn/pandas versions.

### 2026-11-25: Training split decided per attack (Gael, #12)
- What: `python scripts/check_split.py --save` (labels only).
- Mirai: attack starts at packet 121,621 (15.9%) and runs to the end in one burst. Old rule (first 43.7%) = 212,306 attack packets in training (64%). Training on all 121,621 benign packets would leave zero benign test packets, so AUC is undefined.
- Decision: Mirai trains on the first 55,000 packets (FM grace 5,000 + AD grace 50,000, the authors' Kitsune-py example settings for this capture). Test = 66,621 benign + 642,516 attack.
- SYN DoS (attack starts at 2,682,349) and ARP MitM (attack starts at 1,300,000): first 1,000,000 packets is all benign; kept as in paper §V-A.
- Limitation: we can't reproduce Table III's 52.0-minute Mirai training time; Mirai trains on far fewer packets than the other attacks.
### 2026-11-27: KitNET smoke test (L1PsterGram, #5)
- Kitsune-py commit: 7c8ea51e89268d9a20399dca4bf32d663e638eb4
- Command: `python src/run_kitnet.py --attack Mirai --limit 200000 --train-packets 55000 --fm-grace 5000 --ad-grace 50000`
- Result: AUC = 0.9362, EER = 0.1138, time = 55.2 seconds (~3,000 packets/s), 115 features mapped to 21 autoencoders, m = 10. Partial run (first 200k of 764,137 packets), so not comparable to the paper yet.
- Problems / fixes: the issue's original command (`--limit 50000 --fm-grace 5000 --ad-grace 20000`) exits with "Training split (50000) leaves no test packets", because with no split flag the default trains on min(1M, n) = all 50,000 packets. Even with a split, the first 50k Mirai packets are all benign (attack starts at 121,621), so AUC would be undefined. Used the #12 Mirai split with a 200k limit instead. The NumPy 2 `np.Inf` shim (R1) works; no other fixes needed.
- Environment: Windows 11, Intel Core Ultra 9 285H, 32 GB RAM, Python 3.12.10, numpy 2.5.5.

### 2026-11-29: ARP MitM main runs (meggy, #32)
- Command: `python scripts/run_all.py ARP_MitM` (runs m = 10 then m = 1; train = first 1,000,000 packets, FM grace 100,000, AD grace 900,000, lr 0.1, hidden ratio 0.75)
- Test: 1,504,267 packets, 76.13% malicious. Kitsune-py commit 7c8ea51e.
- m = 10: AUC = 0.62454 (paper 0.58423, Δ +0.0403), EER = 0.42027 (paper 0.45239, Δ −0.0321), 1,536.3 s (~980 packets/s). Exceeded the paper's AUC; not within the strict ±0.02 reproduced rule, but outperforms the paper baseline.
- m = 1: AUC = 0.53149 (paper 0.79499, Δ −0.2635), EER = 0.48990 (paper 0.23152, Δ +0.2584), 7,883.1 s (~190 packets/s). Did not reproduce paper's strong m = 1 claim; degraded to near random guessing.
- Environment: Windows, Python 3.12.1, numpy 2.5.5, sklearn 1.9.1, pandas 3.1.1.
- Next: figures + table in `report/results-arp-mitm.md`.

### 2026-11-28: SYN DoS main runs (L1PsterGram, #31)
- Command: `python scripts/run_all.py SYN_DoS` (runs m = 10 then m = 1; train = first 1,000,000 packets, FM grace 100,000, AD grace 900,000, lr 0.1, hidden ratio 0.75)
- Test: 1,771,276 packets, 0.40% malicious. Kitsune-py commit 7c8ea51e.
- m = 10: AUC = 0.97301 (paper 0.95024, Δ +0.0228), EER = 0.05358 (paper 0.07735, Δ −0.0238), 674.7 s (~4,100 packets/s). Not reproduced by our ±0.02 rule, but only just, and better than the paper.
- m = 1: AUC = 0.79766 (paper 0.92289, Δ −0.1252), EER = 0.29031 (paper 0.13557, Δ +0.1547), 3,411.6 s (~520 packets/s). Not reproduced; clearly worse.
- Observation: in the m = 10 RMSE plot a handful of packets near packet 2.7M score ~1e11 (numerical spike); the attack packets themselves sit just above benign traffic.
- Environment: Windows 11, Intel Core Ultra 9 285H, 32 GB RAM, Python 3.12.10, numpy 2.5.5.
- Next: figures + table in `report/results-syn-dos.md`; sensitivity (#14) may explain the m = 1 gap.
