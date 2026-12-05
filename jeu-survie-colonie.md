# Jeu de survie et de colonie 2D — Document de conception

## Vision

Un jeu 2D vue de dessus (type Stardew Valley / Zelda) sur une grande carte à plusieurs biomes. Le joueur commence seul, sans rien, dans un biome facile (petite forêt mixte peu dense). Il survit, explore, rencontre des civilisations, recrute des gens, trouve un endroit où s'établir, fonde une base, puis fait grandir une ville en automatisant la production (robots, chaînes de production).

**Inspirations :** Minecraft, Astroneer, RimWorld, Settlers, les tycoons.

**Parcours du joueur :** survie → exploration → recrutement → fondation → gestion de ville → automatisation.

## Principes de conception

- **Une phase à la fois.** Chaque phase doit être jouable et amusante seule avant de passer à la suivante.
- **Prototype moche d'abord.** Carrés de couleur, aucun son, jusqu'à ce que la mécanique soit fun.
- **Assets gratuits.** Réutiliser des images libres (kenney.nl, itch.io) plutôt que dessiner.
- **Pas de feature creep.** La vision complète est une boussole, pas un plan de travail immédiat.

## Outils

- **Moteur :** Godot 4 (GDScript, proche de Python)
- **Carte :** TileMap de Godot
- **Génération du monde :** bruit Perlin/Simplex (FastNoiseLite dans Godot)
- **Contrôle de version :** Git

## Phases de développement

### Phase 1 — Survie solo (le vrai premier jeu)

**Objectif :** un petit jeu de survie complet dans un seul biome.

- Personnage qui se déplace sur une carte de tuiles (forêt avec arbres)
- Récolte de bois et de pierre
- Inventaire simple
- Fabrication d'outils (bois, puis pierre)
- Un mob simple qui attaque
- Barre de vie et mort/réapparition
- Cycle jour/nuit
- Sauvegarde et chargement

**Critère de réussite :** on peut jouer 15 à 30 minutes et s'amuser.

### Phase 2 — Monde et exploration

**Objectif :** une grande carte avec plusieurs biomes.

- Génération procédurale de la carte (3-4 biomes : forêt, plaine, désert, montagne)
- Un ou deux mobs spécifiques par biome
- Ressources propres à chaque biome (dont le fer)
- Outils et armes en fer
- Brouillard de guerre / découverte de la carte
- Caméra qui suit le joueur, minimap simple

**Critère de réussite :** explorer donne envie de voir le biome suivant.

### Phase 3 — Civilisations et recrutement

**Objectif :** rencontrer des gens et former une équipe.

- Villages PNJ placés sur la carte
- Dialogues et échanges simples (troc)
- Système de recrutement (conditions : ressources, quêtes simples)
- Compagnons qui suivent le joueur
- Statistiques et compétences de base des recrues

**Critère de réussite :** recruter quelqu'un donne un vrai sentiment de progression.

### Phase 4 — Fondation de la base

**Objectif :** choisir un site et s'y établir.

- Mode construction (poser des bâtiments sur la grille)
- Bâtiments de base : abris, stockage, atelier
- Assignation de tâches aux villageois (récolte, construction)
- Besoins de base des habitants (nourriture, repos)
- Pathfinding pour les PNJ (AStar de Godot)

**Critère de réussite :** les villageois travaillent sans qu'on les contrôle un par un.

### Phase 5 — Gestion de ville et automatisation

**Objectif :** faire grandir la ville de façon autonome.

- Économie de la ville (production, consommation, commerce)
- Ressources primaires, puis transformées
- Robots et machines automatisées
- Chaînes de production
- Objectifs de croissance (population, production)
- Événements et menaces (mobs, saisons)

**Critère de réussite :** optimiser sa ville est aussi satisfaisant que l'explorer.

## Difficultés prévues

| Sujet | Risque | Réponse |
|---|---|---|
| IA des PNJ (tâches, chemins) | Le plus dur techniquement (phases 4-5) | Commencer par des règles simples, itérer |
| Quantité de contenu | Chaque biome, mob, bâtiment demande du travail | Assets gratuits, contenu minimal par phase |
| Génération de carte | Biomes cohérents | Bruit combiné (altitude + humidité) |
| Performance | Grande carte, beaucoup d'entités | Charger par chunks, optimiser plus tard |
| Motivation | Projet long | Phases courtes et jouables |

## Prochaine étape

1. Installer Godot 4.
2. Créer un projet 2D vide.
3. Faire un personnage qui se déplace sur une carte de tuiles (Phase 1, étape 1).
