# NexaTech Industries - Dashboard RH Power BI

## Description

Tableau de bord RH interactif et professionnel realise avec **Power BI Desktop** pour l'entreprise fictive **NexaTech Industries**, une societe technologique comptant 350 employes repartis sur 6 departements.

Ce projet couvre l'integralite du processus de Business Intelligence : importation des donnees, nettoyage avec Power Query, modelisation relationnelle, calculs DAX, et visualisation interactive.

![Dashboard Overview](docs/dashboard_reference.png)

---

## Fonctionnalites

- **Vue d'ensemble des effectifs** : KPIs principaux, repartition par departement et genre, pyramide des ages, carte geographique
- **Analyse du recrutement** : Performance par canal (LinkedIn, cooptation, cabinets...), evolution temporelle, couts
- **Evaluation des performances** : Notes par departement et annee, taux de promotion, correlation objectifs/notes
- **Suivi des formations & absences** : Budget formation, taux de reussite, absenteisme par type et departement

---

## Donnees

| Table | Lignes | Description |
|-------|--------|-------------|
| Employes | 350 | Informations personnelles, poste, salaire, statut, ville |
| Departements | 6 | Nom, directeur, budget, date de creation |
| Recrutement | 200 | Campagnes de recrutement (2020-2025), canal, cout |
| Performances | 941 | Evaluations annuelles 2022-2024 par employe |
| Absences | 1 605 | Absences 2024 (type, duree, justification) |
| Formations | 623 | Inscriptions formations (duree, cout, resultat) |
| Salaires | 2 264 | Historique salarial 2015-2025 par employe |

---

## Architecture du Modele

Le modele suit un **schema en etoile** avec la table `Employes` au centre :

```
                    Departements
                         |
                         | 1:*
                         |
    Salaires ----*---- Employes ----*---- Performances
                         |
                         |           *---- Absences
                         | 1:*
                         |           *---- Formations
                    Recrutement
```

**Relations creees :**
- Departements[ ID_Departement ] --> Employes[ ID_Departement ]
- Departements[ ID_Departement ] --> Recrutement[ ID_Departement ]
- Employes[ ID_Employe ] --> Performances[ ID_Employe ]
- Employes[ ID_Employe ] --> Absences[ ID_Employe ]
- Employes[ ID_Employe ] --> Formations[ ID_Employe ]
- Employes[ ID_Employe ] --> Salaires[ ID_Employe ]

---

## Pages du Dashboard

| Page | Contenu |
|------|---------|
| **Vue d'ensemble** | KPIs, effectifs par departement, repartition genre, pyramide des ages, carte geographique |
| **Recrutement** | Canaux de recrutement, evolution temporelle, couts, statut des postes |
| **Performances** | Distribution des notes, evolution par annee, matrice departement x annee, promotions |
| **Formations & Absences** | Taux d'absenteisme, budget formation, heures par categorie, taux de reussite |

---

## Mesures DAX cles

```dax
-- KPIs de base
Nb Employes = DISTINCTCOUNT(Employes[ID_Employe])
Nb Employes Actifs = CALCULATE(DISTINCTCOUNT(Employes[ID_Employe]), Employes[Statut] = "Actif")
Taux Retention = DIVIDE([Nb Employes Actifs], [Nb Employes], 0) * 100
Salaire Moyen = AVERAGE(Employes[Salaire_Base_Annuel])
Age Moyen = AVERAGE(Employes[Age])
Anciennete Moyenne = AVERAGE(Employes[Anciennete_Annees])

-- Recrutement
Cout Total Recrutement = SUM(Recrutement[Cout_Recrutement_EUR])
Moyenne Candidatures = AVERAGE(Recrutement[Nombre_Candidatures])

-- Performances
Note Performance Moyenne = AVERAGE(Performances[Note_Globale])

-- Formations & Absences
Taux Absenteisme = 
    VAR TotalJoursAbsences = SUM(Absences[Duree_Jours])
    VAR TotalJoursOuvrables = [Nb Employes Actifs] * 220
    RETURN DIVIDE(TotalJoursAbsences, TotalJoursOuvrables, 0) * 100

Taux Reussite Formations = 
    DIVIDE(CALCULATE(COUNTROWS(Formations), Formations[Resultat] = "Reussi"), COUNTROWS(Formations), 0) * 100

Cout Total Formations = SUM(Formations[Cout_EUR])
```

Le fichier complet des mesures DAX est disponible dans : `dax/dax_measures.txt`

---

## Technologies

- **Power BI Desktop** - Visualisation et modelisation
- **DAX** - Langage de calcul pour les mesures
- **Power Query** - Nettoyage et transformation des donnees
- **Excel** - Source de donnees (.xlsx)

---

## Guide d'utilisation

1. **Telechargez** le fichier `data/nexatech_rh_data.xlsx`
2. **Ouvrez Power BI Desktop** et importez les donnees
3. **Suivez le guide** : `docs/guide_powerbi_rh.pdf`
4. **Reproduisez** les etapes : nettoyage, modelisation, DAX, visualisation
5. **Personnalisez** selon vos preferences de design

---

## Structure du Projet

```
nexatech-rh-dashboard/
├── README.md                          # Ce fichier
├── data/
│   └── nexatech_rh_data.xlsx          # Donnees source (7 tables)
├── dax/
│   └── dax_measures.txt               # Mesures DAX exportees
├── docs/
│   ├── guide_powerbi_rh.pdf           # Guide complet (21 pages)
│   └── dashboard_reference.png        # Image de reference du dashboard
└── .gitignore
```

---

## Auteur

Projet pedagogique pour l'apprentissage de Power BI et la Business Intelligence.

Date de creation : Avril 2025

---

## Licence

Ce projet est sous licence MIT. Libre d'utilisation pour apprentissage et portfolio.
