# Trafic — la ville en mouvement

Un jeu de gestion de circulation vu du dessus. La ville grandit toute seule le long des routes ; à vous de dessiner les rues, les ponts et les viaducs qui empêchent les bouchons de l'asphyxier.

**Jouer :** https://louskyfly.github.io/trafic/  
**Salle de jeux :** https://louskyfly.github.io/salle-de-jeux/

![Aperçu du jeu](preview.jpg)

## Le jeu

- Une carte de 60 × 36 cases avec une rivière, un lac et un hameau de départ.
- La ville pousse automatiquement autour de vos routes. Plus la circulation est fluide, plus elle attire d'habitants.
- **Routes** : tracées au doigt ou à la souris, raccordées automatiquement au réseau.
- **Ponts** : franchissent la rivière et le lac.
- **Viaducs** : passent au-dessus des carrefours et de l'eau, avec des rampes aux extrémités. Les voitures les empruntent plus vite.
- **Démolition** : retire les routes, les viaducs et les bâtiments pour ouvrir de nouveaux axes.
- Simulation de voitures : feux alternés aux carrefours, files par voie, ralentissements, itinéraires calculés sur le réseau.
- Jauge de circulation, budget, paliers de ville, primes, cycle jour/nuit, sauvegarde automatique.
- Objectif : atteindre la métropole (2 600 habitants) sans laisser le réseau s'engorger.

## Contrôles

| Action | Contrôle |
| --- | --- |
| Tracer / placer | Glisser le doigt ou la souris |
| Changer d'outil | Boutons en bas, ou touches 1–4 |
| Zoom / déplacer | Deux doigts, ou molette |
| Recentrer | Bouton ◎, ou touche R |
| Pause | Bouton pause, ou Espace |
| Aide | Bouton ?, ou touche H |

## Technique

Un seul `index.html`, sans dépendance ni build : HTML, CSS et JavaScript natifs, rendu Canvas 2D. Le terrain est pré-rendu sur un calque hors écran ; le trafic, les bâtiments et les effets sont dessinés à chaque image.

```text
index.html           jeu complet (interface + simulation + rendu)
icon.svg             icône
icon-192.png         icône PWA
icon-512.png         icône PWA
manifest.webmanifest
preview.jpg
```

## Déploiement

GitHub Pages, branche `main`, racine du dépôt (aucune étape de build).

## Notes

- Les données restent dans le navigateur (`localStorage`).
- Optimisé pour iPad en paysage et pour le bureau ; en portrait, pincer pour zoomer.
- Pas d'assets externes : tout est dessiné ou généré.
