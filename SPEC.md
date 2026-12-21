# Vélocité probable : spécification v1

**Statut :** nom de travail, provisoire jusqu'au test des 3 Scrum Masters. Spécification issue d'un échange de cadrage le 21 décembre 2026. Un prototype jetable existe (`prototype/`). Méthode de calcul révisée après ce prototype (section 3).

**Une phrase :** un outil gratuit, une seule page, qui répond à « combien peut-on s'engager à livrer dans CE sprint, avec quelle probabilité ? », en partant des points que l'équipe utilise déjà.

---

## 1. Pourquoi

### Positionnement (deux piliers)

1. « Tout le monde sait que les points sont peu fiables. Personne ne montre à quel point, et il faut quand même planifier. Cet outil montre la marge d'erreur et te donne un engagement que tu peux défendre. »
2. « Garde tes points, utilise-les de façon responsable, sors quand les données te le permettent. »

### Principes de ton

- On aide les équipes, on ne les juge pas. Aucune phrase de l'outil ne dit à l'utilisateur qu'il fait mal.
- Pas « No Estimates » : position pragmatique.
- Le texte de l'outil reste neutre. Le ton plus tranchant appartient au contenu éditorial, pas à l'interface.

### Ce que l'outil ne prétend pas

- Il ne prétend pas battre le jugement de l'équipe. Il rend l'incertitude visible.
- Il ne prétend pas que les items valent mieux que les points. Il montre ce que disent les données de l'équipe.
- « Pile ou face » est un argument de terrain, pas un fait mesuré. Aucune source consultée ne chiffre la précision d'une prévision de sprint en points. Voir `recherche/`.

---

## 2. Ce que le SM saisit

Tout se fait à la main, dans le navigateur. Aucune connexion à Jira, aucun export à fournir.

### Obligatoire

- **Durée du sprint** : 2, 3 ou 4 semaines (5 jours par semaine), ou durée personnalisée.
- **Par sprint passé** : items terminés, points terminés.
- **Historique** : minimum 6 sprints. On garde les 12 plus récents.

Chaque colonne a un guide court : où trouver le chiffre dans Jira (par exemple le rapport de sprint, tickets en *Done*).

### Optionnel

- **Jours-personnes disponibles** par sprint passé (personnes × jours du sprint, moins congés, absences, formations). On peut ne pas s'en souvenir : la colonne reste vide sans bloquer.
- **Calculateur pour le prochain sprint** : nombre de personnes, jours manqués au total.
- **Niveau léger** : 2 chiffres par semaine au lieu d'un par sprint.

### Après la v1

- Import d'un fichier CSV pour un chiffre par jour.

### Sauvegarde

- Les données restent dans le navigateur (stockage local) entre les visites. Mention visible : « vos données restent sur cet appareil ».
- Bouton **Sauvegarder** (export JSON) et bouton **Importer** (sans lui, le fichier ne sert à rien, et il permet de changer d'ordinateur).
- Bouton **Effacer mes données**.
- Après chaque sprint, le SM ajoute une ligne. La capacité qu'il avait calculée avant le sprint s'y préremplit : l'historique de capacité se construit seul.

---

## 3. Ce que l'outil calcule

1. **Chance corrigée** : on classe les sprints de l'historique du plus faible au plus fort. Le k-ième plus faible de n sprints a une chance de 1 − k ÷ (n + 1) d'être atteint au prochain sprint, si l'équipe et le contexte ne changent pas. **Recommandé** : le chiffre le plus élevé qui garde au moins 80 % de chances. **Ambitieux** : même règle à 50 %. On affiche toujours la chance calculée, jamais un niveau fixe. Aucune loi statistique supposée.
   - *Pourquoi pas les 10 000 tirages (décision du 21 décembre 2026, après prototype)* : tirer un sprint au hasard ne ressort que les 6 à 12 chiffres saisis. Le « P85 » annoncé valait environ 75 % réels avec 7 sprints, et P95 est hors de portée avec 12 sprints ou moins (maximum environ 92 %).
2. **Taux par jour-personne** : si la capacité est renseignée sur au moins 6 sprints, le calcul porte sur le taux (items et points par jour-personne), multiplié par la capacité du prochain sprint. Sinon, il porte sur les totaux bruts, et l'écran l'affiche : « Prévision moins précise : capacité non prise en compte. » On ne mélange jamais les deux dans un même calcul.
3. **Limite WIP** par la loi de Little : WIP = débit × temps de cycle. Le temps de cycle cible est un curseur : préréglages 2, 3, 4 semaines, ou personnalisé. Par défaut, la durée du sprint. C'est une relation de moyennes, pas une garantie par item.
4. **Stabilité** : coefficient de variation (écart type ÷ moyenne) calculé séparément pour les points et pour les items. Affiché en mots : stable, variable, instable. **Les seuils sont à calibrer** sur des historiques simulés, puis avec de vraies équipes.
5. **Indicateur anti-gaming** : ratio points par item, sprint après sprint. S'il dérive fortement, l'écran avertit que la prévision en items est moins fiable.
6. **Signal de sortie progressive** : dès 6 sprints, une phrase mesurée compare la stabilité des deux mesures. Items plus stables : « testez une planification en items pendant 1 sprint, en gardant les points en parallèle ». Points plus stables : « gardez-les ». Toujours *tester*, jamais *conclure* : avec 6 à 8 données, l'écart est bruité.

### Règles sur l'historique

- Moins de 6 sprints : l'outil refuse de prévoir et explique pourquoi.
- Guide affiché : viser 10 à 12 sprints. De 6 à 8, l'engagement est le sprint le plus faible, donc un seul mauvais sprint décide. À partir de 9, il ne décide plus seul. Au-delà de 12, l'équipe et le contexte ont souvent changé.
- Sprint à zéro : gardé par défaut. L'outil demande s'il était exceptionnel ; si oui, le SM peut l'exclure (réversible, affiché à l'écran). La chance vaut alors pour un sprint sans ce genre de panne. S'il reste moins de 6 sprints utilisables, l'outil refuse de prévoir.
- Autres valeurs aberrantes (environ trois fois la moyenne) : gardées dans le calcul, surlignées, avec un message demandant de confirmer.
- Durées de sprint mélangées : l'outil demande de n'entrer que les sprints de la durée choisie.
- Pas de catégories de tickets en v1. Les bugs et urgences passés sont déjà dans les données, donc la prévision les inclut. Limite à afficher : si la proportion de travail imprévu va changer, la prévision ne le sait pas.
- Colonne optionnelle « items imprévus » : v2.

---

## 4. L'écran

Un seul écran imprimable, destiné au gestionnaire, au PO et à l'équipe :

1. **Phrase titre** : « Engagement recommandé : 8 items (environ 86 % de chances). » Le chiffre recommandé est le choix par défaut ; le SM peut passer au chiffre ambitieux.
2. **Fourchette** : recommandé et ambitieux, chacun avec sa chance.
3. **Points et items côte à côte**, points en vue par défaut, chacun avec son étiquette de stabilité.
4. **Limite WIP suggérée**, avec le curseur de temps de cycle.
5. **Moyenne et engagement côte à côte**, avec le nombre de sprints passés qui ont atteint chacun. But : montrer la limite de la moyenne que le SM tire déjà de Jira.
6. **Graphique** des sprints passés, dans l'ordre, puis le prochain sprint en pointillé avec le chiffre recommandé.
7. **Que voulez-vous pour les 6 prochains sprints ?** Trois options. *Continuer comme avant* : l'équipe varie toujours autant, donc le chiffre recommandé reste au même niveau. *Devenir plus régulier* : le sprint +1 vise le chiffre recommandé, puis les cibles remontent par marches égales jusqu'à la moyenne actuelle. *Monter de 10 % à chaque sprint* : même départ, puis 10 % de plus à chaque fois, avec un avertissement si la cible dépasse le meilleur sprint passé. Ce sont des cibles, pas des prévisions : aucune chance n'est affichée au-delà du prochain sprint. Les trois options montrent la même mesure (ce que l'équipe pourrait promettre), côte à côte et à la même échelle.
8. **Décider** : l'outil est décisionnel, pas seulement informatif. Chacun (équipe, PO, management) coche ce qu'il s'engage à changer. Deux changements au maximum au total : au-delà, un message rouge s'affiche, sans bloquer. Un résumé copiable montre : aujourd'hui, dans 6 sprints si rien ne change, les cibles sprint par sprint, les promesses, et quoi vérifier dans 3 sprints. L'écran rappelle que le lien entre le changement et la régularité est une hypothèse à vérifier.

Chaque bloc a un lien « Comprendre ce chiffre » qui déroule une explication courte. Ces explications sont masquées à l'impression. Les curseurs (temps de cycle, capacité) servent aussi d'outils d'apprentissage en atelier.

Export : impression du navigateur en PDF ou capture d'écran. Pas de serveur, pas de compte.

Langue : français d'abord. Anglais en v2 si des gens hors Québec le demandent.

---

## 5. Contraintes techniques

- Une page statique. Calcul en JavaScript dans le navigateur. Aucune donnée envoyée à un serveur.
- Gratuit, sans compte. Lead magnet et satellite de contenu de Collaboration Solved.
- Sous-domaine envisagé : à décider après le test.

---

## 6. Limites assumées (à afficher dans l'outil et à citer)

1. **Le sprint comme unité de calcul.** Vacanti et Seele (*Flow Metrics for Scrum Teams*, 2022) déconseillent « très fortement » le débit par sprint et recommandent le journalier, avec 10 à 20 données minimum. Normaliser par jour-personne règle les durées différentes et les absences, mais ne crée pas plus de données : 6 sprints donnent 6 chiffres. L'écran affiche : « Basé sur 6 données. Fourchette moins fine qu'avec des données journalières. »
2. Aucune étude évaluée par des pairs ne compare points et nombre d'items comme prédicteurs de livraison. Le nombre d'items se gamme aussi (découper des histoires) et dépend de la taille des items.
3. Les seuils de stabilité ne sont pas encore calibrés.
4. Le calcul par jour-personne suppose que la production est proportionnelle au nombre de personnes, ce qui est une approximation.
5. La recherche reste partielle : voir la section « Limites » dans chaque fichier de `recherche/`.

---

## 7. Plan

1. **Prototype jetable** : une page HTML qui fait le calcul de chance, la vue points et items, et la stabilité. Sans calculateur de capacité, sans mémoire.
2. **Test de 48 heures** : le créateur d'abord, avec les données de son équipe actuelle ; puis 3 SM de son réseau, avec leurs propres données. Chaque niveau de détail (total par sprint, 2 chiffres par semaine) doit être expliqué clairement à l'écran : c'est un critère du test.
   - **Réussite** : au moins 2 SM sur 3 terminent le remplissage en moins de 10 minutes sans aide, et au moins 1 dit qu'il montrerait l'écran à son PO ou à son équipe.
   - **Limite** : 3 personnes mesurent la friction et la clarté, pas la demande du marché.
3. **Nom définitif** : décidé après le test, avec les mots que les testeurs emploient spontanément.

### Nom de travail

« Vélocité probable » (version anglaise : « Probable Velocity »).

Vérifié le 2026-12-21 : aucun enregistrement trouvé dans les registres publics (RDAP) pour `velociteprobable.com`, `velociteprobable.ca`, `velocite-probable.com` et `probablevelocity.com`. Ce n'est pas une réservation. **Non vérifié :** marques de commerce, comptes de réseaux sociaux.

---

## 8. Hors périmètre v1

Connexion Jira ou autre API, comptes utilisateurs, catégories de tickets, données journalières par CSV, interface anglaise, version payante (équipe, historique partagé, export pour exécutifs).
