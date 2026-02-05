# Devoir3
Devoir N° 3
Université : Cartographie des flux administratifs et pédagogiques
________________________________________
1️⃣ Inventaire des applications
Identifier l’existant réel (applications + outils informels).
Application / Outil	Service utilisateur	Fonction principale	Données principales gérées
Application de Scolarité (ex : Apogée)	Administration	Gestion des inscriptions administratives	Étudiants, inscriptions, statuts
Application Finance	Finance	Gestion des paiements et frais de scolarité	Paiements, factures, soldes
Plateforme pédagogique (ex : Moodle)	Pédagogie	Gestion des cours et notes	Cours, notes, enseignants
Système RH	Ressources Humaines	Gestion du personnel	Enseignants, contrats, affectations
Fichiers Excel (locaux)	Tous services	Suivi manuel complémentaire	Listes étudiants, notes, paiements
Documents papier	Administration / Finance	Archivage et validation	Dossiers étudiants, reçus
________________________________________
2️⃣ Cartographie As-Is du SI (fonctionnement actuel)
⚠️ Cartographie de l’existant, sans cible.
Description du schéma (équivalent dessin) :
[Étudiant]
     |
     v
[Administration]
(Application Scolarité)
     |
     |----> Liste étudiants (Excel)
     |
     v
[Finance]
(Application Finance)
     |
     |----> Suivi paiements (Excel)
     |
     v
[Pédagogie]
(Plateforme pédagogique)
     |
     |----> Notes (Excel)
     |
     v
[RH]
(Système RH)
📌 Constat :
•	Les flux sont manuels ou semi-manuels
•	Pas de référentiel unique
•	Utilisation massive d’Excel et de papier
________________________________________
3️⃣ Identification des flux d’information
Flux	Source	Destination	Donnée échangée
Inscription administrative	Étudiant	Application Scolarité	Identité, formation
Liste des étudiants inscrits	Scolarité	Pédagogie	Étudiants actifs
Paiement des frais	Étudiant	Application Finance	Montant, référence
Statut de paiement	Finance	Administration	Étudiant payé / impayé
Notes et résultats	Pédagogie	Administration	Notes finales
________________________________________
4️⃣ Identification des doublons
1.	Données étudiants présentes dans :
o	Application de scolarité
o	Fichiers Excel locaux
2.	Notes des étudiants gérées dans :
o	Plateforme pédagogique
o	Tableaux Excel des enseignants
3.	Paiements enregistrés dans :
o	Application Finance
o	Suivis Excel manuels
📌 Conséquence : perte de fiabilité et ressaisie inutile.
________________________________________
5️⃣ Identification des incohérences
1.	Étudiant inscrit en pédagogie mais absent en finance
👉 Impact : accès aux cours sans paiement validé
2.	Montant de frais différent entre Finance et Excel
👉 Impact : erreurs comptables, litiges
3.	Étudiant actif dans Excel mais radié dans l’application officielle
👉 Impact : erreurs administratives et juridiques
________________________________________
6️⃣ Analyse – Synthèse 
Le système d’information actuel de l’université est fragmenté et peu maîtrisé. Les applications fonctionnent en silos, avec de nombreux échanges manuels et non formalisés. L’utilisation massive d’Excel et de documents papier entraîne des doublons de données et des incohérences entre services. Ces dysfonctionnements génèrent des erreurs, des retards et un manque de fiabilité globale. Une harmonisation du SI est nécessaire afin de fiabiliser les données, fluidifier les échanges entre services et offrir une vision globale et cohérente à la direction.
________________________________________

