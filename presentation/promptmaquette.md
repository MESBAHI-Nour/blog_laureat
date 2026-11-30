Design a modern, minimalist, responsive web platform "Blog des Lauréats" for Solicode (coding school, Tangier). UI in French, realistic Moroccan fake data, light and dark mode. This is a UI mockup only.

PURPOSE
Graduates (lauréats) publish articles about their experience and showcase a portfolio. Learners read and filter articles. Trainers track graduates' careers. Recruiters search graduates. The administration validates everything.

STYLE
Deep blue #0338ab, accent #2563eb, white background, rounded cards, Inter font, clear top navbar (logo, Articles, Lauréats, search, dark mode toggle, login).

PAGES
1. Home: hero, search, featured articles, "Lauréats à la une".
2. Articles list: filters (category, level, most viewed, recent/older), cards with cover image, title, 2-line description, author, date, views, reading time, level badge (Débutant, Intermédiaire, Avancé). Reading history.
3. Article detail: cover, readable text, author card, references, related articles, comments.
4. Lauréats directory: filters (graduation year, skills, city, company, status), cards with skills tags and "Vérifié Solicode" badge.
5. Lauréat public profile: two separate tabs, "Articles" and "Portfolio".
6. Auth: login and sign up (role: Lauréat or Recruteur), status "En attente de validation".
7. Lauréat dashboard (sidebar: Mon profil, Mes articles, Mon portfolio):
   - Article form: title, cover image, short description, category (Parcours, Conseils, Expérience, Apprentissage), level, text editor, references. Buttons: "Enregistrer en brouillon" and "Soumettre pour validation".
   - Portfolio form: project name, screenshots, description, technologies, GitHub link, demo link. Button "Soumettre pour validation".
8. Recruteur space: graduate search with filters, portfolios, public CV download.
9. Formateur space: table of graduates (year, company, status, last update).
10. Admin dashboard: validate accounts, approve or reject articles and portfolios, verify Solicode graduates, moderation.

RULES
- Articles are written texts by laureates. Projects only appear in the Portfolio. Never mix them.
- Statuses: Brouillon, En attente, Publié, Refusé.
- Show only public data. No phone numbers or emails; contact only via a "Contacter" request button.
- Short, easy-to-read articles for beginners.