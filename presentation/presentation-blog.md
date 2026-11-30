---
marp: true
theme: default
paginate: true
size: 16:9

style: |
  section {
    font-family: Arial, Helvetica, sans-serif;
    background: #ffffff;
    color: #1f2937;
    padding: 55px 75px;
    font-size: 22px;
  }
  section h1 { color: #0338ab; font-size: 40px; font-weight: 700; margin-bottom: 25px; }
  section h2 { color: #2563eb; font-size: 29px; }
  section h3 { color: #374151; font-size: 24px; }
  section p, section li { line-height: 1.4; }
  section strong { color: #1d4ed8; }
  section table { width: 100%; font-size: 19px; border-collapse: collapse; }
  section th { background: #0338ab; color: white; padding: 12px; }
  section td { padding: 10px; border-bottom: 1px solid #dbeafe; }
  section.plan ol { font-size: 27px; line-height: 1.6; }
  section.plan h1 { color: #2563eb; }
  section.lead { text-align: center; justify-content: center; }
  section.lead h1 { font-size: 52px; color: #0338ab; margin-top: 35px; }
  section.lead h3 { color: #64748b; font-size: 27px; }
  section.lead img { max-height: 95px; width: auto; margin: 10px 20px; }
  section.persona { text-align: center; }
  section.persona h1 { margin-bottom: 0; font-size: 34px; }
  section.persona img {
    display: block; max-width: 92%; max-height: 520px;
    width: auto; height: auto; margin: 10px auto; object-fit: contain;
  }
  section small { color: #64748b; font-size: 15px; }
  section img { max-width: 100%; }
---

<!-- _class: lead -->
<!-- _paginate: false -->

![Logo OFPPT](images/logo/ofppt-logo.png) ![Logo SoliCode](images/logo/solicode-logo.png)

# Blog des Lauréats

### Présentation générale du projet

**Apprenant :** DMB101

**Encadrant :** ES-SARRAJ Fouad

**Établissement :** Solicode Tanger

---

<!-- _class: plan -->

# Plan

1. Introduction et contexte
2. Méthodologie et planification
3. Analyse des besoins
4. Conception et réalisation
5. Conclusion

---

# 1. Introduction

Le **Blog des Lauréats** est une plateforme web destinée à valoriser les parcours des lauréats de Solicode et à maintenir le lien avec eux après la formation.


**Objectif principal :** créer un espace numérique qui met en valeur les compétences et les réussites des lauréats.

---

# 2. Contexte du projet

Après le diplôme, le contact entre Solicode et ses lauréats se perd, et leurs informations ne sont plus à jour. Le projet répond à ce besoin de **visibilité** et de **suivi**.

| Acteur | Rôle dans le projet |
|:---|:---|
| **Administrateur** | Valide les comptes et les portfolios, vérifie les lauréats Solicode. |
| **Lauréat** | Publie des articles et présente son portfolio. |
| **Apprenant / Visiteur** | Consulte, recherche et filtre les articles et les profils. |
| **Formateur** | Suit le parcours professionnel des lauréats. |
| **Recruteur** | Recherche et filtre les lauréats selon leurs compétences. |



---

# Diagramme de contexte


![width:850px](diagrammes/diagramme-contexte.png)


---


# 3. Méthodologie de travail

| Approche | Rôle dans le projet |
|:---|:---|
| **Design Thinking** | Comprendre les utilisateurs : empathie, problème, idéation |
| **Scrum** | Organiser le développement en sprints avec un Product Backlog. |

### Démarche adoptée

1. Comprendre les utilisateurs et leurs attentes.
2. Identifier les problèmes rencontrés.
3. Proposer des solutions adaptées.
4. Prioriser les fonctionnalités.
5. Organiser et suivre le développement.

---

# Planification du projet

| Phase | Contenu | Période |
|:---|:---|:---|
| **Sprint 0** | Empathie, problème, idéation, Product Backlog. | 2 semaines|
| **Sprint 1** | [À compléter selon le planning réel.] | [À préciser] |
| **Sprint 2** | [À compléter selon le planning réel.] | [À préciser] |


---

# 4. Empathie : sources

La phase d'empathie consiste à comprendre les attentes, les motivations et les difficultés des utilisateurs.

| Profil | Rôle |
|:---|:---|
| Formateurs | Suivi des lauréats et insertion professionnelle |
| Administration | Fonctionnalités, validation et confidentialité |
| Apprenants | Besoins de lecture et de navigation |

<small>Persona recruteur : hypothèse basée sur l'interview de l'administration. Persona lauréat : aucune interview directe dans les sources, à confirmer.</small>

---

<!-- _class: persona -->

# Persona : l'apprenant / visiteur

![Persona visiteur](images/persona/Persona-visiteur.png)


---

<!-- _class: persona -->

# Persona : le lauréat

![Persona lauréat](images/persona/persona-laureat.png)

---

<!-- _class: persona -->

# Persona : le formateur

![Persona formateur](images/persona/persona-formateur.png)

---

<!-- _class: persona -->

# Persona : l'administrateur

![Persona administrateur](images/persona/persona-admin.png)



---

# Synthèse des besoins par acteur

| Acteur | Besoins principaux |
|:---|:---|
| **Apprenant** | Interface moderne, articles courts, filtres (niveau, vues, date), historique, mode sombre, commentaires, recommandations. |
| **Formateur** | Suivre où travaillent les lauréats, recherche par année, statut et entreprise, retrouver CV et contacts. |
| **Administrateur** | Valider comptes et portfolios, vérifier les lauréats Solicode. |
| **Recruteur** | Annuaire des lauréats avec compétences, filtres, portfolios. |

---

# 5. Définition du problème — méthode

Étape **Define** du Design Thinking, appliquée aux données de l'empathie (interviews + personas) :

1. **Regrouper** les observations par affinité (thèmes communs).
2. **Formuler** un point de vue (POV) centré sur l'utilisateur : *« [Utilisateur] a besoin de [besoin] parce que [constat]. »*
3. **Énoncer** le problème en question **« Comment pourrions-nous… ? »** qui ouvre l'idéation.

| Regroupement (affinité) | Observations issues de l'empathie |
|:---|:---|
| **Lecture & navigation** | Articles courts avec images, filtres (niveau, vues, âge, thème), mode sombre, historique, recommandations, commentaires — *apprenants* |
| **Lien & suivi** | Contact perdu après le diplôme, coordonnées et CV non à jour, recherche par année/statut/entreprise — *formateurs* |
| **Visibilité & fiabilité** | Peu de visibilité auprès des recruteurs, portfolios non vérifiés, données dispersées — *administration* |

---

# 5. Définition du problème — POV & problématique

### Points de vue (POV)

| POV | Besoin | Constat (empathie) |
|:---|:---|:---|
| **L'apprenant** a besoin de… | contenus courts, organisés et filtrables | il peine à trouver des articles clairs adaptés à son niveau |
| **Le lauréat** a besoin de… | un espace simple pour publier son parcours | il perd tout contact avec l'école après le diplôme |
| **Le formateur** a besoin de… | retrouver CV et coordonnées à jour | le suivi des anciens s'arrête à la remise du diplôme |
| **Le recruteur** a besoin de… | un annuaire fiable de profils vérifiés | les données sont dispersées et rarement mises à jour |

---

### Problème & problématique

- **Problème :** après le diplôme, le contact et les informations des lauréats se perdent, tandis que les apprenants manquent d'un accès clair à leurs expériences.
- **Problématique :** **Comment valoriser les parcours des lauréats de Solicode et maintenir le lien avec eux, tout en permettant aux apprenants, aux formateurs et aux recruteurs d'accéder facilement à des informations fiables ?**

---

# 6. Idéation

| Besoin | Solution envisagée |
|:---|:---|
| Partager les expériences | Espace de publication d'articles. |
| Présenter les lauréats | Profils personnalisés avec portfolio. |
| Retrouver les lauréats | Annuaire avec filtres (année, entreprise, compétences). |
| Faciliter la lecture | Articles courts, catégories, niveaux, historique, mode sombre. |
| Fiabiliser les données | Validation des comptes et des portfolios par l'administration. |
| Mettre en relation | Comptes recruteurs avec filtres de recherche. |

**Résultat attendu :** une liste de fonctionnalités à prioriser dans le Product Backlog.

---

# 7. Diagramme de cas d'utilisation

Il représente les interactions entre les acteurs et les fonctionnalités du système.


[Diagramme de cas d'utilisation](diagrammes/diagramdecasusage.mmd)

---

# Architecture fonctionnelle

1. **Espace public :** consultation des articles et des profils.
2. **Espace lauréat :** gestion du profil, du portfolio et des articles.
3. **Espace recruteur :** annuaire et filtres de recherche.
4. **Espace formateur :** suivi du parcours des lauréats.
5. **Espace administration :** validation des comptes et des portfolios, modération.


---



# 8. Stack technique

| Couche | Technologie | Utilisation |
|:---|:---|:---|
| Front-end | Gabarits Blade responsives, HTML5, CSS3/Tailwind, JavaScript. | Interface utilisateur |
| Back-end | Laravel 13 | Logique métier |
| Base de données | MySQL | Stockage des données |
| Outils | Git et GitHub CLI | Développement et collaboration |


---

# 9. Maquettes

Les maquettes permettent de visualiser l'organisation des pages avant leur intégration.

- Définir la structure des interfaces.
- Garantir la cohérence entre les pages.
- Améliorer l'expérience utilisateur.

![Maquette de la plateforme](images/maquette.png)

---

# 10. Réalisation et interfaces


---

# 11. Tests et difficultés


---

# 12. Conclusion

Le **Blog des Lauréats** vise à valoriser les parcours des lauréats de Solicode et à maintenir le lien avec eux.

- Les besoins des apprenants, des formateurs et de l'administration ont été recueillis.
- Une solution adaptée a été conçue et le développement organisé en sprints.



---

<!-- _class: lead -->
<!-- _paginate: false -->

# Merci pour votre attention !

### Avez-vous des questions ?

**Blog des Lauréats : Solicode Tanger**