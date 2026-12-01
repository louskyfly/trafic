# Trafic — la ville en mouvement

Un jeu de gestion urbaine vu du dessus. La ville grandit toute seule ; à vous de dessiner les routes, de bâtir les fermes et les entrepôts, d'approvisionner les marchés, d'ouvrir cliniques et écoles, et de garder la circulation fluide.

**Jouer :** https://louskyfly.github.io/trafic/  
**Salle de jeux :** https://louskyfly.github.io/salle-de-jeux/

![Aperçu du jeu](preview.jpg)

## Le jeu

- Une carte de 60 × 36 cases avec une rivière, un lac et un hameau de départ.
- La ville pousse automatiquement autour de vos routes. Plus elle est heureuse et bien nourrie, plus elle attire d'habitants.
- **Routes, ponts et viaducs** : tracés au doigt, raccordés automatiquement. Les viaducs sautent les carrefours et sont plus rapides.
- **Chaîne d'approvisionnement** : les fermes produisent des provisions, les entrepôts les stockent, les camions livrent les marchés. Les habitants consomment ; un marché vide provoque une pénurie.
- **Bâtiments à construire** : ferme, entrepôt, marché, usine, clinique, école, parc. Chaque bâtiment doit être relié à une route et au même réseau que ses clients ou fournisseurs.
- **Camions de livraison** : ils circulent sur votre réseau, chargent, livrent et subissent les bouchons. Un camion bloqué fait demi-tour avec sa marchandise.
- **Services publics** : les cliniques et écoles couvrent les foyers dans un rayon ; les parcs améliorent le cadre de vie. La couverture dépend du quartier routier.
- **Bonheur et emploi** : provisions, circulation, santé, éducation, parcs et emplois déterminent la croissance et les revenus.
- **Budget** : taxes réglables, revenus des commerces, entretien des routes et bâtiments. Un tableau de bord détaille tout.
- **Heures de pointe** : le trafic suit un cycle jour/nuit (matin, soirée, nuit plus calme).
- **Missions** : nourrir le hameau, stocker les récoltes, livrer les commerces, ouvrir une clinique puis une école, atteindre la métropole.
- **Vue approvisionnement** : stocks des fermes/entrepôts/marchés, livraisons en cours, commerces vides.
- **Sauvegarde automatique**, paliers de ville, primes, démolition avec remboursement partiel.

## Contrôles

| Action | Contrôle |
| --- | --- |
| Tracer / placer | Glisser le doigt ou la souris |
| Construire | Bouton **Bâtir** (ou touche 5), puis toucher une case |
| Changer d'outil | Boutons en bas, ou touches 1–4 |
| Tableau de bord | Jauge **Provisions** ou menu ⋯ |
| Vue approvisionnement | Menu ⋯ → Vue approvisionnement |
| Zoom / déplacer | Deux doigts, ou molette |
| Recentrer | Bouton ◎, ou touche R |
| Pause | Bouton pause, ou Espace |
| Aide | Bouton ?, ou touche H |

## Technique

Un seul `index.html`, sans dépendance ni build : HTML, CSS et JavaScript natifs, rendu Canvas 2D. Le terrain est pré-rendu sur un calque hors écran ; le trafic, les bâtiments, les camions et les effets sont dessinés à chaque image. Les livraisons utilisent le même réseau et le même pathfinding que les voitures.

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
