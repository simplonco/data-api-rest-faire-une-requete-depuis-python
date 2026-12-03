---
title: "API REST - Faire une requête depuis Python"
description: "Comprends le fonctionnement d'une API REST et récupère des données en temps réel depuis Python avec requests."
show_toc: true
---

## Introduction

Une API REST (REpresentational State Transfer) permet de centraliser des services partagés. Elle est de plus en plus utilisée dans le cadre de l'open data. Nous allons ici récupérer en temps réel l'état des stations de vélo en libre service dans la ville de Nantes.

## Objectifs

- ✅ Comprendre le fonctionnement d'une RESTful API
- ✅ Récupérer des données en temps réel depuis une RESTful API

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "Parse a JSON file - Challenge"](https://simplonco.github.io/data-parse-a-json-file-challenge/)

## Ressources

**Explication d'une API REST**

Ne regarder que les 7 premières minutes.

[Voir la vidéo YouTube](https://www.youtube.com/watch?v=UQwjytQzoqE)

## Quel est le format d'une API REST ?

Une API est une interface d'échange entre plusieurs langages. Une RESTful API, ou API REST, est une API avec un formalisme spécifique, notamment :

- La requête s'effectue avec le protocole HTTP (le même que dans un navigateur web)
- Le résultat est sous forme de JSON, donc de listes et de dictionnaires imbriqués.

Prenons l'exemple d'une API qui répertorie des blagues sur Chuck Norris. Tu peux accéder à [ce premier lien](https://api.chucknorris.io/jokes/random) depuis ton navigateur. C'est ce qu'on appelle le **endpoint**, le point d'accès de l'API. Tu devrais obtenir quelque chose comme ceci :

```json
{"categories":[],"created_at":"2020-01-05 13:42:29.855523","icon_url":"https://api.chucknorris.io/img/avatar/chuck-norris.png","id":"h8Ug7JjlTYSAoLAwngZWrA","updated_at":"2020-01-05 13:42:29.855523","url":"https://api.chucknorris.io/jokes/h8Ug7JjlTYSAoLAwngZWrA","value":"When Chuck Norris claps his hands, the sun turns off."}
```

C'est un format JSON, c'est-à-dire des listes et des dictionnaires imbriqués.

## Et en Python ?

Avec Python, pour effectuer des requêtes depuis le protocole HTTP, le plus simple est de passer par la bibliothèque `requests`.

```python
import requests
link = 'https://api.chucknorris.io/jokes/random'
r = requests.get(link)
print(r)
# <Response [200]>
```

Le résultat est un code `200`, cela signifie que le protocole HTTP a bien transféré des données.

Pour accéder au contenu, tu peux utiliser la méthode `.json()` :

```python
import requests
link = 'https://api.chucknorris.io/jokes/random'
r = requests.get(link)
print(r.json())
# {'categories': [], 'created_at': '2020-01-05 13:42:30.730109', 'icon_url': 'https://api.chucknorris.io/img/avatar/chuck-norris.png', 'id': '_eBhT44NSq28ErFpLyB1vQ', 'updated_at': '2020-01-05 13:42:30.730109', 'url': 'https://api.chucknorris.io/jokes/_eBhT44NSq28ErFpLyB1vQ', 'value': 'Chuck Norris went to Ihop for pizza'}
# (la blague sera différente chez toi : elle est tirée au hasard)
```

Le standard des API REST s'arrête ici. Il va maintenant falloir de ton côté :

1. Lire la documentation de l'API pour affiner la requête
2. Retraiter les données pour les remettre dans un format adapté à la data, souvent un DataFrame Pandas...

## Lire la documentation

La "requête" commence donc :

- par un **endpoint** (une URL à requêter en HTTP)
- suivi d'un point d'interrogation `?`
- suivi de filtres sur des variables

Les filtres sur les variables dépendent de l'implémentation de celui qui développe l'API. Il n'y a pas de règle unique.

C'est la même logique qu'en SQL. Tu sais faire une requête SQL, mais tu as besoin de la documentation pour connaître les colonnes disponibles. Par exemple, `SELECT order_ID FROM orders` fonctionne car il existe une table `orders` et une colonne `order_ID` dans ta base de données. Mais tu pourrais nommer tes tables différemment.
{:.alert-info}

Par exemple, la [documentation de l'API Chuck Norris](https://api.chucknorris.io/) indique que l'on peut filtrer les blagues avec la variable `category`.

Certaines API placent aussi les filtres directement dans le chemin de l'URL, sans `?`. C'est le cas de **The Dog API**, qui permet de récupérer des informations sur les **chiens**. Sa documentation est disponible [ici](https://dog.ceo/dog-api/documentation/breed) : pour obtenir une image aléatoire d'une race, on indique la race dans l'URL, par exemple `https://dog.ceo/api/breed/bulldog/images/random`.

## Exemple d'utilisation de l'API

Essayons de les utiliser. Avec un `?`, chaque variable doit :

- être indiquée sans caractère espace
- être suivie d'un caractère égal `=`
- suivi de la valeur du filtre

```python
link = 'https://api.chucknorris.io/jokes/random?category=dev'
r = requests.get(link)
print(r.json())
```

Si tu souhaites utiliser plusieurs filtres, tu sépares les filtres par des esperluettes `&`. Par exemple, l'API des vélos de Nantes que tu utiliseras dans le challenge accepte la variable `select` (les champs à renvoyer) et la variable `limit` (le nombre de stations) :

```python
link = 'https://data.nantesmetropole.fr/api/explore/v2.1/catalog/datasets/244400404_disponibilite-temps-reel-velos-libre-service-naolib-nantes-metropole/records?select=name,available_bikes&limit=3'
r = requests.get(link)
print(r.json())
```

Et pour The Dog API, qui place les filtres dans le chemin, voici 3 images aléatoires de bulldogs :

```python
link = 'https://dog.ceo/api/breed/bulldog/images/random/3'
r = requests.get(link)
print(r.json())
```

## Transformation en DataFrame

La transformation de JSON vers Pandas est expliquée dans les ressources dédiées (voir les pré-requis en haut de cette ressource).  
Tu peux transformer en DataFrame le résultat de ce que renvoie l'API.  
On repart ici avec notre API de Chuck Norris.

```python
import pandas as pd
import requests

# URL de l'API des blagues Chuck Norris
link = 'https://api.chucknorris.io/jokes/random'

# Effectuer une requête à l'API
r = requests.get(link)
data = r.json()

# Normalisation des données dans un DataFrame
df = pd.json_normalize(data)

# Affichage des colonnes pertinentes
print(df[['value', 'created_at']])
```

**Documentation sur l'API utilisée dans le challenge**

[https://data.nantesmetropole.fr/explore/dataset/244400404_disponibilite-temps-reel-velos-libre-service-naolib-nantes-metropole/api/](https://data.nantesmetropole.fr/explore/dataset/244400404_disponibilite-temps-reel-velos-libre-service-naolib-nantes-metropole/api/)
{:.alert-info}

## Challenge

Récupère les données [depuis l'API REST suivante](https://data.nantesmetropole.fr/api/explore/v2.1/catalog/datasets/244400404_disponibilite-temps-reel-velos-libre-service-naolib-nantes-metropole/records?limit=100) (l'API renvoie au maximum 100 stations par requête).

La documentation de l'API est [disponible ici](https://data.nantesmetropole.fr/explore/dataset/244400404_disponibilite-temps-reel-velos-libre-service-naolib-nantes-metropole/api/).

Affiche un DataFrame avec l'adresse de chaque station, et le taux de remplissage associé (c'est-à-dire le nombre de vélos disponibles `available_bikes` / le nombre d'emplacements total `bike_stands`).

Observe bien les données avant de calculer : certaines valeurs numériques sont renvoyées sous forme de texte, et certaines stations ont 0 emplacement.
{:.alert-warning}

Résultat attendu (les adresses et les taux de remplissage seront différents, car les données sont générées en temps réel) :

![](images/resultat-attendu-taux-de-remplissage.png)

### Critères de réussite

- Le DataFrame est affiché

---

[Voir la solution](solution){:.alert-info}
