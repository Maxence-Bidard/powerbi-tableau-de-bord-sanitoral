# Tableau de bord Power BI : suivi des projets de Sanitoral

Tableau de bord dynamique pour suivre l'avancement de 104 projets (coûts, délais, livrables) et repérer ceux qui dérapent.

**Outils :** Power BI Desktop · Power Query · DAX · modélisation des données
**Contexte :** projet du parcours Data Analyst d'OpenClassrooms (septembre 2026). Sanitoral est une entreprise fictive.

![Page Portefeuille du tableau de bord](captures/1-portefeuille.png)

---

## Le besoin

La direction de Sanitoral veut savoir quels projets s'écartent de ce qui était prévu, et où agir. Le tableau de bord s'adresse à 3 profils :

| Profil | Ce qu'il décide | Ce qu'il regarde |
|---|---|---|
| Directeur général | Arrêter ou poursuivre un projet | La performance de tout le portefeuille et les alertes |
| Directeur régional | Intervenir auprès des pays de sa région | Les alertes de sa région |
| Directeur pays | Prendre des mesures correctives | Le détail des projets de son pays |

**Règle d'alerte :** une phase est en alerte quand l'écart entre le prévu et le réel dépasse **15 %** sur le coût, la durée ou les livrables.

J'ai formalisé ce besoin dans un **Product Strategy Canvas** (`product-strategy-canvas.docx`) avec des user stories, avant de construire quoi que ce soit.

## Les données

7 feuilles Excel, 104 projets (52 IT et 52 Marketing), 520 phases, de 2018 à 2022.

Les données étaient propres (aucun doublon, aucune valeur manquante), mais mal structurées. Dans **Power Query**, j'ai :
- remis les en-têtes à la bonne ligne (ils commençaient à une ligne différente sur chaque feuille) ;
- harmonisé les noms des clés (`Project ID`, `Proj_ID`, `Project`, `ID`) ;
- supprimé 23 colonnes vides ;
- créé une clé composite `Project ID + Phase` et réuni 4 tables de faits en une seule table `Phases` ;
- corrigé les libellés de pays pour la carte (« Hollande », « Malaysie »…) et les espaces en trop.

Résultat : un modèle en étoile simple, avec une table de faits `Phases` et des dimensions projet, pays et région.

## Les mesures DAX

22 mesures, rangées dans une table `_Mesures` :
- **base** : coût, durée et livrables, prévus et réels ;
- **écarts** : en valeur et en %, plus le vrai dépassement de coût (sans compensation entre phases) ;
- **alertes** : phases en alerte par indicateur, phases et projets en alerte ;
- **sévérité** : un score pour classer les projets qui dérapent le plus.

J'ai vérifié chaque mesure contre des valeurs calculées à part avant de construire les visuels.

## Le rapport (7 pages)

1. **Portefeuille** : indicateurs clés, prévu contre réel, alertes par indicateur, top 10 des projets par sévérité
2. **Géographie** : carte du monde colorée selon le retard, écarts par région et par pays
3. **Analyse par phase** : budget prévu contre coût réel phase par phase (la page de l'axe stratégique)
4. **Analyse des durées** : avance, retard, écarts par phase et par type de projet
5. **Analyse des livrables** : livrables manquants par phase, par région, IT contre Marketing
6. **Détail projet** : la chronologie des phases d'un projet
7. **Mise à jour** : le PSC, le modèle de données et la procédure pour actualiser le rapport

Les filtres (région, pays, type de projet, période) sont synchronisés entre les pages, et chaque visuel a des info-bulles. En bas de chaque page, un message clé résume ce qu'il faut retenir.

### Aperçu

| | |
|---|---|
| ![Vue géographique](captures/2-geographie.png) | ![Analyse par phase](captures/3-analyse-par-phase.png) |
| ![Analyse des durées](captures/4-analyse-des-durees.png) | ![Analyse des livrables](captures/5-analyse-des-livrables.png) |
| ![Détail projet](captures/6-detail-projet.png) | |

## Ce que montrent les données

| Indicateur | Prévu | Réel | Écart |
|---|---|---|---|
| Coût | 56,1 M$ | 60,2 M$ | **+7,3 %** |
| Durée | 52 722 jours | 45 641 jours | **−13,4 %** |
| Livrables | 8 735 | 7 819 | **−10,5 %** |

Sanitoral livre **moins, plus vite et plus cher** que prévu. Le problème vient de la planification, pas de l'exécution : 466 phases sur 520 sont en alerte.

- **Coûts** : la région Europe centrale et orientale, Moyen-Orient et Afrique porte 274 phases sur 520 et dérive de +9,1 %. L'Asie-Pacifique est la seule région sous son budget (−10,6 %).
- **Durées** : elles ne dérapent pas, elles sont mal estimées. 233 phases finissent en avance et 159 en retard : seules 128 phases sur 520 respectent leur durée prévue, à 15 % près.
- **Livrables** : 378 phases sur 520 livrent moins que prévu (taux de livraison de 89,5 %), surtout sur les projets IT (−12,9 % contre −6,9 % pour le Marketing).

### Axe stratégique proposé

Sur les projets IT, le budget est mal réparti entre deux phases :
- la phase **Testing** dépasse son budget de **+401 %** (sur les 52 projets IT, sans exception) ;
- la phase **Deployment** consomme **40 % de moins** que prévu (46 projets sur 52).

**Recommandation : rééquilibrer la grille budgétaire IT entre le Testing et le Deployment.** À budget global constant, cela ne coûte rien et rend le pilotage fiable.

## Contenu du dépôt

| Fichier | Description |
|---|---|
| `tableau-de-bord-sanitoral.pbix` | Le tableau de bord (à ouvrir avec Power BI Desktop, gratuit) |
| `product-strategy-canvas.docx` | Le Product Strategy Canvas et les user stories |
| `donnees/` | Les données sources et leur dictionnaire |
| `captures/` | Les captures des pages du rapport |
