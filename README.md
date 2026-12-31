# Détection d'intrusions réseau avec le jeu de données NSL-KDD

Projet d'apprentissage automatique supervisé : classer des connexions réseau en trafic **normal** ou **attaque**, puis évaluer comment les modèles se comportent face à des attaques jamais vues pendant l'entraînement.

Auteur : Dev Miths. Licence en Réseau Informatique et Télécommunication. Projet réalisé en octobre 2026.

## Objectif

Relier des connaissances de réseaux (protocoles TCP, UDP et ICMP, services, drapeaux de connexion) à des méthodes d'IA, et mesurer honnêtement les limites d'un détecteur supervisé.

## Données

[NSL-KDD](https://www.unb.ca/cic/datasets/nsl.html) (Tavallaee et al., 2009), version nettoyée de KDD Cup 99.

| | Entraînement | Test |
|---|---|---|
| Connexions | 125 973 | 22 544 |
| Trafic normal | 53,5 % | 43,1 % |
| Attaques DoS | 36,5 % | 33,1 % |
| Attaques Probe | 9,3 % | 10,7 % |
| Attaques R2L | 0,8 % | 12,8 % |
| Attaques U2R | 0,04 % | 0,3 % |

Le jeu de test contient 17 types d'attaques absents de l'entraînement (16,6 % des connexions du test).

## Méthode

1. Regroupement des attaques en quatre familles (DoS, Probe, R2L, U2R).
2. Préparation avec un `Pipeline` scikit-learn : encodage one-hot des variables catégorielles, mise à l'échelle des variables numériques, sans fuite d'information entre entraînement et test.
3. Trois modèles : référence (classe majoritaire), régression logistique, forêt aléatoire (200 arbres).
4. Évaluation sur le jeu de test officiel : exactitude, précision, rappel, F1, matrices de confusion, résultats par famille d'attaque, séparation attaques connues et nouvelles, importance des variables.

## Résultats (jeu de test, graine aléatoire 42)

| Modèle | Exactitude | Précision | Rappel | F1 |
|---|---|---|---|---|
| Référence | 0,431 | 0,000 | 0,000 | 0,000 |
| Régression logistique | 0,754 | 0,918 | 0,624 | 0,743 |
| Forêt aléatoire | 0,776 | 0,969 | 0,627 | 0,761 |

Rappel de la forêt aléatoire selon le type d'attaque :

| Attaques connues à l'entraînement | Attaques nouvelles |
|---|---|
| 0,769 | 0,281 |

Ce qu'il faut retenir :

- Les deux modèles détectent bien les familles DoS et Probe (73 % à 82 % bien classées).
- Les attaques R2L sont presque toutes manquées (1 % à 6 % détectées).
- Les modèles généralisent mal aux attaques jamais vues : c'est la limite centrale de l'approche supervisée.
- Les variables les plus importantes sont le volume d'octets (`src_bytes`, `dst_bytes`), l'état de la connexion (`flag_SF`) et des taux de connexions vers un même service.

## Limites

- NSL-KDD provient de données simulées de 1999 : les attaques et protocoles actuels sont différents. Le projet démontre une méthode, pas un système prêt à déployer.
- Aucun réglage fin des hyperparamètres et aucune validation croisée.
- Un seul découpage entraînement et test, celui du jeu de données.

## Pistes d'amélioration

1. Validation croisée et réglage des hyperparamètres.
2. Gestion du déséquilibre des classes pour mieux détecter R2L et U2R.
3. Autres modèles : gradient boosting, petit réseau de neurones, détection d'anomalies non supervisée pour les attaques nouvelles.
4. Jeu de données plus récent, par exemple CIC-IDS2017.

## Reproduire les résultats

```bash
pip install -r requirements.txt
jupyter notebook detection_intrusions_nsl_kdd.ipynb
```

Le notebook télécharge les données dans le dossier `donnees/` au premier lancement. Il faut une connexion Internet à ce moment-là.

Versions utilisées : Python 3, scikit-learn 1.9.1, pandas 3.0.5, numpy 2.5.3, matplotlib 3.11.2.

## Structure

```
detection-intrusions-nsl-kdd/
├── detection_intrusions_nsl_kdd.ipynb   notebook complet, exécuté, avec résultats
├── requirements.txt
├── .gitignore
└── README.md
```

## Références

- Tavallaee, M., Bagheri, E., Lu, W., Ghorbani, A. (2009). *A detailed analysis of the KDD CUP 99 data set.* IEEE Symposium on Computational Intelligence for Security and Defense Applications.
- Documentation scikit-learn : https://scikit-learn.org
