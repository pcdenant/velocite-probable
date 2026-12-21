# Recherche — Monte Carlo pour l'engagement de sprint : « Yesterday's Weather » et outils existants

**Date :** 2026-12-21 (toutes les sources consultées le 2026-12-21)
**Statut :** Brouillon de recherche. Les sources primaires de Yesterday's Weather n'ont pas pu être ouvertes (voir « Limites »).
**Objectif :** Savoir si l'angle (a) engagement dans CE sprint + (b) points ET items + indicateur de stabilité (CV) + (c) capacité réelle + (d) limite WIP via la loi de Little + (e) saisie manuelle est déjà couvert.

Convention : une affirmation sans mention est tirée de la page citée. « non vérifié (secondaire) » = je n'ai pas pu remonter à la source qui possède l'affirmation.

---

## Résumé

1. Angle complet (a)+(b)+(c)+(d)+(e) : **non trouvé dans les sources consultées**. Aucun outil ne coche les cinq.
2. L'hypothèse de départ est **fausse en partie** : « combien dans ce sprint » est le cas d'usage standard de l'école flow (Vacanti/Seele, ProKanban). Mais les outils gratuits trouvés répondent surtout à « quand » ou « combien d'ici une date ».
3. Les plus proches : foresprint (capacité + absences, mais vélocité moyenne, pas de percentiles documentés), AgileSprint.ai (engagement en points, hébergé, pas d'absences), sprint-monte-carlo-sim (points + items, local, mais question « date cible », pas de capacité).
4. (d) WIP par la loi de Little : aucun outil trouvé ne le propose.
5. Vacanti/Seele contredisent frontalement deux choix de PC : rééchantillonner par sprint (ils déconseillent « très fortement ») et utiliser des points (ils les jugent un mauvais prédicteur). À trancher.

---

## 1. Yesterday's Weather

### Ce que la source primaire du Scrum dit
- Le Scrum Guide 2020 **ne mentionne ni « Yesterday's Weather », ni « velocity »**. Il dit : « the more the Developers know about their past performance, their upcoming capacity, and their Definition of Done, the more confident they will be in their Sprint forecasts. » Il ne définit pas comment mesurer la capacité. Source : https://scrumguides.org/scrum-guide.html (consulté 2026-12-21).
- Conséquence : Yesterday's Weather n'est pas du Scrum Guide. C'est une pratique de pattern, pas une règle du framework.

### Origine et définition : non vérifié à la source
Les pages qui possèdent ces affirmations étaient hors liste réseau ou refusées :
- Scrum Inc. (`scruminc.com/yesterdays-weather/`) : hôte bloqué (ENOTFOUND).
- Martin Fowler (`martinfowler.com/bliki/YesterdaysWeather.html`) : hôte bloqué.
- Medium « Yesterday's Weather & Interrupt Buffer » : HTTP 403.
- scrumbook.org (Scrum Patterns Group) : hôte bloqué.

Ce que le moteur de recherche rapporte (extraits de résultats, pages non rouvertes) :
- Scrum Inc. présente le pattern comme servant à déterminer combien de points tirer dans le prochain sprint, avec les points terminés au sprint précédent comme meilleur prédicteur. **Non vérifié (secondaire)**, URL citée : https://www.scruminc.com/yesterdays-weather/
- Fowler écrirait que le terme vient de la communauté Extreme Programming et que la pratique existait avant d'avoir un nom. Le livre *Planning Extreme Programming* (Beck & Fowler, 2000) a un chapitre « Yesterday's Weather ». **Non vérifié (secondaire)**, URL citée : https://www.martinfowler.com/bliki/YesterdaysWeather.html
- Qui l'a nommé : **non établi**. Ne pas écrire « Kent Beck l'a inventé » ni « Sutherland l'a inventé » dans un contenu publié.
- Quelle version Scrum Inc. : **non établi**. Un résultat de recherche indique que Scrum Inc. le classe comme pattern Scrum Inc., pas comme exigence du Scrum Guide (non vérifié).

### Limites déclarées par les sources
- Source primaire : **aucune obtenue**. Je ne peux donc pas dire ce que Scrum Inc. ou Fowler écrivent sur ses limites.
- Blogs (à ne pas citer comme limites officielles) : les fenêtres de moyenne (3 à 5 sprints, 3 à 8 sprints) et les tampons d'interruptions de 10 à 20 % sont des recommandations de tiers, pas du texte source.
- Seule limite documentée côté primaire, indirecte : le Scrum Guide dit qu'il faut connaître la capacité à venir en plus de la performance passée. Yesterday's Weather seul ne couvre donc pas la capacité.

---

## 2. Tableau des outils

Colonnes : Q = question à laquelle l'outil répond. Pts/Items = unité gérée. Cap. = capacité ou absences. WIP = limite WIP suggérée. Prix. Données. Jira.

| Outil (source consultée) | Q | Entrées | Pts / Items | Cap. | WIP | Prix | Données | Jira |
|---|---|---|---|---|---|---|---|---|
| **ActionableAgile** (55 Degrees). Page : https://actionableagile.com/ | Page d'accueil muette sur Monte Carlo. Un extrait de recherche d'un article du site cite « combien d'items d'ici une date » (date fixe) et « quand » (périmètre fixe), non rouvert | Non documenté sur la page | Non documenté | Non documenté | Non documenté | « Try any of our products for free », pas de grille de prix sur la page | Non précisé. Offre SaaS mentionnée | Disponible pour Jira, Azure DevOps et en SaaS. Détail non donné |
| **Lighthouse** (Let People Work). https://github.com/LetPeopleWork/Lighthouse | Prévisions « How Many, When » par Monte Carlo sur le débit historique | Jira, Azure DevOps, CSV, Linear (aperçu) | Items (débit) | Non mentionnée | Suivi du WIP et graphes, pas de limite calculée. Loi de Little non mentionnée | Édition communautaire gratuite avec limites projets/équipes, licence « source available ». Palier payant non décrit | « Runs on your infrastructure », pas d'envoi à un cloud tiers par défaut | Non requis |
| **agile-metrics** (hobsojam). https://github.com/hobsojam/agile-metrics | « Combien d'ici une date » et « quand ». Rééchantillonne le débit avec remise. Niveaux 50/70/85/95 % | Débit saisi à la main (`--history`), CSV, Linear, Jira Cloud | Items | Non mentionnée | Non (vue des items en cours âgés seulement) | MIT | CLI et UI web locales | Optionnel |
| **sprint-monte-carlo-sim** (taunvermeulen). https://github.com/taunvermeulen/sprint-monte-carlo-sim | « L'équipe atteindra-t-elle une cible à une date ? » (pas un engagement de sprint unique) | Historique saisi, collé ou importé, objectif, dates, longueur de sprint, N derniers sprints | **Les deux**, côte à côte (vélocité et flux) | Non mentionnée | Non mentionné | Licence non indiquée sur la page | Dans le navigateur, « No accounts, no server, no tracking », localStorage | Non |
| **AgileSprint.ai** (dhairyachandan7-eng). https://github.com/dhairyachandan7-eng/AgileSprint.ai | « Combien de points s'engager dans le prochain sprint » à 70/80/90 % de confiance | CSV par sprint (points terminés, reportés, dépendances), longueur, taille d'équipe | Points | Partielle : ajuste la vélocité selon durée et nombre de contributeurs. Pas d'absences nommées | Non | Licence non indiquée | Hébergé sur Render, sans état (CSV en mémoire de requête). Local possible | Non (CSV) |
| **foresprint** (swallat). https://github.com/swallat/sprint-forecast | « Combien planifier dans le prochain sprint ». Prévision par vélocité normalisée, moyenne mobile, tendance. Monte Carlo seulement pour une analyse séparée « quand » | Historique, absences par période, jours fériés par pays, tickets Jira ou CSV | Points ou jours-personnes (réglage d'équipe) | **Oui** : membres, FTE, absences, jours fériés | Non | EUPL-1.2, gratuit | Fichiers YAML locaux, sans serveur ni compte | Lecture par token, écriture optionnelle |
| *Complément* : **ricardocunha1/MonteCarloSimulation**. https://github.com/ricardocunha1/MonteCarloSimulation | « Combien de sprints pour atteindre une cible » | Excel ou Azure DevOps (PAT), cible en items ou points | Au choix (pas côte à côte) | « Team Capacity Factor » global (1.0 par défaut). Pas d'absences | Non | Licence non indiquée | Déploiement serveur (PostgreSQL, Helm) ou local | Azure DevOps, pas Jira |
| *Complément* : **monte-carlo-delivery-forecast** (aswinguruswamy). https://github.com/aswinguruswamy/monte-carlo-delivery-forecast | « Quand » N items seront finis. Dates à 50/85/95 % | CSV (export Jira accepté sans édition) | Items (Monte Carlo) et points (méthode vélocité), comparées en back-test | Non | Non | Apache 2.0 | Local ou démo Streamlit publique | Export CSV Jira accepté |

Notes de lecture :
- **Outils payants ou fermés non vérifiés à la source** : Nave, Jira/Atlassian Marketplace (apps Monte Carlo), extensions Azure DevOps, Pacemkr, Troy Magennis (Focused Objective), outil de Paul Grew (`grewski.github.io/SprintPlanning`), calculateurs Panaxeo, Sevawise. Hôtes hors liste réseau. Voir « Limites ».
- **Outil de Paul Grew** : le billet Scrum.org (https://www.scrum.org/resources/blog/stop-guessing-start-forecasting-why-scrum-teams-should-embrace-monte-carlo, auteur Paul Grew, daté 16 octobre 2026) le décrit gratuit, alimenté par le débit historique, en items, capacité non abordée. Sa page propre n'a pas été ouverte. Le billet ne mentionne pas Yesterday's Weather.
- **Comparatif ProKanban** (https://prokanban.org/blog/comparing-flow-metrics-tools-find-the-right-one-for-your-needs, Janée McConnell, 16 janvier 2026) classe Portfolio Forecaster (payant), Pacemkr (payant, SaaS), Lighthouse, FlowViz, Kanbanana, etc. C'est une synthèse tierce : utile pour pointer, pas pour citer comme documentation des outils.
- Ce que disent les billets Scrum.org consultés : « combien dans un sprint » est un cas d'usage reconnu (Julia Wester, 15 janvier 2020, https://www.scrum.org/resources/blog/create-faster-and-more-accurate-forecasts-using-probabilities : « How many can we get done? » en planification de sprint, en items). À l'inverse, Ian Mitchell (17 septembre 2018, https://www.scrum.org/resources/blog/monte-carlo-forecasting-scrum) répond à « quand » sur un backlog de 510 points. Alex Kudinov (23 mars 2019, https://www.scrum.org/resources/blog/metrics-what-happens-vegas-stays-does-it-though) décrit « When » et « How Many » (en jours).

---

## 3. Verdict

### Hypothèse de PC
> « La plupart des outils Monte Carlo existants répondent à "quand" / "combien d'ici une date sur plusieurs sprints", pas à l'engagement d'un seul sprint avec capacité. »

- **Vérifiée pour les outils gratuits de praticiens** : 5 outils sur 8 du tableau répondent à « quand » ou « combien d'ici une date / combien de sprints » (agile-metrics, sprint-monte-carlo-sim, ricardocunha1, aswinguruswamy, Lighthouse en grande partie).
- **Fausse sur le principe** : « combien d'items dans ce sprint » est documenté comme usage standard par la méthode Vacanti/Seele (chapitre 5 de *Flow Metrics for Scrum Teams*) et par ProKanban (Adam Griffiths, 29 juin 2025, https://prokanban.org/blog/sprint-planning-with-kanban). Deux outils du tableau visent explicitement le prochain sprint : AgileSprint.ai et foresprint.
- **Réellement rare dans ce que j'ai trouvé** : l'engagement de sprint **avec capacité en jours-personnes**. Seul foresprint le gère, avec une prévision par moyenne et tendance, pas par rééchantillonnage (percentiles non documentés dans son README).

### Angle (a)+(b)+(c)+(d)+(e)

**Non trouvé dans les sources consultées.** Couverture partielle par critère :

| Critère | Meilleure couverture trouvée | Reste |
|---|---|---|
| (a) engagement du sprint | AgileSprint.ai (points), foresprint, méthode ProKanban/Vacanti (items) | Rien de bout en bout avec percentiles + capacité |
| (b) points ET items côte à côte + stabilité | sprint-monte-carlo-sim (côte à côte, local). Coefficient de variation : non trouvé dans aucun README | CV non trouvé |
| (c) capacité réelle | foresprint (absences, FTE, jours fériés) | Seul outil trouvé |
| (d) WIP par loi de Little | Aucun. Lighthouse suit le WIP sans calculer de limite | Non trouvé |
| (e) saisie manuelle, local | sprint-monte-carlo-sim (navigateur, localStorage), foresprint (fichiers locaux), agile-metrics (saisie `--history`) | Couvert séparément |

Limite du verdict : « non trouvé » signifie non trouvé dans ~8 outils, avec une partie des outils payants et marketplaces inaccessibles. Ça ne prouve pas l'absence.

---

## 4. Sources primaires qui nuancent ou contredisent

Source : Daniel Vacanti et Will Seele, *Flow Metrics for Scrum Teams*, Leanpub, version du 2022-08-10 (©2022). PDF servi par ProKanban : https://prokanban.org/pdfs/flow-metrics-for-scrum-teams-en.pdf (texte lu, consulté 2026-12-21). Les deux auteurs sont les auteurs de la méthode, donc source primaire.

1. **Contre le rééchantillonnage par sprint.** Chapitre 2 : « In Scrum, your first inclination might be to calculate Throughput per Sprint [...] Let us very strongly advise against that and advise very strongly that you measure Throughput in terms of days. » Raison donnée : plus de flexibilité et de granularité pour la simulation. Le débit par sprint se dérive des données journalières.
2. **Volume de données.** Chapitre 5 : minimum de 10 à 12 points, idéalement 20. Avec des jours, deux sprints de deux semaines donnent 28 points de données par sprint. Avec des totaux par sprint, il faudrait 10 à 20 sprints. Conséquence (déduction de ma part, pas du texte) : rééchantillonner 6 à 8 totaux de sprint rend P95 quasi égal au minimum observé. Adam Griffiths (ProKanban) déconseille de dépasser 80 % de confiance avec un petit jeu de données, par exemple cinq sprints.
3. **Contre les points.** Chapitre 5 : « estimated relative complexity is an extremely poor predictor of capacity ». Le chapitre 2 dit que la complexité n'entre pas dans le calcul du WIP. L'approche Monte Carlo y est présentée sans estimation. Les points ne sont donc pas « nuancés », ils sont rejetés.
4. **Capacité et absences.** Le texte dit que l'historique de débit contient déjà vacances et interruptions (« interrupted by holidays and vacations »). Pour un sprint à venir sur une période atypique (fêtes de fin d'année, Thanksgiving), il faut choisir un sous-ensemble d'historique représentatif, pas appliquer un facteur de capacité. Modéliser les jours-personnes explicitement va donc à l'encontre de cette méthode, ou la complète. À trancher.
5. **Hypothèse centrale.** Chapitre 5 : « we are assuming that the future we are modeling roughly looks like the past we have data for ». Même idée que Yesterday's Weather. Les auteurs parlent d'un « dirty little secret » du Monte Carlo et disent que c'est « plus un art qu'une science » de choisir le sous-ensemble d'historique.
6. **Restitution du résultat.** Chapitre 5 : annoncer « 18 » au PO donne l'impression d'une certitude de 100 %, alors que la chance est « more like 6% ». Il faut donner le percentile. Chapitre 6 : la simulation donne un volume (« minimum capacity to plan for »), elle ne choisit pas les items et suppose des items « right-sized ». Ça soutient P50/P85/P95 visibles et un avertissement sur la taille des items.
7. **Loi de Little.** Le livre dit que plus on respecte les hypothèses de la loi de Little, plus l'analyse est fiable (rétrospective). Aucune méthode de « limite WIP dérivée » n'y est donnée dans les passages lus. Dériver une limite WIP de L = λW reste une inférence à valider (non vérifié à la source). ProKanban (Griffiths) rappelle que retirer du travail du sprint rompt l'hypothèse « tout ce qui est démarré est terminé ».

Autres nuances (secondaires, billets Scrum.org, à ne pas présenter comme avis des auteurs de la méthode) :
- Ian Mitchell (2018) : les commentaires relèvent que l'ordre et la tendance sont perdus par le rééchantillonnage, que la méthode suppose un backlog statique et une Definition of Done inchangée, et qu'elle peut donner une fausse précision. Un commentateur la qualifie de « bootstrapping » plutôt que Monte Carlo.
- Alex Kudinov (2019) : « Past performance IS the predictor of future results » et la prévision peine dans un système instable. Argument pour un indicateur de stabilité, mais ce n'est pas un coefficient de variation documenté.
- Le Scrum Guide demande de connaître la performance passée et la capacité à venir (voir section 1). Il ne tranche ni points ni items.

---

## Limites de la recherche (ce que je n'ai pas pu vérifier)

- **Hôtes bloqués** : `scruminc.com`, `martinfowler.com`, `marketplace.atlassian.com`, `55degrees.se`, `grewski.github.io`, `pathways-nb.github.io`, `tools.panaxeo.com`, `scrumbook.org`. Medium (Yesterday's Weather) : 403. Je ne les ai pas contournés.
- **Yesterday's Weather** : définition d'origine, auteur du nom, version Scrum Inc. et limites explicites de la source primaire : **non vérifiés**. Seules des synthèses de moteur de recherche existent. À rouvrir quand `scruminc.com` et `martinfowler.com` seront autorisés, et à vérifier dans *Planning Extreme Programming* (2000).
- **ActionableAgile, Nave, Jira/Azure DevOps marketplaces, Pacemkr, Portfolio Forecaster, Focused Objective** : aucune documentation propre lue sur les questions posées (prix, capacité, WIP, hébergement). Pour ActionableAgile, la phrase « combien d'items d'ici une date / quand » vient d'un extrait de recherche d'un article du site, non rouvert (deux URL d'articles testées en 404). Le tableau ne dit donc rien de certain sur ces outils.
- **Outil Scrum.org (Paul Grew)** : décrit par le billet, page de l'outil non ouverte.
- **READMEs GitHub** : les licences de plusieurs dépôts n'apparaissent pas dans les pages lues (« non indiquée » ne veut pas dire « absente »). Les outils GitHub sont de petits projets personnels, leur code n'a pas été exécuté.
- **Vacanti** : le texte lu est le livre avec Will Seele (2022). *Actionable Agile Metrics for Predictability* et *When Will It Be Done?* n'ont pas été lus.
- **Coefficient de variation et loi de Little pour la limite WIP** : aucune source primaire consultée ne les relie à un outil Monte Carlo. Idée à valider séparément.
- **Magennis** : pas de texte lu (Focused Objective inaccessible).
