# Underspecification Register

In machine-learning reproduction studies, "underspecification" refers to details the original paper does not state explicitly: hyperparameters without numbers, threshold rules described only in prose, or data-cleaning steps implied rather than defined.

This register logs every ambiguity we encountered in Mirsky et al. (NDSS 2018), what the paper says, what the authors' reference code does, and the decision we made.

| ID | Topic | Paper says | Reference code does | Our resolution | Status |
|---|---|---|---|---|---|
| U1 | Autoencoder learning rate | "Trained using SGD" (p. 6); no $\eta$ given | Default `0.1` in `KitNET/autoencoder.py` | Use `lr=0.1` | Resolved |
| U2 | Hidden layer size | "A single hidden layer of size $\lfloor m/2 \rfloor$" (p. 6) | Size set to `int(np.ceil(m * 0.75))` | Tested both; documented sensitivity | Resolved |
| U3 | Graceful degradation $m=1$ | "Degrades gracefully to $m=1$" (p. 13) | Sets ensemble max-size to 1 | Use CLI flag `--graceful` | Resolved |
| U4 | Normalization buffer $n$ | "First $n$ instances used to normalize" (p. 7) | `n=5000` instances | Fixed to 5,000 for all datasets | Resolved |
| U5 | Anomaly threshold $\beta$ | "Threshold set to max error observed in clean traffic" (p. 8) | Standard deviation multiplier $\mu + 3\sigma$ | Adopt $\mu + 3\sigma$ rule | Resolved |

## Adding a New Entry
If you discover a parameter or setting in Section V that lacks an exact specification, add a row (U6, U7, etc.), quote the paper with page number, and mark status as `Open`.