# AVANT LA PLUIE
## Dossier de transmission à Antigravity — vision, gameplay, architecture modulaire et faisabilité AAA

**Version :** 0.1 — 26 décembre 2026  
**Statut :** document de conception et de discussion. Aucun prototype jouable du nouveau jeu n'a encore été livré ou validé.  
**Promesse :** découvrir un Cameroun crédible dans un monde ouvert qui évolue et se souvient des actions de chaque joueur.

---

## 1. Instruction de départ pour Antigravity

Tu accompagnes le porteur du projet dans la conception et le développement d'un jeu vidéo indépendant ambitieux. Lis ce dossier en entier avant de proposer une architecture, des ressources ou du code.

- Les exigences du porteur du projet sont distinctes des pistes proposées dans ce dossier. Ne considère pas les propositions comme des décisions irréversibles.
- La priorité est **la qualité, le réalisme et l'identité du jeu**, avec une architecture modulaire et maintenable. Ne réponds pas en réduisant automatiquement l'ambition à un jeu générique low-poly. En revanche, propose des étapes réalisables pour atteindre cette ambition.
- Sois critique : chiffre les hypothèses quand les données le permettent, vérifie la compatibilité des outils, signale les inconnues et compare les alternatives. Ne promets pas un résultat AAA ni une durée de production non fondée.
- Si un dépôt existe, inspecte d'abord son arborescence, sa version de Godot, ses ressources et ses tests. Ne remplace pas à l'aveugle un projet existant.
- La demande immédiate est de poursuivre la **discussion de conception et de faisabilité**. Propose un premier prototype étroit et ses critères de réussite, puis fais valider les choix qui changent sensiblement le projet avant de lancer une production importante.
- En développement : écris de petites évolutions testables, lance effectivement les tests disponibles et distingue ce qui a été exécuté de ce qui a seulement été vérifié sur papier. Ne présente jamais une capture, un test headless ou une scène provisoire comme la preuve d'un jeu entier terminé.

## 2. Contexte et exigences exprimées

Le porteur du projet est un étudiant au Cameroun, travaillant avec les moyens d'un petit studio. Il possède un PC sans GPU dédié (configuration exacte inconnue), un téléphone et accède parfois à un GPU T4 sur Google Colab. Il souhaite utiliser des agents de programmation, notamment Antigravity/Codex, pour accélérer le travail.

Le projet doit :

1. Être un jeu 3D à missions, avec déplacements libres, exploration et interactions. GTA est une référence de format (ville, personnages, missions et liberté), **pas un modèle à cloner**.
2. Avoir une identité camerounaise convaincante : une ville qui ne ressemble pas à une architecture occidentale générique à laquelle on aurait ajouté des panneaux africains.
3. Viser des visuels réalistes, une ambiance et une finition très haut de gamme, idéalement dignes d'une vitrine AAA. Le jeu doit aussi rester agréable à contrôler.
4. Offrir un monde dynamique. Deux personnes jouant à la même mission séparément peuvent voir des situations, rencontres ou solutions différentes. Les variations doivent avoir du sens.
5. Prévoir des modes multijoueurs en ligne à terme, éventuellement des expériences courtes et rejouables inspirées du plaisir de jouer entre amis dans des jeux comme Free Fire. Aucun battle royale n'est encore spécifié.
6. Rechercher une authenticité des voix et dialogues camerounais ; éviter les voix génériques et les accents caricaturaux.
7. Être modulaire, extensible, documenté, maintenable et testable, pour permettre à plusieurs agents IA et humains de travailler sur des composants limités sans casser les autres.
8. Permettre l'usage d'assets privés autorisés, de bibliothèques publiques sous licences compatibles et d'assets générés ou procéduraux si cela aide effectivement la qualité.

### Historique utile : l'expérience du jeu de course

Un ancien projet de jeu de course avec Godot MCP et Antigravity a été essayé durant environ un mois. Les résultats ne ressemblaient pas au Cameroun, en particulier les routes et le paysage. La zone Foréké-Dschang vers Santchou avait été envisagée pour ce projet antérieur. Celui-ci est mis de côté : il ne constitue ni un dépôt prouvé du nouveau jeu, ni un choix de localisation pour Avant la pluie.

Il avait été proposé un workflow réutilisable de collecte cartographique, relief, photos, commerces et points remarquables, au lieu de demander à l'IA d'inventer toute une scène. Cette approche est conservée comme piste de production ; ses outils n'ont pas été implémentés.

## 3. Vision créative : un monde qui se souvient

**Titre de travail :** Avant la pluie (non définitif).  
**Genre proposé :** aventure narrative et action en monde ouvert, avec simulation sociale et missions évolutives.  
**Cadre :** ville fictive inspirée de lieux camerounais observables, ou quartier réel reproduit avec autorisations adéquates. Ville exacte et époque à confirmer.  
**Perspective proposée :** troisième personne, caméra libre, exploration à pied ; conduite à valider comme mécanique centrale ou secondaire.

Le joueur est un habitant du quartier qui crée des liens, rend des services, prend des décisions et fait face aux situations de la vie locale. L'enjeu n'est pas seulement de gagner de l'argent, réussir des missions ou accumuler des points : c'est de comprendre un environnement humain vivant et d'en exploiter intelligemment les possibilités. Cela peut inclure humour, tension, mystère, poursuites non dangereuses et dilemmes, sans réduire le Cameroun à un unique cliché.

La boucle centrale à éprouver :

1. Observer les lieux, les personnes, les messages et ce qui change dans le quartier.
2. Recevoir ou découvrir un objectif.
3. Trouver une solution (se déplacer, parler, négocier, coopérer, récupérer un objet, réparer, choisir un autre itinéraire).
4. Résoudre ou transformer le problème selon les contraintes du moment.
5. Constater les conséquences : confiance, disponibilité des personnages, nouvelles opportunités, nouvelles informations.
6. Retrouver un quartier qui se comporte différemment à la prochaine mission.

### Trois piliers distinctifs

| Pilier | Expérience de jeu | Principe de conception |
|---|---|---|
| Mémoire sociale | Un voisin reconnaît un service rendu ou une promesse non tenue. | États et événements persistants, mémoire spécifique à chaque personnage et propagation limitée de l'information. |
| Missions évolutives | La pluie, une fermeture ou un imprévu transforme un plan sans imposer systématiquement un écran d'échec. | Objectifs à préconditions et effets ; alternatives écrites et testées, progression possible par plusieurs routes cohérentes. |
| Coopération asymétrique | Deux joueurs possèdent parfois des indices différents et peuvent s'entraider. | Même état physique du monde partagé ; informations et relations personnelles distinctes, avec synchronisation serveur. |

Ces mécanismes ne sont pas présentés comme une invention mondiale sans précédent. Ce qui doit distinguer le jeu est leur combinaison, la richesse des conséquences lisibles et le contexte camerounais qui devient une partie du gameplay.

## 4. Mission emblématique : « Avant la pluie »

*Exemple proposé, à discuter ; il ne fixe pas toute l'histoire.*

Une fête de quartier doit avoir lieu avant l'arrivée d'un orage. L'installation sonore ne fonctionne plus. Un réparateur, un commerçant et des habitants ont chacun leurs horaires, leurs préoccupations et des relations avec le joueur.

- **Partie A :** le joueur a auparavant tenu une promesse au réparateur. Celui-ci ouvre, accepte de l'aider et lui indique où se trouve le câble de remplacement.
- **Partie B :** le joueur a oublié la même promesse. Le réparateur demande un service en retour, ou donne une autre piste. L'objectif peut toujours être atteint.
- **Partie C :** la livraison du matériel est passée par un autre lieu et l'orage arrive tôt. On peut déplacer une partie de la fête vers un espace couvert.
- **Coopération :** le premier joueur connaît le contact du réparateur, le second sait où se trouve la livraison. Ils se répartissent les tâches et peuvent partager leurs informations.

La pluie, les horaires et les alternatives sont explicitement reliés aux règles du monde. Ne lance pas un générateur aléatoire à chaque mission. Conserve un journal des événements, leur cause et leur ordre. Les habitants n'ont pas accès magiquement à la connaissance du joueur : chaque information a une source (témoin, dialogue, message, observation).

**Premier prototype de gameplay :** même rue, même bâtiment, même heure, même mission, deux sauvegardes différant uniquement par une promesse tenue ou brisée. Les deux réponses doivent être fiables et permettre une conclusion. Ensuite, sans leur expliquer la règle, demander à des testeurs pourquoi le voisin a réagi ainsi. S'ils pensent que c'est arbitraire, améliorer la mise en scène ou le dialogue avant d'ajouter des systèmes.

## 5. Réalisme du monde : simulation et IA

### Simulation déterministe et événements

Vise d'abord des règles lisibles, pas un LLM par habitant :

- Horloge logique indépendante de l'horloge réelle, calendrier, météo et transitions cohérentes.
- Horaires des habitants : domicile, commerces, travail, déplacements, repos, activités. Contraintes simples liées au temps et aux lieux.
- Personnages avec identifiant stable, rôle, besoins, objectifs, relations, humeur/état et souvenirs pertinents.
- Mémoire limitée et structurée, par exemple événement, protagonistes, lieu, date de jeu, gravité, confiance, témoins. Éviter un historique illimité.
- Moteur de décisions : machines à états pour les comportements simples, puis utility AI ou behavior tree lorsque la complexité le justifie. Utiliser navigation et évitement locaux ; mise à jour plus espacée pour les personnages éloignés.
- Événements de quartier pouvant affecter plusieurs habitants et missions (pluie, fermeture, livraison, circulation, rassemblement). Des causes et règles explicites, pas de changement arbitraire pour impressionner.
- Les acteurs éloignés peuvent être simulés de façon abstraite, puis matérialisés au chargement. Ne pas simuler toutes les animations de toute la ville à chaque frame.

### Dialogue et IA générative

- Dialogues importants écrits et relus par des locuteurs locaux. Variantes en fonction de l'état du monde.
- IA d'aide à l'écriture et à la création de variantes **hors ligne**, validation humaine des faits, de la voix, de la cohérence et du rythme.
- Au départ, pas d'abonnement à un grand LLM nécessaire au lancement du jeu. Les réponses narratives sont sélectionnées à partir d'un contexte structuré.
- Si une IA conversationnelle est étudiée plus tard, elle ne doit pas pouvoir modifier librement le monde. Les actions passent par des commandes validées et autorisées par le moteur. Limiter temps de réponse, coûts, données personnelles, contenu et mémoire. Prévoir un dialogue de secours hors connexion.
- Ne pas présenter une conversation plausible comme une intelligence autonome. Vérifier les comportements pris en charge et leurs limites.

## 6. Architecture logicielle modulaire proposée

Godot 4.x avec GDScript et Blender constituent la première piste économique. Choisir et figer une version stable après vérification du PC, des exports et des extensions. C# ou GDExtension seulement si le profilage ou l'architecture le justifie et si l'outillage les prend en charge.

### Séparation des responsabilités

| Module | Possède / traite | Ne doit pas posséder |
|---|---|---|
| core | Identifiants, événements et commandes typés, horloge logique, validation, contrats | Logique d'une mission particulière ou contrôle de caméra |
| world | Carte, zones, streaming, lieux, navigation, état météo/temps | Dialogue et règles sociales spécifiques |
| simulation / population | Horaires, disponibilité, décisions et déplacements | Rendu du personnage et texte des missions |
| social | Mémoire, confiance, réputation locale et connaissances | Autorité réseau, UI |
| missions | Conditions, objectifs, transitions, effets, récompenses et fins | Instances physiques de personnages ou références de niveau en dur |
| gameplay | Entrées, locomotion, interaction, inventaire ; plus tard conduite | Modèle de sauvegarde global |
| dialogue | Sélection des répliques, sous-titres et localisation | Altération arbitraire des relations |
| presentation | Interface, caméra, animation, rendu et audio | Règles de progression ou vérité du monde |
| persistence | Sérialisation, migrations de sauvegarde, reprise | Réécriture des règles de jeu |
| network | Sessions, autorité, validation des commandes, réplication et reconnexion | IA narrative et création d'assets |
| tools / content | Import, audit, génération contrôlée, validation d'assets et de scénarios | Accès direct à des secrets dans le client |

Les modules doivent exposer quelques interfaces publiques stables. Les dépendances vont des adaptateurs (UI, réseau, scène) vers les règles du jeu, pas dans tous les sens. Les changements d'état critiques passent par des commandes validées, puis des événements. Un bus d'événements peut relier des domaines, mais ne doit pas devenir un système de communications non traçables.

Exemples de contrats (illustratifs) :

- `ActionPerformed(actor_id, kind, target_id, zone_id, world_time)`
- `PromiseKept(actor_id, npc_id, promise_id)`
- `RequestItem(actor_id, npc_id, item_id)` → résultat explicite accepté/refusé/alternative
- `MissionState(mission_id, stage_id, status, objective_ids)`
- `WorldState(seed, tick, version, zone_states)`
- `PlayerKnowledge(player_id, fact_ids)`

### Structure de dépôt indicative

```text
avant-la-pluie/
  project.godot
  README.md
  docs/
    game_design.md
    architecture.md
    decisions/             # ADR : raisons des décisions techniques
    performance_budgets.md
    test_plan.md
  core/
    contracts/
    domain/
  features/
    world/
    population/
    social/
    missions/
    gameplay/
    dialogue/
    presentation/
    persistence/
    network/
  content/
    districts/
    characters/
    missions/
    localisation/
  assets/
    shared/
    third_party/
  tools/
    inspect_zone/
    build_zone/
    review_zone/
  tests/
    unit/
    integration/
    scenarios/
  licenses/
    asset_manifest.csv
```

Ne génère pas des répertoires vides ou une usine à abstractions uniquement pour suivre ce dessin. Démarre avec ce qui est nécessaire à un prototype, adapte l'arborescence à Godot et garde les scènes, scripts et ressources proches lorsqu'ils évoluent ensemble.

### Règles de maintenabilité

- Scènes réutilisables, Resources typées pour les données et les définitions de mission ; Composition et signaux ciblés plutôt qu'une classe globale qui fait tout.
- Pas de dépendance fragile à des chemins de nœuds d'autres scènes. Injection des références par le parent ou contrats explicites ; autoloads limités aux services réellement globaux.
- Séparer les définitions (mission, personnage, lieu, objet) des instances et états sauvegardés. Identifiants stables et schémas versionnés avec migration.
- Fichiers et noms cohérents, documentation des interfaces, format automatique et tests. Un agent code une petite fonctionnalité dans un module, vérifie la régression et décrit le résultat avant la suivante.
- Git pour historique et revue ; LFS ou stockage versionné séparé pour gros assets si nécessaire, selon quotas. Ne pas inclure caches générés, identifiants, jetons ou fichiers de capture privés dans le dépôt.
- Prévoir une scène de démonstration isolée par système quand utile. Un test headless vérifie des règles ; il ne remplace ni le contrôle en jeu, ni les tests visuels.

## 7. Le vrai réalisme camerounais : pipeline géographique et artistique

Le photoréalisme ne vient pas seulement du moteur. La fidélité locale dépend des références, des proportions, de la lumière, des matériaux, de l'animation, des sons et des usages du lieu. L'agent IA doit auditer avant de créer.

### 7.1 Sources possibles (droits à vérifier au cas par cas)

- OpenStreetMap / Geofabrik : réseau routier, formes de bâtiments, lieux et points d'intérêt présents. Les données sont incomplètes, notamment pour les hauteurs et matériaux ; respecter l'attribution et les obligations de la licence ODbL.
- Copernicus DEM GLO-30 : relief à une résolution d'environ 30 m. Suffisant comme base de grandes formes, pas pour marches, caniveaux, bordures, nids-de-poule ou précision centimétrique.
- Photographies de rue, Mapillary, KartaView, Wikimedia Commons et images personnelles autorisées. Vérifier les conditions d'usage, la licence de chaque ressource, la date, les auteurs, l'attribution et la possibilité réelle de réutilisation dans un jeu ou un pipeline de reconstruction. Ne pas supposer qu'une image accessible publiquement est libre.
- Marques, commerces, visages et plaques : ne pas copier indistinctement des enseignes ou des personnes identifiables. Fictionnaliser si nécessaire et faire vérifier les droits avant publication.
- Ne pas télécharger massivement Google Street View ni en reconstruire des assets sans autorisation appropriée. Privilégier les sources ouvertes et références autorisées.
- Recréer certains objets avec des références et des dimensions comprises : portes, clôtures, kiosques, poteaux, matériaux, végétation locale, véhicules, mobilier et panneaux. Vérifier la diversité, sans transformer des exemples en clichés.

### 7.2 Piste concrète de Yaoundé

Un compte rendu de UN Maps indique que le 6 mai 2026 une équipe a collecté **1 265 images Mapillary, sur environ 4 km**, et environ 350 points de terrain dans une zone urbaine de Yaoundé. Source : [CityMapper Externship Cameroon](https://maps.un.org/news/citymapper-externship-un-maps-community-ambassador-and-chapter-initiative-cameroon).

Ce rapport prouve l'existence déclarée de cette collecte, pas la disponibilité des séquences exactes, ni un inventaire de façades. Yaoundé n'a pas encore été choisi. Si cette ville est retenue, inspecter la carte et les captures datées : choisir éventuellement 100–200 m présentant quatre vues exploitables (approche, virage, façade du lieu de mission, vue inverse). Documenter ce qui manque avant de demander de nouvelles photos.

### 7.3 Trois outils réutilisables à créer (concepts, pas implémentations)

**inspect_zone** : entrée = polygone/zone, sources et inventaire d'assets existants. Sortie = rapport OSM/terrain, références image géolocalisées quand possible, inventaire des éléments remarquables, plan de couverture et lacunes. Pour chaque référence : source, date, coordonnées ou niveau d'incertitude, direction, licence et usage autorisé.

**build_zone** : consomme uniquement un manifeste validé. Génère le squelette terrain/rues, volumes de bâtiments, placements, identifiants, points de navigation et scènes modulaires. Distingue ce qui est mesuré, reconstruit et fictif. Les détails non vérifiés ne sont pas des vérités sur le lieu.

**review_zone** : compare des captures Godot et références aux mêmes emplacements/angles ; vérifie relief, largeur, alignements, volumes, topologie, végétation, signes, matériaux, différences et contraintes de performance. Produire une liste de corrections et un statut, pas un score magique « 100 % réaliste ».

Conserver des données source brutes séparées des assets publiés et un manifeste des transformations. Employer un repère métrique local pour transformer les coordonnées géographiques en coordonnées Godot ; définir une origine stable, Y vers le haut, unités en mètres et tests de géométrie. Le workflow doit pouvoir être rejoué sans reconstruire toute la ville si une seule façade change.

## 8. Réalisme AAA : distinguer la qualité d'une scène de l'échelle d'un AAA

### Direction visuelle

- Géométrie correctement proportionnée et repères vrais. Construire d'abord un carrefour ou une rue signature avec toutes les matières visibles à hauteur d'homme.
- Matériaux PBR : couleurs de base sans éclairage peint excessif, normales, rugosité et métallicité adaptés, détails et variation à échelle réelle. Prioriser surfaces proches et façades importantes.
- Éclairage cohérent : une direction solaire, exposition, ciel et variations météo maîtrisés ; ombres de contact, réflexions et lumière indirecte selon le renderer et le budget. Pas d'accumulation d'effets loin de la scène.
- Routes, trottoirs, bordures, caniveaux, sol et transition avec le bâti conformes aux références. Ajouter usure, humidité et petites différences comme des éléments plausibles, pas un filtre global uniforme.
- Personnages : silhouette, vêtements, articulation, démarche, anticipation des gestes, regards, orientation et distance de conversation. Éviter glissement des pieds, traversées d'objets et animations disproportionnées.
- Audio spatialisé, couches d'ambiance qui correspondent à l'heure et au lieu, doublage naturel, interface lisible et contrôles réactifs.
- Prévoir des réglages graphismes bas/moyen/haut. Une bonne direction visuelle ne doit pas dépendre uniquement de ray tracing ou de génération d'images.

### Faisabilité par environnement

| Moyen | Rôle réaliste | Limite à accepter |
|---|---|---|
| PC actuel, sans GPU dédié | Code, Godot léger, Blender modeste, graybox, logique, tests, vérification en basse qualité | Le GPU intégré, la RAM, le CPU et les pilotes sont inconnus. Aucun FPS ou niveau de rendu garanti. |
| Colab CPU/T4, quand disponible | Outils de traitement par lots, textures, photogrammétrie expérimentale, calcul hors ligne, rendus Blender compatibles | Sessions et quotas variables ; ce n'est pas un poste de production temps réel ni un serveur de jeu permanent. |
| VM de développement | Génération du code, tests unitaires et headless, outils de pipeline, inspection automatisée | Un test sans GPU et sans écran n'éprouve pas la fidélité visuelle ou la performance 3D du jeu sur le PC cible. |
| GPU dédié à louer/emprunter plus tard, si nécessaire | Revue visuelle, export d'assets, mesure d'un profil haut de gamme | Coûts et accès à vérifier ; ne pas bâtir tout le projet sur une ressource non garantie. |
| VPS existant 1 vCPU / 2 Go, hébergeant d'autres projets | Éventuellement services légers de test après mesure | Ne pas promettre d'héberger un monde multijoueur dense dessus. Éviter de perturber les autres projets. |

**Décision technique à instruire :** Godot 4.x Compatibility pour tester le matériel faible ; évaluer Forward+ sur un GPU compatible pour le profil visuel élevé. Les deux n'ont pas toutes les mêmes fonctions graphiques. Ne pas écrire un pipeline qui nécessite des effets indisponibles sur le profil bas. La version, le moteur et les plateformes exacts restent à confirmer ; Unreal peut être comparé si un prototype démontre un vrai gain visuel, mais changer d'engine sans test n'est pas une solution automatique.

### Optimisation dès le premier quartier

LOD/HLOD, instanciation des objets répétitifs (MultiMesh), découpage spatial, chargement et déchargement par zones, matériaux sobres au loin, collision simplifiée, lumières statiques précalculées quand compatible et utile, budgets particules, diminution de la simulation éloignée. Utiliser le Profiler avant les optimisations coûteuses.

**Budgets de départ (objectifs à valider, pas résultats mesurés) :**

- Profil faible : essayer 30 FPS stables à 720p/qualité basse (33,3 ms/image en moyenne), sans saccades répétées. Si le PC ne le permet pas, réduire l'ambition de la scène et documenter le compromis.
- Profil haut : viser 60 FPS à 1080p sur une machine cible à définir, ou ajuster selon le rendu voulu (16,7 ms/image). Mesurer sur matériel décrit.
- Noter temps CPU/GPU par frame, percentiles de frame time (notamment p95/p99), RAM, mémoire vidéo si disponible, draw calls, taille du build, temps de chargement et transitions. Ne pas déclarer un FPS à partir d'une capture seule.
- Réviser budgets textures, triangles, animation, population et nombre de véhicules à partir d'une scène mesurée. Les quotas ne sont pas des valeurs universelles.

**Évaluation honnête :** un petit studio peut atteindre un très beau quartier et une courte expérience mémorable. Produire la taille, la diversité, la stabilité, la QA et le contenu d'un AAA mondial est une autre échelle de travail. Ne pas confondre ambition AAA, vitrine graphique ciblée, et production AAA intégrale. Aucune date de sortie ni coût chiffré ne sont défendables tant que matériel, équipe effective, actifs disponibles et résultats du prototype sont inconnus.

## 9. Audio, authenticité culturelle et langues

La diversité camerounaise ne doit pas être réduite à un accent unique. Définir le contexte géographique et social, puis écrire avec des personnes qui le connaissent : français camerounais, langues locales ou anglais selon les personnages, avec sous-titres et localisation, humour et expressions utilisés naturellement.

Commencer par quelques voix réelles sur téléphone, avec permission documentée : prise de son calme, même distance, échantillons variés (dialogue, conversation, émotion), retours de locuteurs. Aucune voix réelle n'a encore été collectée pour le jeu.

Une synthèse vocale conditionnée par un enregistrement de référence (par exemple tester un petit modèle de TTS compatible avec Colab) pourrait être comparée à des prises réelles. Vérifier langues, licence de modèle et de sortie, consentement explicite pour l'entraînement/clonage, qualité et prononciation avant d'envisager LoRA ou fine-tuning. Pré-rendre et valider les dialogues dans les assets ; pas d'appel à un gros modèle à chaque PNJ. Un GPU T4 ne garantit ni la qualité d'un accent ni la possibilité d'entraîner tout modèle.

## 10. Multijoueur : modes séparés, cohérence partagée

Architecture recommandée :

- **Solo hors ligne** : l'instance locale fait autorité. Aucun besoin de serveur ou d'IA en ligne pour jouer le prototype.
- **Coop 2 joueurs sur invitation** (premier objectif réseau, ultérieur) : les joueurs entrent dans une même session ; positions, objets, météo, état de mission et actions visibles synchronisés. Leur mémoire sociale personnelle, objectifs privés et indices peuvent différer.
- Les joueurs qui jouent séparément peuvent avoir des mondes physiquement différents. En revanche, au même endroit de la même session, un objet commun ne peut pas être à deux endroits à la fois. Les divergences sont des informations, états personnels ou règles explicitement définies.
- Autorité serveur pour les actions partagées, commandes validées côté serveur et journalisation. Ne pas faire confiance à une récompense ou un état de mission transmis arbitrairement par le client.
- Connexion sur invitation, reconnexion et restauration d'état, limites de débit, contrôle des messages malformés, interpolation des déplacements, mesure de latence et reconnexion en réseau perturbé. Godot dispose de fonctions réseau, mais leur présence ne sécurise pas le jeu à elle seule.
- Les autres modes compétitifs restent à concevoir. Ne pas lancer de monde persistant massif, matchmaking global, chat vocal ou économie réelle dès le prototype.

Tester avec deux instances, puis un vrai duo sur machines distinctes. Mesurer CPU, mémoire et débit d'un serveur headless. Ne pas réserver ou modifier le VPS actuel avant un test de capacité et une décision du porteur du projet.

## 11. Plan de développement par portes de validation

Chaque étape se termine par une démo ou une preuve. Si le critère échoue, corriger ou pivoter, et non empiler des fonctionnalités.

| Étape | Livrable | Critère avant de poursuivre |
|---|---|---|
| 0 — Conception et audit | Boucle centrale, contraintes mesurées, version du moteur retenue, dépôt inspecté s'il existe | Périmètre cohérent, matériel connu, décisions enregistrées |
| 1 — Déplacement + graybox | Une rue rudimentaire sans promesse visuelle, caméra, interaction, 3–5 personnages maximum | Jouable et stable ; les commandes, collisions et interactions fonctionnent |
| 2 — Mission à mémoire | Une mission avec deux états de promesse, sauvegarde, météo simple, alternatives | Deux historiques donnent des réponses différentes et compréhensibles ; aucune impasse injustifiée |
| 3 — Rue réaliste, vitrine | Audit de sources, géométrie/architecture d'une petite rue, assets PBR, ambiance locale, capture comparative | Un connaisseur du lieu y reconnaît les références ; comparaison et profilage documentés |
| 4 — Petite vertical slice | 10 à 15 min jouables et soignées, plusieurs solutions, quelques voix, menu et sauvegarde | Retours humains sur plaisir, lisibilité, immersion et revisite ; bugs bloquants corrigés |
| 5 — Coop ciblée | Deux joueurs, indices distincts, état partagé, reprise après perte de réseau | Tests de cohérence et vrais essais entre deux machines, capacité serveur mesurée |
| 6 — Extension | Autres quartiers, missions et systèmes à partir des outils et contrats existants | Ajouter du contenu sans modifier les contrats fondamentaux pour chaque nouvelle rue |

La durée réelle des étapes dépend des résultats. Ne pas lancer les six étapes simultanément ni investir lourdement dans la photogrammétrie, les voix ou le réseau avant d'avoir une mécanique qui plaît.

## 12. Tests et définition du travail terminé

- Unitaires : horloge, transitions météo, confiance, condition de mission, mémoire limitée, sérialisation et chargement, migrations.
- Scénarios : deux historiques de promesse → deux réactions, même météo et carte ; les deux routes atteignent le dénouement ; répétabilité avec un seed enregistré ; absence de solution bloquante.
- Intégration : déclencher la pluie affecte le monde et la mission par contrat, pas par référence directe fragile. Recharger restaure le même état et les mêmes connaissances ; un NPC indisponible entraîne une alternative explicite.
- Réseau (plus tard) : deux clients, règle de partage, action invalide refusée, déconnexion et reconnexion, état commun cohérent et indices personnels préservés, pertes/latence simulées puis vraie connexion.
- Visuels : captures aux angles de référence, cohérence du relief et des proportions, textures/éclairage, transitions LOD, animations, artefacts et comparaison sur les profils graphiques disponibles.
- Testeurs humains : vérifier sans expliquer les règles si la conséquence paraît logique et si l'expérience donne envie de continuer. Ne pas utiliser uniquement des tests d'IA comme preuve de plaisir.
- QA : indiquer commandes lancées, version du moteur, environnement, résultats, captures disponibles, avertissements et limites. Réserver la mention « testé sur le PC du joueur » au jour où cela a réellement été fait.
- Les scripts peuvent tourner en headless dans Godot pour les tests de logique, par exemple via un script de tests dans le dépôt. L'exécution headless ne valide ni GPU, qualité AAA, FPS ni contrôles en conditions réelles.

## 13. Références de conception et sources techniques

### Inspiration (sans recopier les univers, personnages ni assets)

- [Watch Dogs: Legion — outils de simulation du monde](https://news.ubisoft.com/en-us/article/4po3S9Pwp1YcgBmGPmQxAh/watch-dogs-legion-the-tools-that-built-london) : horaires, interactions et conséquences sociales déjà explorés par un grand studio.
- [Road 96 — conception de trajets variables](https://blog.playstation.com/?p=363598) : variations de parcours, attention à l'ordre narratif et aux rencontres. 
- [Les Rois de la Sape — annonce officielle de Noohkema](https://www.noohkema.com/actualite.php?slug=noohkema-devoile-les-rois-de-la-sape-son-nouveau-jeu-inspire-de-la-culture-congolaise) : un jeu inspiré de la vie urbaine congolaise ; exemple de culture intégrée au gameplay, pas une référence visuelle du Cameroun. Aucun de ces jeux n'a été testé pour ce dossier.
- [CityMapper Cameroon / UN Maps](https://maps.un.org/news/citymapper-externship-un-maps-community-ambassador-and-chapter-initiative-cameroon) : collecte urbaine rapportée à Yaoundé ; couverture et droits à inspecter.

### Documentation de mise en œuvre

- [Godot : organisation des scènes](https://docs.godotengine.org/en/stable/tutorials/best_practices/scene_organization.html) et [organisation du projet](https://docs.godotengine.org/en/stable/tutorials/best_practices/project_organization.html).
- [Godot : exigences matérielles](https://docs.godotengine.org/en/stable/about/system_requirements.html), [optimisation 3D](https://docs.godotengine.org/en/stable/tutorials/performance/optimizing_3d_performance.html), [HLOD](https://docs.godotengine.org/en/stable/tutorials/3d/visibility_ranges.html), [occlusion](https://docs.godotengine.org/en/stable/tutorials/3d/occlusion_culling.html), [MultiMesh](https://docs.godotengine.org/en/stable/tutorials/performance/using_multimesh.html).
- [Godot : multijoueur haut niveau](https://docs.godotengine.org/en/stable/tutorials/networking/high_level_multiplayer.html).
- [OpenStreetMap : copyright et licence](https://www.openstreetmap.org/copyright), [Geofabrik](https://download.geofabrik.de/africa/cameroon.html), [Copernicus Data Space](https://dataspace.copernicus.eu/), [Mapillary : consulter les images](https://help.mapillary.com/hc/en-us/articles/115001662325-Viewing-imagery-on-the-Mapillary-web-app-the-complete-guide).
- [Google Colab : quotas et limites](https://research.google.com/colaboratory/faq.html?hl=fr).

Vérifier les versions et les licences au moment d'implémenter. Les liens sont des pistes de documentation, pas des autorisations générales de copie.

## 14. Priorités et questions encore ouvertes

| Décision | État |
|---|---|
| Cadre camerounais, réalisme, missions, monde dynamique, modularité, ambition haut de gamme | Exigences exprimées |
| Titre Avant la pluie, histoire de la fête, trois piliers, première rue | Concepts proposés pour discussion |
| Yaoundé, Douala ou autre zone ; ville exacte/fictionnelle et époque | À sélectionner |
| Personnage central, identité, ton (aventure, thriller, humour, action), fil narratif | À concevoir |
| Plateforme principale Windows et/ou Android, exigences de distribution | À choisir ; ne pas promettre un portage mobile ni le niveau AAA sur téléphone |
| CPU/RAM/iGPU/OS du PC, GPU de référence pour le profil élevé | À relever pour une prévision de performance |
| Version Godot, renderer et qualité graphique | À vérifier et mesurer |
| Mode coop à deux, autres modes, persistance en ligne | Proposition de première étape réseau ; modes réels à définir |
| Voix, accords des interprètes, budget, taille effective de l'équipe, assets privés | À confirmer ; aucune collecte ou équipe nominative établie |
| Prototype du nouveau jeu | Non construit, non testé actuellement |

### Message de démarrage à coller avec ce fichier dans Antigravity

> Lis intégralement AVANT_LA_PLUIE_DOSSIER_ANTIGRAVITY.md. Je souhaite continuer à réfléchir à ce jeu vidéo camerounais réaliste, innovant, modulaire, maintenable et ambitieux visuellement. Ne suppose pas que ce dossier décrit un jeu déjà terminé. Analyse la faisabilité réelle, challenge les propositions, propose les meilleurs outils pour mon PC sans GPU dédié et l'accès occasionnel à Colab T4. Si tu as accès à mon environnement, inspecte la configuration et un éventuel dépôt sans le modifier avant d'avoir compris le projet. Présente-moi une architecture et une première preuve de gameplay testable, puis propose un chemin vers une rue visuellement haut de gamme. Explique les compromis, les risques, les licences, les tests et les ressources nécessaires. Priorise ce qui donnera une personnalité camerounaise au jeu et conserve le caractère modulaire pour pouvoir évoluer sans repartir de zéro.

---

**Principe final :** viser la qualité maximale sur un périmètre limité, prouver le gameplay et la fidélité visuelle chacun avec ses propres tests, puis agrandir le monde progressivement. Le réalisme et la maintenabilité doivent être des critères de construction vérifiables, pas de simples adjectifs.
