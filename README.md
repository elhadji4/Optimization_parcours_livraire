# Optimisation de parcours — Algorithme de Dijkstra

## Description

Ce projet trouve le chemin le moins coûteux entre deux points d'une ville
représentée par une matrice. Chaque cellule de la matrice représente un lieu :
sa valeur est le coût de passage, et la valeur `-1` représente un obstacle
infranchissable.

L'algorithme utilisé est celui de **Dijkstra**, méthode classique de recherche
du plus court chemin dans un graphe pondéré.

## Fonctionnement

1. **Représentation de la ville** : une matrice où les valeurs positives sont
   les coûts d'accès aux cellules et `-1` un obstacle.
2. **Initialisation** : distance infinie pour toutes les cellules, sauf le
   départ ; un tableau de prédécesseurs permet de retracer le chemin.
3. **Exploration des voisins** : à chaque étape, les voisins accessibles
   (haut, bas, gauche, droite) sont explorés via une file de priorité
   (`heapq`), qui traite d'abord la cellule de coût minimal.
4. **Mise à jour des distances** : un voisin est mis à jour si un chemin plus
   court est trouvé.
5. **Reconstruction du chemin** : une fois l'arrivée atteinte, le chemin
   optimal est reconstruit en suivant les prédécesseurs.

La complexité de Dijkstra est de O((E + V) log V), où E est le nombre d'arêtes
et V le nombre de sommets (ici, les cellules).

## Installation

Aucune dépendance externe : bibliothèque standard Python uniquement
(Python 3.x).

## Utilisation

```bash
python main.py
```

L'exemple intégré applique l'algorithme à une ville 5×5, du point de départ
(0, 0) au point d'arrivée (4, 4), en tenant compte des obstacles. Le programme
affiche le coût minimal, le chemin optimal et sa longueur.

## Technologies

- Python 3 (bibliothèque standard : `heapq`)

## Améliorations possibles

- Gérer des graphes dynamiques ou plus complexes, où les coûts des cellules
  varient dans le temps.
- Optimiser la mémoire et le temps d'exécution pour de très grands graphes.
