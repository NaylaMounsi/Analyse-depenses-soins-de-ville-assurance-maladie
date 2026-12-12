# Analyse des dépenses en soins de ville de l’Assurance Maladie (régime général) 
---
## Contexte
Face à une augmentation des dépenses de santé sans précédent, la question de la maîtrise des dépenses du régime obligatoire est au cœur des préoccupations publiques.
La hausse conjoncturelle et structurelle de la demande de soins a révélé les faiblesses du système de prise en charge et menace sa pérennité. 
Le manque d’informations, de réglementation et de suivi des dépenses de soins de ville comparativement aux dépenses hospitalières justifie un « focus » sur ces dépenses.
Cette analyse vise à explorer les dépenses en soins de ville de l’Assurance Maladie entre 2015 et 2024.

Objectif : 
- quantifier les enjeux financiers des dépenses en soins de ville
- déterminer les principales causes de la hausse des dépenses 
- identifier les principaux leviers de maîtrise des coûts
---

### Périmètre
-	Soins de ville : honoraires des professionnels médicaux et paramédicaux, produits médicaux (médicaments et autres dispositifs médicaux), actes de biologie et indemnités journalières (IJ).  
-	Population étudiée : Régime Général (près de 80 % de la population française)
-	La période couverte : de 2015 à 2024 (années disponibles complètes).

### Source
-	Assurance Maladie – données nationales sur les dépenses d'assurance maladie relatives aux soins de ville - 2010 à 2025 
-	Démographie des professionnels de santé (DREES, RPPS)
- Cartographie annuelle des Affections de Longue Durée (ALD)
-	 Données démographiques et complémentaires : INSEE et rapports de la Cour des Comptes

### Outils
-	Excel : préparation et nettoyage des données
-	Power BI Desktop : conception du tableau de bord interactif

### Compétences Power BI mises en œuvre
- Création de bases de données multi-sources
- Fusion des données nationales annuelles
-	Nettoyage et transformation des données.
-	Approximation des données manquantes
-	Modélisation des données entre dépenses, caractéristiques, informations ALD
-	Création de mesures DAX pour quantifier et analyser les principales évolutions
-	Conception de visualisations interactives avec segmentations 
## Principaux résultats 


![tableau de bord power bi](images/suivi_des_depenses_soins_de_ville.png) 

-	Hausse importante des dépenses entre 2019 et 2021 due aux circonstances exceptionnelles de la crise de la COVID-19 (+11%)
-	Taux de croissance annuel moyen : 4.91% sur l’ensemble de la période

### Explications conjoncturelles
-	Nette accélération des dépenses des différents postes et forte sensibilité des « Indemnités journalières », « Soins infirmiers » et « Médicaments »  (sensibilité au contexte conjoncturel lié  aux dispositifs dérogatoires)
-	Maintien d’une dynamique de croissance post-COVID et difficulté de maitrise des dépenses en soins de ville en 2022 
-	Le recul du nombre de médecins généralistes et un recours accru aux spécialistes qui peut entraîner par effet de volume une hausse des dépenses (quasi linéaire depuis 2015)

### Explications structurelles

 ![tableau de bord power bi](images/explications_structurelles_depenses_soins_ville.png)  

-	Le vieillissement de la population et la hausse des maladies chroniques allongeant la durée et le coût de la prise en charge
-	Une forte augmentation du nombre de bénéficiaires du régime des Affections de Longue Durée (ALD) qui constitue un déterminant majeur des dépenses.
-	La prise en charge médicamenteuse fixée à 100 % pour les bénéficiaires ALD contribue à la hausse constante du poste « Médicaments »
-	La progression des maladies cardiovasculaires et du diabète s’inscrit comme des éléments explicatifs de la hausse des dépenses.
-	Un phénomène récent identifié : Augmentation des cas de cancers aux âges précoces qui allongent la durée et augmentent le coût de la prise en charge.

### Apport décisionnel :
Cette étude peut attirer l’attention des pouvoirs publics sur :  
- la nécessité d'intégrer la volatilité des principaux postes de dépenses identifiés dans la gestion des crises 
- l’impact financier du changement de la structure de l’offre de soins (baisse du nombre de médecins généralistes et recours accru aux spécialistes) sur la dynamique de l’Assurance Maladie 
- le poids croissant des maladies chroniques et des bénéficiaires du régime des ALD soulignant l'intérêt de renforcer les politiques de prévention
- l'intérêt d'un suivi plus fin et d'un pilotage renforcé des dépenses en soins de ville (à l’instar du secteur hospitalier) visant à contenir leur évolution.

### Limites de l’analyse
-	Rupture de tendance dans les dépenses totales entre 2023 et 2024 (sous-estimation des données enregistrées en 2023)
-	Certains postes de dépenses par pathologies ne sont disponibles que jusqu’en 2023 (données Assurance Maladie)
-	En l’absence de données sur l’ONDAM relatif aux soins de ville pour le régime général, celui-ci a été estimé par approximation.
-	Une extension future pourrait inclure une comparaison avec les dépenses hospitalières

## Synthèse écrite
**[Lire ou télécharger la synthèse complète (PDF)](./Synthèse_d'analyse_des_dépenses_en_soins_de_ville.pdf)**
