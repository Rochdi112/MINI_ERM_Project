# Mini-ERP technique — MIF Maroc

Application web Django pour la gestion des interventions techniques de MIF Maroc :
clients, techniciens, matériels, planification et rapports PDF.

Une version plus légère et monolithique du même domaine métier que
[PFE_ERP_BackEnd_MIF_Maroc](https://github.com/Rochdi112/PFE_ERP_BackEnd_MIF_Maroc),
construite avec le rendu côté serveur plutôt qu'une API et un frontend séparés.

---

## Modules

| Application Django | Rôle |
| --- | --- |
| `app_clients` | Clients, sites et coordonnées |
| `app_techniciens` | Techniciens, compétences et disponibilité |
| `app_materiels` | Parc matériel et historique de maintenance |
| `app_interventions` | Interventions correctives et préventives, planification |
| `app_rapports` | Génération de rapports PDF |

## Stack

- **Django 5** et PostgreSQL (`psycopg2`, `dj-database-url`)
- **Tailwind CSS** pour les styles, **HTMX** et **Alpine.js** pour l'interactivité sans
  framework frontend
- **WeasyPrint** pour les rapports PDF
- **Gunicorn** pour le service, `Procfile` pour le déploiement
- Intégration continue via GitHub Actions (`.github/workflows/django.yml`)

L'approche HTMX évite une application monopage : les pages sont rendues par Django et
seules les parties qui changent sont remplacées.

## Lancer le projet

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

cp .env.example .env          # renseigner DATABASE_URL et SECRET_KEY
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

L'application est alors sur `http://localhost:8000`, l'administration sur `/admin`.

Pour les styles :

```bash
npm install
npx tailwindcss -i ./static/src/input.css -o ./static/dist/output.css --watch
```

## Rapports

Les rapports d'intervention sont rendus en HTML puis convertis en PDF par WeasyPrint.
Sous Linux, WeasyPrint demande les bibliothèques système `libpango` et `libcairo`.

## Auteur

Sabir Rochdi — Casablanca, Maroc
[linkedin.com/in/sabir-rochdi](https://www.linkedin.com/in/sabir-rochdi/)
