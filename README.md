# cvar-portfolio-optimization
CVaR-minimizing portfolio optimization on 10 NIFTY 50 stocks, compared to mean-variance and the NIFTY 50 index.
# CVaR Portfolio Optimization (NIFTY 50)

Optimisation de portefeuille par minimisation de la CVaR historique (95 %)
sur 10 grandes valeurs du NIFTY 50, comparée à un portefeuille
moyenne-variance (Markowitz) et à l'indice NIFTY 50.

## Méthode
- Données : Yahoo Finance (`yfinance`), 2020-2025, rendements journaliers
- Risque : VaR et CVaR par simulation historique, niveau de confiance 95 %
- Contraintes : poids entre 5 % et 30 %, somme = 100 %, rendement ≥ celui
  du portefeuille équipondéré
- Solveur : SciPy SLSQP
- Métriques : rendement annuel, volatilité, Sharpe, CAGR, max drawdown,
  VaR, CVaR

## Contenu
- `C_VAR.ipynb` : notebook complet (données, optimisation, comparaison, graphiques)
- `results/` : poids optimaux, tableau comparatif, graphiques

## Installation
pip install numpy pandas yfinance matplotlib scipy

## Utilisation
Ouvrir `C_VAR.ipynb` dans Jupyter ou Google Colab et exécuter toutes les cellules.

## Limites
Résultats in-sample, rebalancement quotidien implicite, univers restreint
(biais de sélection). À but pédagogique, pas un conseil d'investissement.
