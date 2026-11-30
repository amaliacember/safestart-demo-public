# SafeStart demo

A clickable prototype made for the course "The Digital Startup" at Thomas More (Belgium), by team DreamTeam. It is a student project, not a real product.

SafeStart is a service idea for CAW (Flemish social work organisations). People leaving a controlling relationship get a stalkerware scan, a clean refurbished phone with new accounts, help moving their data, and an encrypted evidence vault. The organisation pays; the person using it pays nothing.

This demo is built for **professionals** (caseworkers, police, organisations, partners). It is used in video calls to test the idea. It is not meant for survivors and it never asks anyone to sign up.

**Everything in it is made up.** There is no real scan, no real order and no real person. Nothing is stored: the results stay in the participant's own browser session until they copy or download them and close it. There is no database.

## The five modules

| # | Module | Path |
|---|---|---|
| 1 | Caseworker check | `/m/caseworker` |
| 2 | Phone handover and data transfer | `/m/handover` |
| 3 | Evidence vault | `/m/vault` |
| 4 | Organisation side | `/m/organisation` |
| 5 | Phone donor and refurb partner | `/m/donor` |

In a session, a participant opens a module and does a few made-up tasks. The app times each task, counts back clicks and records the outcome. The interviewer asks the questions out loud. At the end the participant copies the results (or downloads them) and closes the session.

## Run it on your computer

You need PHP 8.4 or newer, Composer and Node 22. [Laravel Herd](https://herd.laravel.com) gives you all three.

```bash
composer install
npm install
cp .env.example .env          # Windows PowerShell: copy .env.example .env
php artisan key:generate
npm run build
```

Then either:

- **With Herd:** put the project in your Herd sites folder and open `http://<folder-name>.test`, for example `http://safestart-demo.test`.
- **Without Herd:** run `php artisan serve` and open http://127.0.0.1:8000. Stop it with Ctrl+C.

`.env.example` already has the right local settings: no database, file sessions, debug on.

To work on the look, run `npm run dev` in a second window. When you are done, stop it and run `npm run build` again.

## How it works

It is a normal Laravel app built with the TALL stack (Tailwind, Alpine, Livewire; Laravel on the server). Each screen is a Livewire component: a Blade view with a PHP class behind it. A button click sends a small request, Laravel runs the matching method, and only the changed HTML is swapped in.

Every module class extends `Module` (`app/Livewire/Modules/Module.php`). That base class shows the shared intro, keeps the module's state in the session, and writes times, back clicks and outcomes to a shared `SessionLog`.

```
app/Livewire/StartPage.php        Start page: language and the five modules
app/Livewire/Modules/             Module base class and one class per module
app/Livewire/Results.php          Shared results screen
app/Support/SessionLog.php        Times, back clicks and outcomes per task
config/safestart/                 Made-up data per module (cases, options, prices)
lang/nl/, lang/en/                All text, in Dutch and English
resources/views/                  Blade views, one folder per module
```

All data and text sit in `config/safestart/` and `lang/`, so you can change a scenario without touching PHP logic.

## Data and security

- A run lives only in the participant's Laravel session (encrypted files on the machine running the site). **Close** on the results screen wipes it.
- The only identifier is a session code (letters, digits and dashes). Names are never asked for.
- Strict Content-Security-Policy, no CDN, no analytics, fonts bundled locally.
- Every route is rate limited.

If you ever open the demo to other people through a link, use production settings first: `APP_ENV=production`, `APP_DEBUG=false`, `SESSION_ENCRYPT=true`, `SESSION_SECURE_COOKIE=true`, then run `php artisan demo:preflight`. It lists anything that is still wrong.

## Tests

```bash
php artisan test        # Pest: unit and Livewire feature tests (also run on GitHub)
npm run test:e2e        # Playwright: every module, Dutch and English, phone and desktop width
```

Playwright needs the site running and a browser installed once (`npx playwright install chromium`). By default it uses `http://safestart-demo.test`. With `php artisan serve` running:

```bash
DEMO_URL=http://127.0.0.1:8000 npm run test:e2e                # Git Bash / macOS
$env:DEMO_URL="http://127.0.0.1:8000"; npm run test:e2e        # Windows PowerShell
```

## Limits

- The Dutch text has not been checked by a native speaker yet.
- The stalkerware scan is scripted. It shows what a result could look like, nothing more.
- "Copy results" uses the clipboard API on HTTPS. On plain `http://` it falls back to an older copy method.

## Team

DreamTeam: add your GitHub usernames here.
