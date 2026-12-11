# Risque systémique : contagion de défauts dans un réseau interbancaire

Projet réalisé lors du hackathon « Réseaux bancaires et contagion » du Master 2 Ingénierie des Risques Économiques et Financiers (Université de Bordeaux).

Quand une banque fait défaut, ses créanciers perdent une partie de ce qu'elle leur devait. Si cette perte dépasse leur capital, ils tombent à leur tour, et la cascade peut se propager à tout le réseau. Ce projet **simule ces cascades**, **prédit leur ampleur par machine learning** et **teste comment allouer un budget de recapitalisation** pour les limiter.

## Données

Douze réseaux interbancaires de 60 banques chacun, fournis par les organisateurs du hackathon (détail dans `dictionnaire_variables.md`) :

| Fichier | Contenu |
|---|---|
| `banques.csv` | capital de chaque banque (720 lignes) |
| `expositions.csv` | dettes entre banques : débiteur, créancier, montant |
| `repartition.csv` | affectation des réseaux : 8 en apprentissage, 2 en validation, 2 en test |
| `tirages_aleatoires.csv` | 10 tirages de 5 banques pour la stratégie « au hasard » |

## Méthode

1. **Simulation des cascades** (NetworkX) : chaque banque d'origine fait défaut, ses créanciers perdent λ × la dette (λ = 0,3, 0,6 ou 0,9), et les défauts se propagent tour par tour. On obtient 2 160 scénarios (12 réseaux × 60 origines × 3 valeurs de λ) et, pour chacun, le **taux de défaut secondaire**.
2. **Variables explicatives** calculées sur le réseau initial : degrés et poids entrants et sortants de l'origine, banques atteignables à deux pas, plus deux variables construites et retenues sur le jeu de validation :
   - `max_ratio` : plus grande dette de l'origine rapportée au capital d'un de ses créanciers (le « premier domino » tombe-t-il ?) ;
   - `frag_moy_creanciers` : fragilité moyenne des créanciers de l'origine.
3. **Modélisation** avec découpage par réseau (les réseaux de test ne sont jamais vus à l'entraînement) : références naïves par la médiane, OLS, arbre de régression, forêt aléatoire, gradient boosting. Hyperparamètres réglés sur la validation.
4. **Analyse des erreurs** : étude détaillée, avec animation de la cascade, de la plus forte surestimation et de la plus forte sous-estimation.
5. **Politique de recapitalisation** : un budget égal à 10 % des capitaux du réseau est réparti sur 5 banques choisies avant le choc. Comparaison entre ne rien faire, 5 banques au hasard (10 tirages) et une règle de ciblage fondée sur la structure du réseau.

## Résultats

| Modèle (réseaux de test) | MAE | R² |
|---|---|---|
| **Forêt aléatoire** | **0,074** | **0,77** |
| Gradient boosting | 0,076 | 0,76 |
| Arbre de régression | 0,085 | 0,69 |
| OLS | 0,176 | 0,49 |
| Référence : médiane par λ | 0,199 | < 0 |

- La forêt aléatoire explique **77 %** de la variance du taux de défaut sur des réseaux jamais vus, contre 49 % pour la régression linéaire. Ses plus grosses erreurs viennent de cascades qui se jouent au-delà des voisins directs de l'origine.
- Sans intervention, une cascade fait tomber en moyenne **23 %** des autres banques, avec un fort effet de seuil autour de λ = 0,6.
- Sur les réseaux d'apprentissage et de validation, la règle **fragilité × poids sortant** réduit le taux de défaut de **6,2 points**, contre **1,9 point** pour 5 banques tirées au hasard.

## Structure du dépôt

```
risque_systemique.ipynb   notebook principal (analyse complète)
mon_simulateur.py         construction du graphe et simulation des cascades
fonctions.py              visualisations (animation, courbes de cascade, analyse d'un scénario)
aides_contagion.py        fonctions fournies par les organisateurs (génération des scénarios, comparaison des interventions)
banques.csv, expositions.csv, repartition.csv, tirages_aleatoires.csv   données
requirements.txt          bibliothèques Python
```

## Lancer le projet

```bash
pip install -r requirements.txt
jupyter notebook risque_systemique.ipynb
```

Les animations des cascades ne sont pas conservées dans la version publiée (trop lourdes pour GitHub) : exécutez le notebook pour les voir.

## Outils

Python · pandas · NetworkX · scikit-learn · statsmodels · Matplotlib · Seaborn

## Auteurs

Louis Ricci
