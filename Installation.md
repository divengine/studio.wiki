# Installation

Good news first: Studio is a regular Drupal 11 site with its own **installation profile**, so
installing it is mostly "get the code, point it at a database, run the installer". This page walks you through it on
a Linux machine. Coffee recommended, but it shouldn't take long. ☕

```mermaid
flowchart LR
    A[1. Check<br/>requirements] --> B[2. Get the code<br/>+ composer install]
    B --> C[3. Create the<br/>database]
    C --> D[4. Prepare<br/>settings.php]
    D --> E[5. Run the<br/>installer]
    E --> F[6. Point your<br/>web server]
    F --> G((🎉 Log in))
```

## 1. What you need

| Thing | Version | Notes |
|---|---|---|
| PHP | **8.4** | With the usual Drupal extensions: `pdo_pgsql`, `gd`, `xml`, `mbstring`, `curl`, `zip`, `opcache`. |
| PostgreSQL | **16** or newer | The minimum Drupal 11.4 accepts; older servers are refused before anything is installed. Needs the `pg_trgm` extension. |
| Composer | 2.x | To download Drupal core and the libraries. |
| A web server | Caddy, nginx or Apache | Anything that can talk to PHP-FPM. |
| Git | any | To clone the repository, and for [Code Source](Code-Source) to read your code. |
| Outgoing e-mail | a working `sendmail` | For password recovery, account e-mails and update notifications. See [Sending e-mail](#sending-e-mail). |

> 🐘 Why PostgreSQL? It's what Studio is developed and tested on. Drupal itself supports MySQL and
> SQLite too, but stick with PostgreSQL unless you enjoy surprises.

## 2. Get the code

```bash
git clone https://github.com/divengine/studio.git
cd studio
composer install
```

The repository only contains Divengine's own code (the `divengine_*` modules, the theme and the
recipes). `composer install` downloads Drupal core, the contributed modules and everything else
into `web/` and `vendor/`.

Going to draw **UML or BPMN diagrams**? Their engines (PlantUML and bpmn-js) are not part of
Studio and are installed separately, under their own licenses:

```bash
php scripts/install-engines.php
```

The script downloads the exact versions Studio was tested with and refuses any file that doesn't
match its published checksum. Without it everything else works, and the status report tells you
the engines are missing. Details, offline installation and the license notes are in
[docs/engines.md](https://github.com/divengine/studio/blob/main/docs/engines.md).

## 3. Create the database

```bash
sudo -u postgres psql <<'SQL'
CREATE ROLE studio LOGIN PASSWORD 'choose-a-good-one';
CREATE DATABASE studio OWNER studio;
\c studio
CREATE EXTENSION IF NOT EXISTS pg_trgm;
SQL
```

## 4. Prepare `settings.php`

Test evidence (screenshots, logs, videos your testers attach) is stored in Drupal's **private**
file system, so nobody can download it without permission. Tell Drupal where that folder lives
*before* installing:

```bash
cp web/sites/default/default.settings.php web/sites/default/settings.php
mkdir -p private/files
echo "\$settings['file_private_path'] = '../private/files';" >> web/sites/default/settings.php
```

The `private/` folder sits next to `web/`, outside the public web root. Good.

## 5. Run the installer

This is the magic step. It installs Drupal, every Studio module, the Studio theme, the Gin admin
theme, the default configuration (artifact types, lifecycles, trace types, process definitions,
QA settings) and the user roles.

**In the browser:** set up the web server (step 6) and open `https://studio.example.com/core/install.php`.
The **Divengine Studio** distribution is selected automatically. You'll pick the language, enter
the database, choose optional integrations (**MCP integration** is unchecked by default) and
create the administrator account.

**Or from the command line:**

```bash
vendor/bin/drush site:install divengine_studio_installer \
  --db-url=pgsql://studio:choose-a-good-one@localhost/studio \
  --account-name=admin --account-mail=you@example.com \
  --site-name='Divengine Studio'
# add divengine_studio_installer_integrations_form.mcp=1 to include the MCP integration
```

It takes a minute or two. When it finishes, you have a working Studio.

> **Already have a Drupal 11 site?** Apply the *base* recipe on top of it:
>
> ```bash
> vendor/bin/drush recipe $PWD/recipes/divengine_studio_base
> ```
>
> It needs what Drupal's Standard profile provides (the Basic and Full HTML formats and the
> Content editor role). Don't apply `recipes/divengine_studio` to an existing site: that one is
> for new sites only, and Drupal refuses to apply it over a site installed with another Drupal
> release.

## 6. Point your web server at `web/`

The document root is the `web/` folder. Here's a minimal **Caddy** example (the setup we use
day to day):

```caddyfile
:8080 {
    root * /srv/studio/web
    php_fastcgi unix//run/php/php8.4-fpm.sock
    file_server
    encode gzip
}
```

That's enough for a first local try. For a real server, Caddy and nginx don't read Drupal's
`.htaccess` files, so they need a few rules to keep `settings.php`, configuration files and
uploads safe: the [Web server security](https://github.com/divengine/studio#web-server-security)
section of the README has complete examples for Caddy, nginx and Apache.

> 🔒 **After installing, block the installer.** Drupal's security team recommends making
> `/core/install.php` unreachable on every site. With Caddy:
>
> ```caddyfile
> @installer path_regexp (?i)^/+core/+install\.php
> respond @installer 404
> ```
>
> The README has the nginx and Apache versions. Then check that `/core/install.php` answers 404.

If you access the site by IP or a custom host name, add it to the trusted hosts at the end of
`settings.php`:

```php
$settings['trusted_host_patterns'] = ['^localhost$', '^studio\.example\.com$'];
```

## 7. Log in 🎉

Open the site in your browser. You'll land on the login page:

![Login page](images/screens/login.png)

Log in with the admin account you created and you'll see **My work**, your personal starting
point. Next stop: **[A tour of the workspace](A-Tour-of-the-Workspace)**.

## Checking that everything is healthy

Go to **Manage → Reports → Status report** (`/admin/reports/status`). Look for:

- **QA evidence storage: Private file system.** If it says *Not configured*, step 4 was skipped.
- No red errors about the database or file permissions.
- **Diagram engine: PlantUML browser engine** and **Diagram engine: bpmn-js modeler:** a warning means the diagram engines aren't
  installed (see step 2). Fine if you don't use UML or BPMN diagrams.

## Sending e-mail

Studio e-mails people for password recovery, account notifications and, through Drupal's
Update Manager, available updates. Drupal hands each message to PHP, which runs
`/usr/sbin/sendmail`. If the server has no `sendmail`, nothing is sent. **Manage → Reports →
Recent log messages** then fills with *Error sending email*, because the Update Manager tries
again on every cron run.

- **To send e-mail:** install a relay such as `msmtp` with `msmtp-mta` and point it at your mail
  provider's SMTP server on port 587. Many cloud providers block port 25. Keep the SMTP password
  in the relay's configuration file on the server only.
- **Until e-mail works:** clear the addresses under **Manage → Reports → Available updates →
  Settings** so that cron stops trying, and check for security advisories with
  `composer audit`. If someone forgets their password, an administrator can send them a one-time
  login link with `vendor/bin/drush user:login --name=<username>`.

## Optional extras

- **AI assistants:** connect Claude Code and other MCP clients to Studio: reading by default,
  scoped drafting for MCP writers, never approving.
  See [Connecting AI assistants](Connecting-AI-Assistants).
- **Running the test suite:** copy `phpunit.xml.dist` to `phpunit.xml`, set `SIMPLETEST_DB`, then
  `vendor/bin/phpunit -c phpunit.xml web/modules/custom`.

## Updating later

```bash
git pull
composer install
php scripts/install-engines.php            # if you use UML or BPMN diagrams
vendor/bin/drush updatedb -y
vendor/bin/drush recipe $PWD/recipes/divengine_studio_base
vendor/bin/drush recipe $PWD/recipes/divengine_studio_mcp   # if MCP is installed
vendor/bin/drush cache:rebuild
```

Re-applying the base recipe brings in the configuration of new features and keeps what your site
already has. Read the release notes before updating: they list anything that needs attention.

Something went wrong? The [Troubleshooting & FAQ](Troubleshooting-and-FAQ) page collects the
usual suspects.
