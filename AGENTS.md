# AGENTS.md

## Cursor Cloud specific instructions

This is a **Laravel 13 + Livewire (Volt) + Vite** app — a multi-tenant SaaS for beauty/aesthetic clinic management (UI is in Portuguese). PHP 8.3, Composer, Node 22/npm, and MySQL 8 are already installed in the base environment; the startup update script runs `composer install` and `npm install`. The notes below are the non-obvious things to know when running/developing here.

### Database: use MySQL, not the default SQLite

`.env.example` defaults to `DB_CONNECTION=sqlite`, but the app **does not migrate on SQLite**: migration `2026_07_05_165623_create_commands_and_items_tables` runs `DB::statement('SET FOREIGN_KEY_CHECKS=0;')`, which is MySQL-only. The working local `.env` therefore points at MySQL:

```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=laravel
DB_PASSWORD=laravel
```

MySQL is **not auto-started**. At the start of a session run:

```
sudo service mysql start
```

The `laravel` database + `laravel`/`laravel` user already exist (persisted in the snapshot). If starting from a clean DB, recreate with:

```
sudo mysql -e "CREATE DATABASE IF NOT EXISTS laravel; CREATE USER IF NOT EXISTS 'laravel'@'127.0.0.1' IDENTIFIED BY 'laravel'; GRANT ALL ON laravel.* TO 'laravel'@'127.0.0.1'; FLUSH PRIVILEGES;"
```

Connect with the client over TCP (the socket path differs): `mysql -h127.0.0.1 -ularavel -plaravel laravel`.

### Known pre-existing migration bug (do not "fix" unless asked)

`php artisan migrate` on a fresh DB completes **26 of 31** migrations, then fails. Two migrations both `Schema::create('appointments')` with no guard: `2026_07_05_031321_upgrade_appointments_system_tables` creates it first, then `2026_07_08_013426_create_appointments_table` fails with "table already exists". The `Appointment` model uses the *later* schema (`service_id`/`start_time`/`end_time`/`command_id`/`status`). Because migration stops there, the tables for the **appointments/agenda, schedule blocks, POPs, and anamnesis** features are not created, so those pages can error. The **core** works fully: auth, tenants, customers, products, services, professionals, commands, and financial.

### Running the app (dev)

- One command (server + queue + logs + vite): `composer dev`.
- Individually: `php artisan serve --host=0.0.0.0 --port=8000` and `npm run dev` (Vite, port 5173). The queue worker (`php artisan queue:listen`) and `php artisan pail` (log viewer) are optional.
- `php artisan serve` writes app logs to `storage/logs/laravel.log`; mail uses the `log` driver by default.
- The `verified` middleware is non-blocking here (the `User` model does not implement `MustVerifyEmail`), so registration lands directly on `/dashboard`.

### Tests, lint, build

- Tests: `php artisan test` (or `composer test`). Test infra works, but the suite uses in-memory SQLite (`phpunit.xml`) with `RefreshDatabase`, so every DB-backed test hits the same MySQL-only `SET FOREIGN_KEY_CHECKS` migration bug and errors. `Tests\Feature\ExampleTest` passes **only after** `npm run build` exists (it renders the welcome page via `@vite`, which needs `public/build/manifest.json` when the Vite dev server isn't running).
- Lint: `./vendor/bin/pint` (add `--test` to check without writing). The repo is not currently Pint-clean.
- Build assets: `npm run build` (production bundle + Vite manifest). Not needed when `npm run dev` is running.
