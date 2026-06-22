# Are Shooting Profiles Transferable?
### A Cross-League Clustering, Stability, and Migration Analysis in European Professional Basketball

---

## Repository Structure

```
shooting-profile-transferability/
├── notebooks/
│   └── cross_league_analysis.ipynb   # Full analysis pipeline
├── data/
│   ├── player_season_vectors.csv     # Player–season–league feature matrix with cluster labels
│   └── early_season_vectors.csv      # First-15-game feature vectors (early-season prediction)
├── README.md
└── LICENSE
```

---

## Reproducing the Results

All statistical results reported in the paper can be reproduced from the provided data files without any additional data access.

1. Install dependencies:
   ```bash
   pip install numpy pandas matplotlib seaborn scipy scikit-learn catboost shap
   ```
2. Open `notebooks/cross_league_analysis.ipynb`
3. Uncomment the lines in the **"Alternative Entry Point"** cell near the top of the notebook
4. Run the notebook from that cell onward

---

## Citation

> *Will be updated upon publication.*

---

## License

Code released under the [MIT License](LICENSE).
