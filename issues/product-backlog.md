# Product Backlog — Blog des Lauréats

**Rôle responsable :** Product Owner (apprenant DMB101)
**Encadrant :** ES-SARRAJ Fouad
**Méthode :** Design Thinking (phase Idéation) → estimation **Story Points** (suite de Fibonacci : 1, 2, 3, 5, 8) → priorisation **MoSCoW**
**Ordre du backlog :** valeur métier décroissante, puis dépendances techniques et risque.

---

## 1. Règles d'estimation et de priorisation

| Règle | Définition |
|:---|:---|
| **Story Point (SP)** | Effort relatif (complexité + travail + risque) sur la suite de Fibonacci : 1, 2, 3, 5, 8. |
| **Must** | Indispensable au MVP : sans elle, la plateforme ne répond pas au problème défini. |
| **Should** | Important mais contournable temporairement ; intégré si la vélocité le permet. |
| **Could** | Ajoute de la valeur mais sans impact sur le MVP. |
| **Won't** | Exclu de la version 1 (à réévaluer en fin de projet). |
| **MVP** | Ensemble des user stories **Must** = version minimale viable. |

---

## 2. Product Backlog ordonné (PBL)

| Ordre | ID | User story | Acteur | MoSCoW | SP | Sprint |
|:--:|:--|:--|:--|:--|--:|:--:|
| 1 | US-01 | En tant qu'apprenant, je veux consulter la liste des articles (image, catégorie, niveau, extrait court) afin de parcourir rapidement les contenus. | Apprenant / Visiteur | **Must** | 3 | S1 |
| 2 | US-02 | En tant qu'apprenant, je veux lire le détail d'un article (contenu, auteur lauréat, vues, date) afin de m'inspirer d'une expérience. | Apprenant / Visiteur | **Must** | 2 | S1 |
| 3 | US-03 | En tant qu'apprenant, je veux filtrer les articles par niveau, thème, nombre de vues et âge/date afin de trouver un contenu adapté à mon niveau. | Apprenant / Visiteur | **Must** | 5 | S1 |
| 4 | US-14 | En tant que visiteur, je veux consulter l'annuaire des lauréats (nom, promotion, compétences, entreprise, portfolio) afin de découvrir les profils. | Visiteur / Recruteur | **Must** | 3 | S1 |
| 5 | US-25 | En tant qu'admin, je veux gérer les catégories (ajouter, renommer, supprimer) afin d'organiser les contenus. | Administrateur | **Must** | 3 | S1 |
| 6 | US-17 | En tant que recruteur, je veux voir le badge « Diplômé vérifié » afin de faire confiance aux profils consultés. | Recruteur | **Must** | 2 | S1 |
| 7 | US-08 | En tant que lauréat, je veux rédiger un article (titre, catégorie, niveau, image, description courte, contenu) afin de partager mon parcours. | Lauréat | **Must** | 8 | S2 |
| 8 | US-09 | En tant que lauréat, je veux publier, dépublier, modifier et supprimer mes articles afin de garder le contrôle de mes contenus. | Lauréat | **Must** | 5 | S2 |
| 9 | US-10 | En tant que lauréat, je veux gérer mon profil (bio, compétences, entreprise, poste, coordonnées) afin que mes informations restent à jour. | Lauréat | **Must** | 5 | S2 |
| 10 | US-11 | En tant que lauréat, je veux présenter mon portfolio (projets, lien, CV) avec statut de validation afin d'être visible auprès des recruteurs. | Lauréat | **Must** | 5 | S2 |
| 11 | US-15 | En tant que recruteur, je veux rechercher et filtrer les lauréats par compétences, année, statut et entreprise afin de cibler des candidats. | Recruteur | **Must** | 5 | S3 |
| 12 | US-24 | En tant qu'admin, je veux modérer les articles (valider, masquer, supprimer, traiter les signalements). | Administrateur | **Must** | 5 | S3 |
| 13 | US-18 | En tant que formateur, je veux filtrer les lauréats par année, statut professionnel et entreprise afin de retrouver un ancien rapidement. | Formateur | **Must** | 3 | S3 |
| 14 | US-19 | En tant que formateur, je veux accéder aux coordonnées, au CV et au poste actuel des lauréats afin de maintenir le lien et suivre l'insertion. | Formateur | **Must** | 3 | S3 |
| 15 | US-22 | En tant qu'admin, je veux valider ou refuser les nouveaux comptes (lauréat, recruteur…) afin de sécuriser la plateforme. | Administrateur | **Must** | 3 | S3 |
| 16 | US-23 | En tant qu'admin, je veux valider les portfolios avant publication afin de garantir la qualité des profils. | Administrateur | **Must** | 3 | S3 |
| 17 | US-26 | En tant qu'admin, je veux vérifier le statut « Diplômé Solicode » des comptes afin de fiabiliser les données. | Administrateur | **Must** | 3 | S3 |
| 18 | US-04 | En tant qu'apprenant, je veux trier les articles (récents, plus vus, plus commentés) afin de lire l'essentiel d'abord. | Apprenant / Visiteur | **Should** | 2 | S4 |
| 19 | US-05 | En tant qu'apprenant, je veux activer le mode sombre afin de lire confortablement. | Apprenant / Visiteur | **Should** | 2 | S4 |
| 20 | US-07 | En tant qu'utilisateur, je veux commenter un article afin d'échanger avec l'auteur et les autres lecteurs. | Visiteur / Apprenant | **Should** | 5 | S4 |
| 21 | US-12 | En tant que lauréat, je veux gérer la confidentialité de mon email, téléphone et portfolio afin de ne diffuser que des données non sensibles. | Lauréat | **Should** | 2 | S4 |
| 22 | US-13 | En tant que lauréat, je veux consulter et répondre aux commentaires reçus afin d'animer mon espace. | Lauréat | **Should** | 3 | S4 |
| 23 | US-16 | En tant que recruteur, je veux créer un compte et consulter un profil/portfolio afin d'évaluer un candidat. | Recruteur | **Should** | 3 | S4 |
| 24 | US-20 | En tant que formateur, je veux un tableau de suivi d'insertion (taux, entreprises, technos du marché) afin d'adapter les formations. | Formateur | **Should** | 5 | Backlog |
| 25 | US-06 | En tant qu'apprenant, je veux consulter mon historique de lecture et des recommandations afin de reprendre et découvrir. | Apprenant | **Could** | 5 | Backlog |
| 26 | US-21 | En tant que formateur, je veux orienter les apprenants vers des lauréats mentors afin de faciliter leur parcours. | Formateur | **Could** | 5 | Backlog |
| 27 | US-27 | En tant qu'utilisateur, je veux une messagerie directe entre lauréat et recruteur afin de faciliter la mise en relation. | Lauréat / Recruteur | **Won't** | 8 | Version 2 |
| 28 | US-28 | En tant qu'utilisateur, je veux des notifications email des réponses et validations afin de rester informé. | Tous | **Won't** | 5 | Version 2 |
| 29 | US-29 | En tant qu'utilisateur, je veux une interface multilingue (FR / AR / EN) afin d'élargir l'accessibilité. | Tous | **Won't** | 8 | Version 2 |

---

## 3. Synthèse MoSCoW et MVP

| Priorité | Nombre d'US | Total SP |
|:---|--:|--:|
| **Must** (MVP) | 17 | **66** |
| **Should** | 7 | 22 |
| **Could** | 2 | 10 |
| **Won't** (exclu v1) | 3 | 21 |
| **Total version 1** (Must + Should + Could) | **26** | **98** |

### 🎯 MVP = 17 user stories Must — 66 Story Points

> **Définition du MVP :** une plateforme où l'apprenant **consulte, lit et filtre les articles** et **consulte l'annuaire des lauréats**, où le lauréat **rédige, publie et gère son profil/portfolio**, où le formateur **retrouve et suit ses anciens lauréats**, où l'administration **valide comptes, portfolios, articles, catégories et diplômes** — le tout avec des profils vérifiés « Diplômé Solicode ».

### Plan de charge par sprint (vélocité cible ≈ 20-25 SP / sprint)

| Sprint | Contenu | SP | Jalon |
|:--|:--|--:|:--|
| **S1** | Consultation des articles + filtres, annuaire, catégories, badge vérifié | **18** | Lecture publique opérationnelle |
| **S2** | Rédaction, publication, profil et portfolio du lauréat | **23** | Publication autonome |
| **S3** | Recherche recruteur, suivi formateur, validations et modération admin | **25** | **MVP livré (66 SP)** |
| **S4** | Tri, mode sombre, commentaires, confidentialité, compte recruteur | **17** | Confort & rétention |
| Backlog | Suivi d'insertion, recommandations, mentorat | 10 | À prioriser en revue de sprint |

**Règle du PO :** tout élément non terminé en fin de sprint redescend en tête du Product Backlog ; les items Won't ne sont réévalués qu'après la revue du MVP.
