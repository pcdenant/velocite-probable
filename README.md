# Vélocité probable

*(nom de travail, provisoire jusqu'au test avec 3 Scrum Masters)*

Un outil gratuit, une page, des données qui restent dans le navigateur. Il répond à une question : **combien peut-on s'engager à livrer dans CE sprint, avec quelle probabilité ?**

Il part des story points que l'équipe utilise déjà, les compare au nombre d'items terminés, et simule 10 000 sprints possibles à partir de l'historique (Monte Carlo). Il montre la marge d'erreur et donne un engagement que le Scrum Master peut défendre.

## État

Spécification écrite, prototype jetable disponible. Prochaine étape : trancher la méthode de calcul, puis test de 48 heures.

## Contenu

- [`SPEC.md`](SPEC.md) : la spécification v1 (saisie, calculs, écran, limites, plan de test).
- [`prototype/`](prototype/) : prototype jetable, un fichier HTML à ouvrir d'un double-clic. Pas du code de production.
- [`recherche/`](recherche/) : deux notes de recherche factuelle, avec la source de chaque affirmation et ce qui n'a pas pu être vérifié.
  - `recherche-monte-carlo-sprint-2026-12-21.md` : Yesterday's Weather et outils de prévision existants.
  - `recherche-douleurs-estimation-planning-2026-12-21.md` : ce que les sources primaires disent de la fiabilité des points, du gaming des métriques et du poids du planning.

Projet de [Collaboration Solved](https://collaborationsolved.com).
