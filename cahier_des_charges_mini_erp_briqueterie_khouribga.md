# Cahier des Charges Fonctionnel et Technique
## Projet : Mini-ERP de Gestion d'une Unité de Production de Briques (Agglos) — Khouribga

---

## 1. Contexte et Objectifs du Projet

### 1.1 Contexte
Une très petite entreprise (TPE) basée à **Khouribga (Maroc)**, spécialisée dans la fabrication de briques / agglos en béton (10, 15, 20), souhaite digitaliser et centraliser la gestion de son activité. 
L'entreprise fonctionne actuellement avec une structure légère :
* **1 machine de production** (presse à agglos).
* **1 ingénieur / responsable technique** chargé de la production.
* **1 assistant(e) administratif(ve)** chargé(e) de la facturation, des ventes et du suivi quotidien.
* **1 gérant / directeur (Super User)**.

### 1.2 Problématique Principale
Le secteur de la briqueterie repose sur des marges unitaires serrées. Sans visibilité précise sur les consommations réelles (matières premières, électricité, gasoil du Clark/chariot élévateur, main d'œuvre et taux de casse), le gérant ne connaît pas avec exactitude son **Coût de Revient Unitaire (combien lui coûte réellement une brique)** ni sa rentabilité nette.

### 1.3 Objectifs du Mini-ERP
1. **Connaître le coût de revient exact** de chaque brique produite (à l'unité et par lot).
2. **Suivre le cycle complet** : Matières premières $\rightarrow$ Production $\rightarrow$ Stock fini $\rightarrow$ Vente / Livraison $\rightarrow$ Facturation.
3. **Maîtriser les charges variables** : Électricité (consommation machine) et Gasoil (Clark / chariot élévateur).
4. **Réduire et tracer les pertes** (Casse / Rebut lors du moulage ou de la manutention).
5. **Sécuriser l'accès aux données** grâce à 3 niveaux de permissions stricts.

---

## 2. Profils Utilisateurs et Matrice des Rôles (RBAC)

Le système repose sur **3 rôles distincts** adaptés à la taille de l'entreprise :

| Module / Action | Super User (Directeur) | Ingénieur (Production) | Assistant(e) (Admin/Ventes) |
| :--- | :---: | :---: | :---: |
| **Tableau de bord financier & Marges** | Lecture / Export | Accès refusé | Accès refusé |
| **Calcul du Coût de Revient Unitaire** | Accès complet | Accès refusé | Accès refusé |
| **Saisie Production & Consommation Matières** | Lecture / Validation | Création / Modification | Lecture seule |
| **Saisie de la Casse (Rebut)** | Lecture / Validation | Création / Modification | Lecture seule |
| **Gestion du Stock (Matières & Produits finis)** | Accès complet | Lecture (Matières) | Lecture / Sorties Ventes |
| **Suivi Gasoil (Clark) & Électricité** | Accès complet | Lecture / Alerte | Saisie des bons / factures |
| **Clients, Devis, BL et Factures** | Accès complet | Accès refusé | Création / Impression |
| **Ressources Humaines (Pointage & Avances)** | Accès complet | Pointage équipe prod | Saisie / Suivi avances |

---

## 3. Spécifications Fonctionnelles (Modules de l'ERP)

### 3.1 Module 1 : Tableau de Bord & Coût de Revient (Super User)
* **Indicateurs Clés (KPIs) en temps réel :**
  * Coût de revient moyen d'une brique (par type : Agglo 10, 15, 20).
  * Production nette du jour / du mois (hors casse).
  * Chiffre d'affaires et marge nette estimée.
  * Total des dépenses en Électricité et en Gasoil (Clark).
  * Alertes de stock critique (ex. : ciment < 100 sacs).
* **Formule Automatisée du Coût de Revient Unitaire ($C_u$) :**
  $$C_u = \frac{\text{Matières Premières} + \text{Électricité} + \text{Gasoil (Clark)} + \text{Main d'œuvre} + \text{Autres Charges}}{\text{Quantité Produite} - \text{Quantité Cassée (Rebut)}}$$

### 3.2 Module 2 : Production & Matières Premières (Ingénieur)
* **Enregistrement d'une session de production (Journalier / Par Lot) :**
  * Date, type de brique (10, 15, 20, hourdis, etc.).
  * Quantité brute sortie de la machine.
  * Quantité cassée / défectueuse (Casse / Rebut).
  * Quantité nette validée (ajoutée automatiquement au stock des produits finis).
* **Consommation réelle des matières premières (déduite du stock) :**
  * Ciment (en sacs de 50 kg ou tonnes).
  * Sable (en tonnes ou $m^3$).
  * Gravier / Concassé (en tonnes ou $m^3$).
  * Eau & additifs (optionnel / forfaitaire).
* **Rendement :** Comparaison automatique entre la consommation théorique (recette standard) et la consommation réelle saisie par l'ingénieur.

### 3.3 Module 3 : Stock (Matières Premières & Produits Finis)
* **Stock Matières Premières :** Entrées (bons d'achat fournisseurs avec prix unitaire) et sorties automatiques via la production.
* **Stock Produits Finis :** Entrées automatiques via la production validée, et sorties automatiques lors de la validation d'un Bon de Livraison (BL) ou d'une Facture.
* **Valorisation du stock :** Calcul de la valeur financière du stock disponible.
* **Alertes :** Notification visuelle lorsque le stock d'une matière première atteint le seuil minimum.

### 3.4 Module 4 : Énergie, Engins & Charges (Électricité + Gasoil Clark)
* **Suivi Gasoil (Clark / Chariot élévateur) :**
  * Saisie des pleins / bons de gasoil (Date, litres, prix unitaire, montant total, chauffeur, compteur d'heures du Clark).
  * Calcul de la consommation moyenne du Clark par palette ou par journée de travail.
* **Suivi Électricité :**
  * Enregistrement des relevés de compteur (Index début / Index fin) ou saisie des factures mensuelles/périodiques pour imputer le coût électrique à la production de la période.
* **Maintenance simple :** Enregistrement des petits frais d'entretien de la machine unique et du Clark (huile, filtres, pièces).

### 3.5 Module 5 : Ventes & Facturation (Assistant / Super User)
* **Base de données Clients :** Particuliers, entrepreneurs, chantiers, sociétés de BTP à Khouribga et région (Nom, ICE, Téléphone, Adresse).
* **Cycle Commercial complet :**
  * **Devis** (transformable en commande/facture en 1 clic).
  * **Bon de Livraison (BL)** (déduit automatiquement la quantité du stock fini).
  * **Facture** (numérotation automatique, TVA 20% configurable, calcul du Net à payer, suivi du statut : *Payée / Partielle / Impayée*).
* **Impression & Export :** Génération de documents propres prêts à imprimer ou à exporter en PDF.

### 3.6 Module 6 : Ressources Humaines Simplifiées (RH)
* **Fiches employés :** Ingénieur, chauffeur de Clark, ouvriers machine et manutention.
* **Pointage journalier :** Présent / Absent / Demi-journée (important pour le calcul exact du coût journalier de la main d'œuvre).
* **Suivi des paiements :** Salaires mensuels (Ingénieur), rémunération à la journée ou à la tâche (ouvriers), suivi des **Avances** sur salaire.

---

## 4. Spécifications Non-Fonctionnelles & UX/UI

* **Simplicité d'utilisation :** Interface claire, épurée et intuitive (les utilisateurs n'ont pas besoin d'être des experts en informatique).
* **Responsive Design :** Accessible sur ordinateur (bureau de l'assistant/directeur) et sur tablette/smartphone (pour que l'ingénieur puisse saisir la production directement depuis l'atelier).
* **Langue :** Interface bilingue ou configurable (**Français / Arabe** selon la préférence du client, avec support RTL pour l'arabe).
* **Sécurité :** Authentification par identifiant/mot de passe avec séparation stricte des vues selon le rôle.

---

## 5. Feuille de Route & Livrables Attendus

1. **Phase 1 : Présentation & Validation**
   * Présentation du présent cahier des charges.
   * Démonstration d'un prototype interactif (Demo HTML/JS) simulant les 3 rôles, la calculatrice de coût de revient et la facturation.
2. **Phase 2 : Développement du MVP (Minimum Viable Product)**
   * Mise en place de la base de données et des 3 comptes utilisateurs.
   * Déploiement des modules Production, Stock, Gasoil/Électricité, Ventes/Facturation et RH.
3. **Phase 3 : Formation & Mise en service à Khouribga**
   * Paramétrage des recettes initiales (quantité de ciment/sable par moule).
   * Formation rapide du gérant, de l'ingénieur et de l'assistant(e).