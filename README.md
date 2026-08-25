# WordPress Development on NixOS — Reference Guide

A practical reference for running WordPress projects on NixOS using Nix flakes.

---

## 1. Core Concepts

### `configuration.nix` vs Home Manager

| | `configuration.nix` (`/etc/nixos/`) | Home Manager |
|---|---|---|
| Scope | Whole machine (system level) | Your user account only |
| Needs root? | Yes | No |
| Good for | Kernel, drivers, system services, Nix daemon settings, system-wide packages | Dotfiles, per-user CLI tools, shell/editor config |
| Portable across machines? | No — tied to that host | Yes — same config works on NixOS, Ubuntu, macOS |

Enable flakes in `configuration.nix` (system level, since it's a Nix daemon setting):

```nix
nix.settings.experimental-features = [ "nix-command" "flakes" ];
```

Then: `sudo nixos-rebuild switch`

### What a flake is

A flake pins exact versions of all your project's dependencies (including nixpkgs itself) in a `flake.lock` file — like `package-lock.json` or `Cargo.lock`. This makes a dev environment fully reproducible across machines.

**Key rule: flakes only see git-tracked files.** If you create a new file and never `git add` it, Nix will act like it doesn't exist. `flake.nix` must live inside a git repo, at the **root of the project folder** (wherever you'll run `nix develop` from).

---

## 2. Basic Flake Commands

```bash
nix flake --help          # sanity check that flakes are enabled
nix develop                # enter the dev shell defined in flake.nix
nix flake show              # list what outputs a flake provides
nix flake update            # bump all inputs to latest
nix flake lock --update-input nixpkgs   # bump just one input
nix run nixpkgs#hello       # run a package without installing it
nix build .#myPackage       # build an output, result symlinked at ./result
```

---

## 3. WordPress Dev Shell Flake (template)

```nix
{
  description = "WordPress site for [Project Name]";
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    flake-utils.url = "github:numtide/flake-utils";
  };
  outputs = { self, nixpkgs, flake-utils }:
    flake-utils.lib.eachDefaultSystem (system:
      let
        pkgs = import nixpkgs { inherit system; };

        # IMPORTANT: use { enabled, all } and enabled ++ [...] to EXTEND
        # PHP's default extensions, not replace them. Replacing them
        # (withExtensions (exts: with exts.all; [...])) disables core
        # extensions like `filter`, which breaks Composer.
        php = pkgs.php83.withExtensions ({ enabled, all }: enabled ++ (with all; [
          gd
          imagick
          intl
        ]));

        dbDir = "$PWD/.mysql-data";
        sock = "${dbDir}/mysql.sock";

        wp-up = pkgs.writeShellScriptBin "wp-up" ''
          set -e
          if [ ! -d "${dbDir}" ]; then
            echo "Initializing MariaDB data dir..."
            mysql_install_db --datadir=${dbDir} --auth-root-authentication-method=normal
          fi

          if ! mysqladmin -u root --socket=${sock} ping 2>/dev/null; then
            echo "Starting MariaDB..."
            mysqld --datadir=${dbDir} --socket=${sock} --pid-file=${dbDir}/mysqld.pid &
            sleep 2
            mysql -u root --socket=${sock} -e \
              "CREATE DATABASE IF NOT EXISTS project_db; \
               CREATE USER IF NOT EXISTS 'wp'@'localhost' IDENTIFIED BY 'wp'; \
               GRANT ALL ON project_db.* TO 'wp'@'localhost'; \
               FLUSH PRIVILEGES;"
          else
            echo "MariaDB already running."
          fi

          if [ ! -f wp-config.php ]; then
            echo "Creating wp-config.php..."
            wp config create --dbname=project_db --dbuser=wp --dbpass=wp --dbhost="localhost:${sock}"
          fi

          if ! wp core is-installed 2>/dev/null; then
            echo "Installing WordPress (default admin/admin — CHANGE THIS)..."
            wp core install --url=localhost:8000 --title="Project Title" \
              --admin_user=admin --admin_password=admin --admin_email=you@example.com
          fi

          echo "Starting WP server at http://localhost:8000 ..."
          wp server --host=localhost --port=8000
        '';

        wp-down = pkgs.writeShellScriptBin "wp-down" ''
          if [ -f "${dbDir}/mysqld.pid" ]; then
            kill $(cat ${dbDir}/mysqld.pid) && echo "MariaDB stopped."
          else
            echo "No running MariaDB found."
          fi
        '';
      in
      {
        devShells.default = pkgs.mkShell {
          packages = [
            php
            php.packages.composer
            pkgs.wp-cli
            pkgs.mariadb
            pkgs.nodejs_22
            pkgs.nginx
            wp-up
            wp-down
          ];
          shellHook = ''
            echo "WordPress dev shell ready."
            echo "PHP:      $(php --version | head -n1)"
            echo "WP-CLI:   $(wp --version)"
            echo "MariaDB:  $(mysqld --version)"
            echo ""
            echo "Run 'wp-up' to start everything, 'wp-down' to stop MariaDB."
          '';
        };
      }
    );
}
```

**Daily workflow with this flake:**

```bash
cd ~/your-project
nix develop

# First time only — WordPress core files must exist BEFORE wp-up runs,
# since wp-up calls `wp config create` / `wp core install`, which need
# wp-load.php and friends already present:
wp core download                    # latest stable
# wp core download --version=6.7.1  # or pin a specific version

wp-up      # inits DB, creates config, installs WP, starts server
```

On later runs, once core files, `wp-config.php`, and the DB already exist, you can skip straight to `wp-up`.

When done: `Ctrl+C` to stop the server, then `wp-down` to stop MariaDB cleanly. **Always run `wp-down`** — leaving `mysqld` running in the background and closing the terminal causes port/socket conflicts next time (fixed with `pkill mysqld` if it happens).

**Set a real admin password after first install** — the `wp-up` script installs with a throwaway `admin`/`admin` login as a placeholder. Change it immediately:

```bash
wp user update admin --user_pass=YourRealPassword
```

To create additional users (e.g. an editor account instead of using the admin login day-to-day):

```bash
wp user create editorname editor@example.com --role=editor --user_pass=AnotherPassword
```

---

## 4. Getting WordPress Core Files

Nixpkgs doesn't package WordPress core as an installable app (it needs a writable folder structure that doesn't fit Nix's immutable model well). Instead, the flake provides the *tools* (PHP, MariaDB, wp-cli), and **wp-cli fetches WordPress itself**:

```bash
wp core download                    # latest stable
wp core download --version=6.7.1    # pin a specific version
```

---

## 5. `.gitignore` for a WordPress Project

Create with `cat > .gitignore << 'EOF' ... EOF`, or an editor:

```
wp-config.php
wp-content/uploads/
wp-content/cache/
.mysql-data/
*.log
node_modules/
result
```

Decide intentionally whether to commit WP core files (`wp-admin/`, `wp-includes/`, etc.) — committing them means `git clone` gives a fully working site immediately; excluding them means treating WP core as a "dependency" fetched via `wp core download` on each new setup.

---

## 6. Git + SSH Setup (once per device)

```bash
# Install git system-wide via configuration.nix:
# environment.systemPackages = with pkgs; [ git ];
# then: sudo nixos-rebuild switch

git config --global user.name "Your Name"
git config --global user.email "you@example.com"

ssh-keygen -t ed25519 -C "you@example.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub   # paste into GitHub → Settings → SSH and GPG keys

ssh -T git@github.com       # test; type "yes" to trust GitHub's host key
```

**Use SSH remotes, not HTTPS** — GitHub no longer accepts password auth over HTTPS:

```bash
git remote set-url origin git@github.com:username/repo.git
```

**New project checklist:**

```bash
mkdir ~/project-name && cd ~/project-name
pwd                          # confirm you're where you think you are before git init!
git init
git add flake.nix .gitignore
git commit -m "Initial commit"
git branch -M main
git remote add origin git@github.com:username/repo.git
git push -u origin main
```

⚠️ **Always check `pwd` before `git init`.** Running it in the wrong directory (e.g. your home folder `~`) makes git track everything underneath — fix with `rm -rf ~/.git` if it happens (safe: only removes git metadata, not your files).

---

## 7. Accessing the Site

Once `wp-up` (or manual `wp core install` + `wp server`) has run:

- **Frontend:** `http://localhost:8000`
- **Admin/backend:** `http://localhost:8000/wp-admin`

---

## 8. Common Errors & Fixes

| Error | Cause | Fix |
|---|---|---|
| `Call to undefined function ... filter_var()` building Composer | `withExtensions` replaced PHP's default extensions instead of extending them | Use `({ enabled, all }: enabled ++ (with all; [...]))` |
| `mysql_install_db: command not found` etc. | Not inside `nix develop` — those tools only exist in the flake's shell | `cd project && nix develop` first |
| `'wp-config.php' not found` | WordPress isn't installed yet — no DB config exists | Run `wp config create` then `wp core install` |
| Firefox "Unable to connect" on `localhost:8000` | Server never started, or a **leftover `mysqld` process** from a previous manual run is blocking the socket/port | `pkill mysqld`, then re-run `wp-up` |
| `Authentication failed` on `git push` (HTTPS URL) | Remote is set to `https://`, and GitHub rejects password auth | `git remote set-url origin git@github.com:user/repo.git` |
| `qt.qpa.services ... ksshaskpass` warnings | Cosmetic — desktop passphrase prompt helper missing | Harmless if your SSH key has no passphrase; ignore |
| `git add .gitignore` → "pathspec did not match any files" | The file doesn't exist yet — `git add` doesn't create files | Create the file first, then `git add` |

---

## 9. Starting a New Project

Every project gets its own folder, its own flake, its own git repo — completely isolated from other projects (different PHP/Node versions won't conflict):

```bash
mkdir ~/new-project && cd ~/new-project
pwd        # double-check location
git init
```

The right flake depends on the actual stack:
- **WordPress / WooCommerce** → same PHP + MariaDB + wp-cli flake as above
- **Headless/Node storefront** (Next.js, Remix, etc.) → Node-only flake, no PHP/MySQL
- **Custom PHP framework** (Laravel, etc.) → PHP + Composer + MySQL, different extensions
- **Other platforms** (Medusa, Saleor, Django, etc.) → stack-specific flake

---

## 10. Suggested Project Layout

```
~/dev/                    # one consistent parent folder for all projects
  foundation-wp/
    flake.nix
    flake.lock
    .gitignore
    wp-content/
    wp-config.php          (gitignored)
    .mysql-data/            (gitignored)
  another-project/
```

Sync between devices via **git**, not file-sync tools (Dropbox/Syncthing) — syncing folders directly causes `flake.lock` conflicts and drags in local-only files (DB data, `node_modules`, `result`) that shouldn't travel between machines.
