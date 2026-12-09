# RouteVelo V48

Planificateur d’itinéraires **Vélo de route** et **Course à pied** : choix de l’activité sur l’écran d’accueil, boucles, itinéraires A→B / aller-retour, points manuels et export GPX.

## V48 — Interface sombre sobre et fond de carte fiabilisé

### Fond de carte

- Les tuiles sont demandées à l’adresse officielle `https://tile.openstreetmap.org/{z}/{x}/{y}.png`, sans les sous-domaines `a`/`b`/`c` que les versions précédentes utilisaient et qu’OpenStreetMap demande de ne plus employer.
- L’en-tête `Referer` est envoyé explicitement avec chaque tuile (balise `<meta name="referrer">` et option `referrerPolicy` de Leaflet). OpenStreetMap refuse les demandes sans `Referer` : la carte reste alors vide ou affiche « Access blocked ».
- **Secours automatique** : si OpenStreetMap répond par un refus (403, 418, 429) ou reste injoignable, la carte principale et la mini-carte basculent sur le Plan IGN de la Géoplateforme (sans clé, détaillé surtout en France). La bascule est signalée dans la console du navigateur et l’attribution affichée change.
- Ouvrir `index.html` par double-clic (`file://`) n’envoie aucun `Referer` et ne permet pas d’appeler les API : toujours passer par `start.bat` / `start.sh` ou l’adresse Render.

### Interface

Couche visuelle uniquement, à la fin de la feuille de style d’`index.html` (bloc `V48`). Le calcul des itinéraires et la structure HTML ne changent pas.

- Thème unique **noir et gris**, quel que soit le réglage clair/sombre du système : fond noir, panneaux gris anthracite, filets fins, boutons principaux gris clair.
- Plus de dégradés, de halos ni de couleur d’accent. Seuls restent en couleur les éléments qui portent une information : tracé et types de voie, pentes fortes, états (ok, avertissement, erreur), points d’eau.
- Menu, carte et résumé sont des panneaux détachés à coins arrondis. Les commandes posées sur la carte ont un léger voile sombre.
- La couleur de la barre du navigateur (`theme-color`) est neutre pour les deux activités.
- Page de connexion assortie.
- Correctif mobile : le bouton « Annuler le point » ne recouvre plus le panneau « Filtres » à l’ouverture.

La palette se règle par les variables du bloc `V48` (`--bg`, `--panel`, `--tile`, `--text`, `--muted`, `--accent`, rayons `--r-*`).

### Vérifications V48

Dans Chrome, avec des réponses cartographiques simulées : accueil, vélo, course à pied, plan nutritionnel et connexion, sur écran large et sur téléphone, sans erreur dans la console. Trois cas testés pour le fond de carte : OpenStreetMap disponible (toutes les tuiles partent vers `tile.openstreetmap.org` avec un `Referer`), OpenStreetMap qui refuse (403) et OpenStreetMap injoignable (bascule sur le Plan IGN dans les deux cas). Les vrais serveurs de tuiles, Safari et Firefox n’ont pas pu être testés depuis l’environnement de développement, et la suite `tests/` n’a pas été relancée.

## V46 — Course à pied et numérotation

- **D+ et D−**, profil d’élévation interactif et mini-carte synchronisée disponibles aussi en course à pied.
- **Types de voie** : routes, chemins, sentiers / voies piétonnes, pistes cyclables, escaliers et voies non renseignées. Répartition en pourcentage de la distance et couleurs correspondantes sur la carte.
- **Évitement** : activer les boutons souhaités avant de calculer. Une modification des exclusions efface le résultat précédent ; relancer ensuite le calcul A→B ou les boucles. Les exclusions restent mémorisées pendant la session.
- Les parcours et leurs variantes sont contrôlés via le profil piéton. Si une voie exclue est détectée, le calcul recherche jusqu’à trois détours avec les segments concernés exclus. Un résultat encore incompatible, ou dont les voies ne permettent pas de vérifier les exclusions, n’est pas proposé. Un point imposé sur une voie exclue peut rendre le calcul impossible.
- **Points 1 à N** sur chaque parcours, pour les deux activités : changer de variante ne fait plus augmenter le compteur. Après ajout ou suppression, les numéros suivent l’ordre du trajet ; déplacer un point conserve son numéro.

Les catégories représentent les types de voie cartographiés, pas une mesure du revêtement. Une voie piétonne peut être un sentier ou un trottoir. Les données proviennent d’OpenStreetMap via Valhalla. Leur disponibilité conditionne le profil et l’analyse des voies ; les altitudes manquantes ne sont pas remplacées par zéro.

### Vérifications V46

Depuis le dossier de l’application :

```bash
python3 -m unittest discover -s tests -v
node --test tests/test_client.cjs
```

Le lancement de l’application ne nécessite toujours que Python. Node.js est nécessaire uniquement pour exécuter les tests du client.

Validation effectuée : 3 tests serveur et 12 tests client hors ligne, avec réponses cartographiques simulées, ainsi que la syntaxe JavaScript et l’unicité des identifiants HTML. Les services cartographiques réels et le rendu dans un navigateur n’ont pas pu être validés dans cet environnement.

Références techniques : [routage Valhalla](https://valhalla.github.io/valhalla/api/route/api-reference/), [attributs des voies](https://valhalla.github.io/valhalla/api/map-matching/).

## Utilisation locale

- Windows : double-cliquer sur `start.bat`.
- macOS/Linux : lancer `./start.sh`.
- En local, aucun mot de passe n'est demandé tant que la variable `APP_PASSWORD` n'est pas définie.

## V11 : mobile-first

Sur téléphone, la carte occupe tout l'écran. Le bouton **☰ Itinéraire** ouvre les réglages dans un panneau latéral. Le résumé, les filtres et le bouton GPX ont été compactés pour laisser davantage de place à la carte.

## Hébergement gratuit sur Render

1. Créer un dépôt GitHub et y envoyer tous les fichiers de ce dossier.
2. Dans Render, créer un service à partir du dépôt et utiliser le fichier `render.yaml` (Blueprint).
3. Quand Render demande la variable `APP_PASSWORD`, saisir le mot de passe souhaité. Ne pas écrire ce mot de passe dans GitHub.
4. `AUTH_SECRET` est généré automatiquement par Render.
5. Déployer. Le site sera accessible avec l'adresse HTTPS fournie par Render.

Le serveur utilise automatiquement la variable `PORT` fournie par Render et écoute sur `0.0.0.0` en hébergement. En local, il conserve le démarrage automatique sur `127.0.0.1:8080` avec recherche d'un port libre si nécessaire.

## Accès privé

Quand `APP_PASSWORD` est défini, toutes les pages et toutes les API RouteVelo sont protégées. Après connexion, une session signée est conservée dans un cookie `HttpOnly` pendant 30 jours. Le mot de passe n'est pas envoyé dans le HTML de l'application.

## Sources de données

- Routage : Valhalla public / OpenStreetMap.
- Géocodage : Nominatim, avec secours Géoplateforme IGN pour les adresses françaises.
- Points d’eau confirmés : Huwise/OpenDataSoft (données OSM).
- Points d’eau potentiels et cimetières : IGN BD TOPO via le géocodeur Géoplateforme, avec secours OpenStreetMap/Overpass.
- Boulangeries : fusion Huwise/OpenStreetMap + Annuaire des Entreprises / SIRENE.

Les POI sont filtrés à **400 m maximum du tracé réel**. Une fontaine, un lavoir ou un cimetière provenant de la BD TOPO est indiqué comme **eau potentielle à vérifier** : l’application ne prétend pas que cette eau est potable.


## V12 — mobile

- Mode visible simplifié : Départ → arrivée uniquement.
- Les trois propositions d’itinéraire sont affichées simultanément sur mobile.
- Filtres déplacés en haut à droite sur mobile.
- Bouton flottant ↶ pour annuler la dernière modification d’un point.


## V13 mobile
- Les 3 propositions restent dans le panneau de résumé et ne chevauchent plus le GPX.
- Les filtres démarrent repliés.
- Le panneau Itinéraire démarre ouvert sur mobile.
- Le bouton ↶ est placé sous les contrôles + / − de la carte.


## V15
- Départ → arrivée : saisir directement les villes/adresses puis cliquer sur « Calculer 3 itinéraires » ; plus de bouton Placer ni de création de point par clic sur la carte.
- Mode Boucle rétabli.
- Boucle : une seule boucle générée pour la distance cible, sans choix Court/Moyen/Long.


## V16
- Le message de contrôle strict à côté des statistiques a été retiré de l’interface.
- Le contrôle de sécurité des surfaces reste actif en arrière-plan et le GPX reste bloqué si nécessaire.


## V17 - fiabilite des points de ravitaillement

- Boulangeries : fusion Annuaire des Entreprises / SIRENE + OpenStreetMap.
- Eau potable : fusion base nationale Huwise/OpenDataSoft + OpenStreetMap.
- Si une source externe echoue, l autre peut toujours fournir des resultats.
- Le filtre final reste limite a 400 m maximum du trace reel.


## V18 - correction Render des POI

- Remplacement de l'ancienne API Huwise/OpenDataSoft v1 par l'Explore API v2.1 actuelle.
- Eau potable : requêtes géographiques v2.1 le long du tracé, sans clé API.
- Boulangeries : dataset national Huwise `osm-france-shop-craft-office` filtré sur le type `bakery`, avec secours SIRENE/OSM.
- Cimetières : requête Overpass allégée avec `nwr` et ajout d'une troisième instance publique de secours.
- Nouvelles clés de cache pour éviter de réutiliser d'anciens résultats vides.
- Le filtrage final reste strict à 400 m du tracé.


## V19 - couverture continue et fusion réelle des sources

- Correction du filtre à 400 m : la distance est désormais calculée jusqu’aux **segments du tracé**, et non seulement jusqu’à quelques sommets de la ligne.
- Boulangeries : Huwise et SIRENE sont toujours fusionnés. Les codes NAF `10.71C` et `47.24Z` sont interrogés séparément pour éviter qu’un filtre multi-valeurs soit mal interprété.
- Eau : fusion des points potables OSM/Huwise avec les fontaines, points d’eau, sources captées et lavoirs de la BD TOPO.
- Cimetières : IGN BD TOPO devient la source principale ; Overpass n’est plus que le secours.
- Les recherches IGN utilisent des cercles chevauchants tout le long du parcours afin de ne plus laisser de trous entre deux zones de recherche.
- Cache POI versionné à nouveau pour ne pas réutiliser les résultats incomplets des versions précédentes.


## V20 - 3 boucles cliquables avant les POI

- Le mode Boucle génère jusqu’à 3 boucles distinctes autour de la distance cible.
- Les 3 tracés sont affichés simultanément sur la carte avec des repères 1, 2 et 3.
- Cliquer sur un tracé, son repère ou sa carte de choix sélectionne la boucle.
- Eau, cimetières, boulangeries, contrôle du revêtement et dénivelé ne sont chargés qu’après cette sélection.
- Les 3 propositions Départ → arrivée restent inchangées.


## V21 - boucles sans longs aller-retours

- Le générateur de boucles produit davantage de candidats et mesure les portions de route empruntées plusieurs fois.
- Les reprises proches du point de départ/arrivée restent autorisées sur une courte distance.
- Les longs allers-retours au milieu du parcours sont fortement pénalisés et écartés lorsqu’une meilleure boucle existe.
- Les formes de boucle varient entre quadrilatère, pentagone et hexagone afin de favoriser des branches aller/retour différentes.
- Les 3 boucles sont toujours affichées avant le chargement des points d’eau et boulangeries.


## V22 - boucles sans aller-retour au milieu

- Filtre dur des reprises du meme axe hors de la zone depart/arrivee.
- Jusqu a 24 orientations/formes testees pour trouver des boucles propres.
- Les boucles avec plus de 120 m consecutifs ou 200 m cumules de route reprise hors du depart sont rejetees.
- Si moins de 3 boucles propres existent, RouteVelo en affiche moins plutot que de proposer une mauvaise boucle.
- Polygones de 5 a 8 sommets avec formes irregulieres pour mieux separer les branches.


## V24 - génération de boucles rétablie

- Le filtre anti-aller-retour n'empêche plus toute la génération.
- Jusqu'à 12 variantes sont testées au lieu de 24 pour accélérer l'affichage.
- Les boucles sont classées par qualité : excellente, très bonne, puis meilleur secours disponible.
- Les faux positifs sur des routes parallèles sont réduits avec une détection plus précise.
- Les longs aller-retours restent fortement pénalisés, mais l'application affiche toujours les meilleures boucles disponibles.

## V24 — distance des boucles mieux respectée

- La géométrie initiale des boucles est mieux calibrée pour le réseau routier réel.
- Après le premier calcul, RouteVelo compare la distance obtenue à la distance cible.
- Si l’écart dépasse environ 3 %, les points de passage sont automatiquement rapprochés ou éloignés puis la boucle est recalculée une fois.
- La sélection finale privilégie les boucles à environ ±4 % de la distance demandée, tout en conservant l’optimisation anti aller-retour.

## V25 - Performance + nouvelle direction artistique

- Palette rose/violet sobre, sans police externe ni effet visuel lourd.
- Tracés simplifiés uniquement pour l'affichage (le GPX et les calculs gardent la géométrie complète).
- Rendu Leaflet Canvas et animations carte allégées.
- Cache client des POI par itinéraire et rendu progressif par type de POI.
- Cache serveur des géocodages et réponses Valhalla identiques.
- Compression gzip des réponses et revalidation ETag des fichiers statiques.
- Génération de boucles avec arrêt anticipé quand trois bonnes propositions sont déjà disponibles.

## V26 - Profil d'elevation

- suppression du bouton visible de retour en arriere sur la carte ;
- ajout d'un profil d'elevation leger sous le bouton GPX ;
- courbe altitude/distance dessinee en SVG sans bibliotheque graphique supplementaire ;
- affichage des altitudes min/max et de la distance du profil ;
- le profil se met a jour automatiquement quand l'itineraire selectionne change ;
- interface mobile adaptee avec un graphique plus compact.

## V27 - Boucles strictes, points manuels et type de voie

- Les boucles contenant une vraie portion en aller-retour sont rejetées, y compris près du départ au-delà d'une très courte marge technique.
- Le générateur teste davantage d'orientations, mais évite une seconde calibration inutile quand une première boucle contient déjà un aller-retour.
- Après avoir sélectionné un itinéraire, un clic sur la carte ajoute un point de passage à l'endroit logique du trajet et recalcule le tracé.
- Un bouton **↶ Annuler le point** est placé sous les filtres pour revenir sur la dernière modification de point.
- Sous le profil d'élévation, un bloc **Type de route** affiche en pourcentage la part de route, piste cyclable, voie de service et autres types de voie à partir du contrôle Valhalla.

## V28 — retour au point de départ

- En mode **Départ → arrivée**, une case **Retour au point de départ** permet de calculer un parcours complet Départ → Arrivée → Départ.
- L'application cherche **3 propositions complètes** et privilégie un retour différent de l'aller.
- La distance, le temps, le D+/D−, le profil d'élévation, les types de route, les POI et le GPX correspondent au parcours total aller + retour.
- Les points ajoutés sur la carte restent modifiables ; le retour au départ reste implicite lors des recalculs.


## V29 — résumé mobile + suppression des petits décrochements

- Sur mobile, le panneau du bas montre d’abord les 3 propositions puis Distance / Temps / D+ / D−. Il se fait défiler pour accéder au GPX, au profil d’élévation et au type de route.
- Tous les itinéraires passent désormais par un nettoyage géométrique qui détecte les petites excroissances revenant presque au même point et les coupe automatiquement.
- Le nettoyage s’applique aux trajets A → B, A → B → A, aux boucles et aux tracés recalculés après ajout d’un point.
- La fermeture normale d’une vraie boucle n’est pas supprimée.

## V30 — export GPX toujours disponible

- Le bouton GPX est activé dès qu'un itinéraire est réellement affiché.
- Le contrôle strict du revêtement reste exécuté pour l'analyse et le type de route.
- Un segment inconnu, un avertissement de surface ou une indisponibilité temporaire du contrôle ne bloque plus l'export.
- Le GPX conserve le tracé actuellement sélectionné, ainsi que les POI activés.


## V31 : profil interactif et points de passage plus lisibles

- Le profil d’élévation est interactif : glisser la ligne verticale affiche la distance, l’altitude et la pente locale en %.
- Un point rouge synchronisé apparaît sur la carte à l’endroit correspondant du parcours.
- Les points de passage grossissent et affichent un halo rose pendant leur déplacement, puis une courte animation confirme le dépôt.


## V32 : page déroulante + plan nutritionnel

- La carte reste en haut et le résumé superposé ne contient plus que les 3 propositions et Distance / Temps / D+ / D−.
- Sous la carte, la page se déroule normalement vers le GPX, le profil d’élévation et le type de route.
- Ajout d’un plan nutritionnel calculé à partir de la durée et de la distance du parcours sélectionné.
- L’utilisateur choisit ses aliments (bonbons, gels, pâtes de fruit, barres, compotes, banane, boisson énergétique ou aliment personnalisé) et peut modifier les glucides par portion.
- Les objectifs de glucides par heure et d’eau par heure sont réglables et sauvegardés localement dans le navigateur.
- Le plan répartit les prises sur la sortie avec l’heure de passage, le kilomètre, le pourcentage du parcours, les glucides et l’eau.


## V33 — plan nutritionnel en fenêtre
- Le plan nutritionnel n'occupe plus la page : un bouton dédié ouvre une fenêtre.
- Fenêtre centrée sur ordinateur et bottom sheet plein largeur sur mobile.
- Fermeture par X, fond assombri ou touche Échap.
- Bouton de génération optimisé pour le tactile et conservé visible pendant le défilement.
- Réglages, aliments personnalisés, sauvegarde locale et génération du plan sont conservés.


## V34 — carte compacte, mini-carte altitude et interface PC rétractable

- La carte principale est plus courte : les 3 propositions puis Distance / Temps / D+ / D− sont maintenant placées juste sous la carte, sans la recouvrir.
- Le profil d’élévation est affiché à côté d’une mini-carte du tracé sur ordinateur ; le point rouge se déplace simultanément sur la carte principale et la mini-carte.
- Sur mobile, le profil et la mini-carte s’empilent pour garder de gros éléments tactiles et une lecture confortable.
- Le bouton **Plan nutritionnel** est placé directement sous le profil d’élévation.
- Après **Créer mon plan nutrition**, les réglages et la liste des aliments disparaissent : la fenêtre affiche uniquement le plan, avec un bouton **Modifier mes aliments** pour revenir aux réglages.
- Sur ordinateur, un bouton en haut de la carte permet de rétracter ou réafficher le menu de gauche ; le choix est mémorisé dans le navigateur.


## V35 — assistant nutrition avancé
- Plan nutritionnel en 3 étapes : profil, sources de glucides, plan final.
- Profil : poids, taille, intensité, température, transpiration et tolérance digestive.
- Objectifs glucides/h et eau/h calculés automatiquement à partir du trajet et du profil, avec bornes prudentes.
- Le plan indique quand manger, quoi manger, combien de portions, quand boire et combien d’eau.
- Résumé « à emporter » avec quantité d’aliments et volume d’eau.
- Réglages enregistrés localement dans le navigateur.
- Interface optimisée mobile en bottom-sheet.


## V36 : nutrition plus simple

- « Transpiration » et « habitude de manger à vélo » deviennent facultatifs.
- « Je ne sais pas » est la valeur par défaut et déclenche une estimation automatique prudente.
- Les anciennes valeurs par défaut V35 sont migrées vers le mode automatique.
- Le calcul garde la durée, le poids, l'intensité et la température comme repères principaux.


## V37 : repères chiffrés dans le profil nutrition

Les choix qualitatifs du profil nutrition affichent maintenant une échelle compréhensible : intensité en effort /10, transpiration en ml/h, température en °C et habitude d’apport glucidique en g/h. Les options automatiques restent disponibles pour les utilisateurs qui ne connaissent pas ces valeurs.


## V38 : accès Heatmap cycliste

- Nouveau bouton **🔥 Heatmap** placé à droite de **Boucle**.
- Le bouton ouvre la Global Heatmap Strava directement sur la zone actuellement affichée dans RouteVelo.
- Le centre et le niveau de zoom de la carte sont repris automatiquement.
- La vue est configurée pour le vélo et s’ouvre dans un nouvel onglet afin de ne pas perdre l’itinéraire RouteVelo en cours.
- Mise en page du sélecteur adaptée aux trois boutons, y compris sur mobile.
- L’intégration utilise la page officielle Strava plutôt que des tuiles internes non documentées.


## V39 : retrait Heatmap

- Suppression du bouton Heatmap ajoute en V38.
- Retour au selecteur simple **Depart -> arrivee / Boucle**.
- Aucun lien ni code Strava n'est charge par l'application.

## V40 : base POI locale sur le serveur

- Points d’eau, cimetières et boulangeries sont désormais enregistrés dans une base SQLite locale (`routevelo_pois.sqlite3`) au premier passage dans une zone.
- Les itinéraires suivants qui repassent dans la même zone lisent directement la base locale au lieu de rappeler Huwise, SIRENE, IGN ou Overpass.
- Le cache est **spatial** : il profite aussi à un autre itinéraire proche, pas seulement à un tracé strictement identique.
- Fraîcheur : eau/cimetières ~30 jours, boulangeries ~10 jours. Une zone connue mais ancienne est servie immédiatement puis rafraîchie en arrière-plan.
- Si une zone n’a jamais été chargée, RouteVelo effectue encore un premier appel aux sources externes afin d’amorcer la base.
- En cas de panne d’une API, une copie locale déjà disponible est utilisée en secours.
- `POI_DB_PATH` permet de placer la base sur un disque persistant. Sur un hébergement à système de fichiers éphémère, la base peut être recréée après un redéploiement/redémarrage complet.
- Le filtrage final reste strict à **400 m du tracé réel** côté navigateur.



## V41 : accueil PC plein ecran

- Sur ordinateur, la carte et le resume Court/Moyen/Long + Distance/Temps/D+/D- occupent ensemble le premier ecran.
- La section Details du parcours commence juste sous la ligne de flottaison : elle n'apparait plus au bas de la page d'accueil sur PC.
- La hauteur se recalcule automatiquement si le resume change ou si la fenetre est redimensionnee.
- Sur mobile, le comportement reste volontairement deroulant : les details restent accessibles en faisant defiler la page sous la carte et le resume.


## V42 : profil pente, tracé par type de voie et refonte graphique

- Le profil d’élévation colore en rouge les portions dont la pente montante atteint **3,5 % ou plus**.
- Le bloc **Type de route** est affiché avant le plan nutritionnel ; ses couleurs sont maintenant appliquées directement au tracé (route violet, piste cyclable vert, voie de service orange, autre gris).
- Les points de passage numérotés sont projetés visuellement sur la ligne du trajet après chaque calcul/recalcul.
- Les boulangeries ouvrent une mini-fiche enrichie avec état ouvert/fermé lorsque les horaires OSM sont interprétables, horaires du jour, adresse, téléphone/site si disponibles et bouton Google Maps. Les détails manquants sont chargés uniquement au clic puis mis en cache côté serveur.
- Refonte visuelle complète conservant la palette violet/rose : cartes plus nettes, hiérarchie améliorée, champs et boutons modernisés, ombres plus douces, micro-animations et adaptation mobile.


## V42.1 - correction A→B et points manuels

- Les points déplacés sont recalculés à partir de leur vraie position au lieu de relancer le géocodage des anciens champs.
- Un clic sur la carte après sélection d’un trajet ajoute un point de passage visible immédiatement.
- Les points sont recollés au nouveau tracé seulement après un recalcul réussi.
- Un échec de recalcul ne supprime plus l’ancien trajet.
- La recherche A→B retombe sur un trajet simple si la recherche d’alternatives échoue.
- Les détours internes utilisés pour fabriquer des alternatives ne deviennent plus de faux points utilisateur.
- Second hôte Valhalla en secours pour les erreurs réseau temporaires.


## V45 : accueil multisport + corrections générales

- Nouvel écran d’accueil avec deux cartes : **Vélo de route** (violet/rose) ou **Course à pied** (vert/turquoise). Pas de sélecteur de sport en haut des pages. Le bouton **Retour à l’accueil** permet de changer d’activité.
- **Vélo** : profil Valhalla `bicycle`, type `Road`, évitement des mauvaises surfaces et pistes non adaptées. Conservation des 400 m pour les POI, des statistiques D+/D−, du profil d’élévation, du type de route, de la nutrition et de l’export GPX.
- **Course à pied** : profil Valhalla natif `pedestrian`, autorisant les sentiers et chemins forestiers ; choix **Aller-retour** ou **Boucle**, distance et durée, export GPX. Pas de D+/D−, d’assistant nutrition ou de ventilation par type de route.
- **Fiabilité A→B** : recherche d’abord l’itinéraire simple, l’affiche dès qu’il arrive, puis demande d’éventuelles alternatives sans retarder le premier tracé ; les erreurs sont désormais visibles dans la page (y compris sur mobile).
- **Géocodage** : Nominatim avec secours IGN ; l’utilisateur peut aussi définir départ et arrivée en cliquant directement sur la carte sans saisir d’adresse.
- **Points manuels** : chaque nouveau clic ajoute un point à la suite des étapes précédentes, avec un **numéro stable** (#3, #4, #5, #6…). Les étapes ne sont plus insérées près du numéro le plus proche. Sur A→B, la destination reste la dernière étape de calcul, mais conserve son numéro affiché.
- **Recalcul** : utilise les coordonnées déplacées/ajoutées sans re-géocoder les anciens champs. L’export GPX reste disponible lorsque le parcours est affiché.
- Tests : `python3 -m unittest discover -s tests -v`, validation `node --check` du JS, et essais dans Chromium avec des réponses d’API simulées.

Les moteurs externes restent des services publics : leur disponibilité et la qualité réelle des itinéraires ne peuvent pas être garanties hors ligne. Vérifier les chemins, accès privés et interdictions avant de suivre un parcours à pied.
