# SPK: Admissions Decision Support

SPK is a decision support application for ranking applicants to a training program. Staff manage assessment periods, enter applicants manually or import them from Excel, and review how scores and criteria weights produce the final ranking.

## Ranking workflow

1. Configure a period and its core criteria, then record and review participant scores.
2. Apply the Best-Worst Method (BWM) to weight criteria and inspect the consistency ratio.
3. Use Evaluation based on Distance from Average Solution (EDAS) to score applicants and inspect intermediate values.
4. Use Copeland scoring to produce the final ranking. Export results to Excel or test how changes to criteria weights affect rank stability.

The calculation services live in [`app/Services/`](app/Services/). The application uses Laravel, Inertia, React, TypeScript, and MySQL.

## Local development

Install PHP 8.3 or newer, Composer, Node.js, and MySQL. Create an empty local database, copy `.env.example` to `.env`, and set the database connection for that database.

```sh
composer install
npm ci
php artisan key:generate
php artisan migrate
```

Provision an administrator for the local database before signing in. Run `php artisan serve` and `npm run dev` in separate terminals. Run `php artisan test` to exercise the test suite, including the EDAS and sensitivity-analysis tests.
