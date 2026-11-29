# DofusJob

Planificateur de boucles de récolte pour les métiers de Dofus. Il estime un itinéraire selon les ressources, les niveaux de métiers et le point de départ, avec deux objectifs : gagner de l'XP ou récolter une ressource choisie.

## Fonctionnement

- Choisis un métier principal, son niveau et, si besoin, des métiers secondaires.
- Sélectionne l'objectif XP ou une ressource cible.
- Consulte les spots et les ressources disponibles selon tes niveaux.
- Génère une boucle avec les trajets à pied, les zaaps et les transporteurs pris en charge par les données.
- Copie les commandes `/travel x y` et les quantités estimées de chaque ressource.
- Explore la carte du Monde des Douze avec zoom, déplacement et aperçu de la map active.

## Comment l'itinéraire est estimé

Le calcul est une heuristique gloutonne : à chaque étape, il choisit le spot au meilleur score local, en combinant XP par durée estimée, diversité des ressources et proximité avec l'étape précédente. Il ne compare pas toutes les permutations de spots et ne garantit donc pas l'itinéraire globalement optimal.

Les durées sont des approximations définies dans le planificateur : 2,8 secondes par déplacement de map, 12 secondes par zaap et 3 secondes par node récolté. Elles ne modélisent pas les combats, les interruptions, les variations de vitesse du joueur, les chargements ni les autres imprévus en jeu. Les résultats servent à comparer des boucles possibles, pas à promettre un rendement réel.

## Données

Le fichier `src/generated/dofusData.js` est généré avec :

- la release Dofusdude `dofus3-main` 3.6.6.6 pour les maps, sous-zones, métiers, traductions et zaaps ;
- l'API Dofusdude pour les noms et icônes des ressources ;
- l'API DofusDB `recoltables2` pour les emplacements et quantités de nodes par map et cellule.

Pour régénérer ces données :

```bash
node scripts/generate_dofus_data.mjs
```

Les données issues de DofusDB sont soumises à la LPNC-IA 1.0. Le projet doit rester non commercial et respecter les conditions de cette licence.

## Développement

Prérequis : Node.js et npm.

```bash
npm install
npm run dev
npm run build
npm test
```

## Déploiement

Netlify publie le dossier `dist/` après `npm run build`, selon `netlify.toml`.

## Licences et propriété intellectuelle

Le code est sous licence GPL-3.0-or-later. Dofus, ses cartes, ses noms et ses illustrations appartiennent à Ankama. Consulte les conditions des sources de données avant toute redistribution ou réutilisation.
