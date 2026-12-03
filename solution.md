---
title: "API REST - Faire une requête depuis Python - Solution"
description: "Comprends le fonctionnement d'une API REST et récupère des données en temps réel depuis Python avec requests."
show_toc: true
parent: "API REST - Faire une requête depuis Python"
---

Voici une solution au challenge. Ce n'est pas la seule possible : si tu obtiens le même DataFrame, ton code est tout aussi valable ! Les données sont en temps réel : tes taux de remplissage seront différents.

## Récupérer les données

```python
import requests
import pandas as pd

url = "https://data.nantesmetropole.fr/api/explore/v2.1/catalog/datasets/244400404_disponibilite-temps-reel-velos-libre-service-naolib-nantes-metropole/records?limit=100"
r = requests.get(url)
data = r.json()
```

Le résultat est un dictionnaire avec deux clés :

- `total_count` : le nombre total de stations ;
- `results` : la liste des stations (100 au maximum par requête), une station par dictionnaire.

## Transformer en DataFrame

Comme dans les ressources sur JSON, on donne la liste des stations à `json_normalize` :

```python
df = pd.json_normalize(data["results"])
print(df.shape)
# (100, 10)
```

Chaque station devient une ligne. Le dictionnaire `position` est découpé en deux colonnes, `position.lon` et `position.lat`.

## Calculer le taux de remplissage

```python
df["available_bikes"] = df["available_bikes"].astype(int)

df["fill_rate"] = (df["available_bikes"] / df["bike_stands"]).round(2)

df_stations = df[df["bike_stands"] > 0]
print(df_stations[["address", "fill_rate"]])
```

Deux pièges à éviter :

- **`available_bikes` est du texte** (`"0"`, `"11"`…) alors que `bike_stands` est un nombre. Sans `astype(int)`, la division provoque une erreur.
- **Certaines stations ont 0 emplacement** (stations de test ou fermées). Diviser par 0 donne `inf` ou `NaN`. On ne garde donc que les stations qui ont au moins un emplacement.

`round(2)` arrondit le taux à 2 décimales.
