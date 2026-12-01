# Reproducing Kitsune (NDSS 2018)

IDS capstone reproduction study. We rebuild the evaluation of **Kitsune** (Mirsky et al., NDSS 2018), an online unsupervised network intrusion detector, and check whether its AUC and EER in Fig. 9 hold up on three attacks: **Mirai, SYN DoS, ARP MitM**.

**Timeline:** one phase, Thu Nov 20 to the presentation on **Tue Dec 1, 2026**; deliverables due **Thu Dec 3, 2026**. **Team:** 3 people, each owning one attack from start to finish plus one cross-cutting task.

**Result in one line:** none of the six configurations (3 attacks × m = 10 and m = 1) met our ±0.02 rule on both AUC and EER. SYN DoS with m = 10 came closest (AUC 0.973 vs 0.950); the m = 1 runs on SYN DoS and ARP MitM fell furthest short. See [[Results]].

**New to the project?** Start with [Getting Started](https://github.com/GaelA893/IDS-Project/blob/main/docs/GETTING_STARTED.md) and [How to Contribute](https://github.com/GaelA893/IDS-Project/blob/main/docs/HOW_TO_CONTRIBUTE.md), then open your issue on the [Issues tab](https://github.com/GaelA893/IDS-Project/issues).

## Reproduction report

Read in this order. Each page is copied from the matching file in [`report/`](https://github.com/GaelA893/IDS-Project/tree/main/report) on `main`.

| Page | What's in it | Owner |
|---|---|---|
| [[Paper-and-Claim]] | The paper, the exact claim, target numbers, success criterion | meggy |
| [[Method]] | Data, training split per attack, detector settings, metrics, environment | Gael |
| [[Results]] | Paper vs ours for all six runs, then Mirai, SYN DoS and ARP MitM with figures | all |
| [[Sensitivity]] | How much the settings the paper doesn't give move the result; run times | L1PsterGram |
| [[Discussion]] | What reproduced, what didn't, and why | meggy |

## Working pages

| Page | What's in it |
|---|---|
| [[Reproduction-Log]] | Dated log of every run, fix and decision |
| [[Underspecification-Register]] | Things the paper leaves out, and how we resolved each |
| [[Data-Plan]] | Where the data comes from, how to download and load it, row-count checks |
| [[Team-and-Roles]] | Who does what, and working rules |
| [[Risk-Register]] | What could sink the project and our fallback |
| [[Meeting-Notes]] | Short notes from each team check-in |

## Team

| Person | Attack | Cross-cutting task | Report sections |
|---|---|---|---|
| Gael (@GaelA893) | Mirai (#30) | Training split per attack (#12) | intro, method, results-mirai |
| L1PsterGram (@L1PsterGram) | SYN DoS (#31) | Smoke test (#5), sensitivity + environment (#14), live demo (#46) | results-syn-dos, sensitivity |
| meggy (@megifrausto-design) | ARP MitM (#32) | Paper targets (#6), metrics + comparison (#11) | results-arp-mitm, comparison, discussion |

## Status (Nov 30, 2026)

| Milestone | Status |
|---|---|
| Data loads; authors' KitNET runs (#4, #5) | ✅ |
| Training split decided per attack (#12) | ✅ |
| Main runs, m = 10 and m = 1, all three attacks (#30, #31, #32) | ✅ |
| Metric check and paper-vs-ours table (#11) | ✅ |
| Sensitivity runs and environment record (#14) | ✅ |
| Report: intro, method, results, comparison, sensitivity | ✅ |
| Report: discussion (#16) | ⏳ |
| Wiki report pages (#45) | ⏳ Discussion page waits for #16 |
| Live reproduction demo rehearsed (#46) | ✅ rehearsal matched AUC 0.94786 / EER 0.09686 |
| Slides (#17), presentation Tue Dec 1 | ⏳ |
