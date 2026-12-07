<p align="center"><img src=".github/banner.png" alt="dnd5e-accueil-cercle-de-pierre" width="100%"></p>

# D&D 5e – Écran d'accueil (Cercle de Pierre, Faerûn)

Écran d'accueil pour Foundry VTT (v13 / v14, système dnd5e), commun aux deux mondes D&D de magisterphamtom : **Le Cercle de Pierre** (violet et or, la Guerre des Drows) et **Aventures en Faerûn** (table du cartographe azur et or). L'habillage suit le monde (réglage « Habillage », automatique par défaut). Il s'ouvre à chaque session, sur fond transparent : la scène d'arrivée reste visible derrière.

## Ce qu'il fait

- **Deux styles**, au choix de chaque joueur :
  - **le grimoire enluminé** : un parchemin qui se déroule au survol (date du calendrier, lieu de la compagnie), la chronique du jour et le portrait du personnage, la carte en planche, des onglets de cuir sur la tranche ;
  - **la table du cartographe** : la carte au centre, des fanions de part et d'autre.
- **La carte de la région** avec le point rouge qui montre où est la compagnie et son trajet en pointillés (le MJ déplace le point à la souris).
- **Les accès** : ma fiche, mon journal de bord (pages nouvelles), la compagnie, les cartes vues sans changer de scène, la dernière séance (module Résumé hebdomadaire), le savoir (wiki des joueurs), la boîte à outils des modules ; pour le MJ, son bureau, la préparation de la partie (import de compendiums) et les réglages.
- **Habillages par classe**, choisis d'après la classe du personnage : rôdeur, barbare, ensorceleur, barde, prêtre de Torm. Chacun a ses couleurs, ses décors et ses animations (feuilles qui tombent, sang, flammes, notes de musique, lumière de Torm…).
- **Les sorts de chaque personnage** joués sur la carte toutes les 10 secondes avec les animations de **JB2A** (boule de feu, marque du chasseur, arme spirituelle avec secousse et failles…), d'après les sorts présents sur sa fiche.
- **Chacun règle son écran** : style, habillage, animations, taille du grimoire, des onglets et du parchemin, disposition des éléments. Le MJ peut donner sa disposition aux joueurs.
- **Le MJ règle tous les textes** sur place (titre, sous-titre, nom de la compagnie, lieu, texte de la page, légende de la carte, textes des onglets). La date vient du calendrier du monde.

## Installation

Dans Foundry : *Modules complémentaires › Installer un module*, coller l'URL du manifeste :

```
https://github.com/magisterphamtom/dnd5e-accueil-cercle-de-pierre/releases/latest/download/module.json
```

Modules recommandés : **JB2A** (animations des sorts), **Résumé hebdomadaire** (`resume-hebdo`), **Mini Calendar** (date), **Messages secrets**.

## Réglages

- *Configurer les paramètres* : style par défaut (MJ), écran d'accueil à chaque session (MJ), et pour chacun : mon style, l'habillage de mon accueil, les animations, les tailles.
- Sur l'écran : crayon (textes, MJ), bouton de mise en place, bouton de style ; *Bureau du MJ › Réglages* pour l'image de la carte, de la boussole et du symbole de Torm, les dossiers (personnages, journaux, wiki) et les cartes à montrer.

## Crédits

- Code : magisterphamtom (licence MIT).
- Polices Cinzel, Cinzel Decorative, EB Garamond, UnifrakturCook : SIL Open Font License (fichiers `fonts/OFL-*.txt`).
- Animations : JB2A (module à installer à part, licence CC BY-NC-SA), lues depuis son dossier, non incluses ici.

## Nouveautés 0.11.0 (accueil commun)

- **Un seul module pour les deux mondes** : Faerûn garde son look (table du cartographe azur et or, sans habillage de classe), et peut aussi passer au grimoire.
- **Mes compagnons** : chaque joueur voit les autres aventuriers (portrait, espèce et classe, niveau, « joué par »), un clic ouvre le portrait en grand.
- **L'œil** : en « Disposer mon écran », un œil sur chaque étiquette la cache sur ton écran ; le MJ peut passer l'œil en mode « pour les joueurs » et cacher une étiquette à tous les joueurs.
- **Cartes partagées** : un clic sur une carte de la vision pose un ping chez tous ceux qui la regardent ; Maj+clic du MJ l'ouvre chez tous les joueurs ; le MJ cache une carte aux joueurs (« Montrée / Cachée aux joueurs ») et range les onglets en les faisant glisser.
- **Boîte à outils** : la Régie du MJ (module `regie-gardien`) pour le MJ.
- **Macro « Écran d'accueil »** créée une fois dans le dossier « Outils de la table » ; **bouton Style** en bas à gauche, déplaçable à la souris (chacun chez soi).
