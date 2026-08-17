# FileBrowser Quantum - Docker Compose

Ready-to-use Docker Compose setups for [FileBrowser Quantum](https://filebrowserquantum.com), a modern, fast, and secure web-based file manager (rewrite of FileBrowser).

Two variants are provided:

- **`docker-compose.yml`** — plain Docker Compose, works with any standard Docker host.
- **`docker-compose.coolify.yml`** — [Coolify](https://coolify.io) one-click service template syntax (uses Coolify's `isDirectory`/`content` bind-mount extensions and magic env vars).

## Plain Docker Compose usage

1. Copy `.env.example` to `.env` and set `FILEBROWSER_ADMIN_PASSWORD` to a strong password.
2. Run:
   ```
   docker compose up -d
   ```
3. Open `http://localhost:3923` (or the port set in `.env`) and log in with user `admin` and the password from `.env`.

Files you drop into `./files` are what's served/managed by FileBrowser. Config lives in `./config.yaml`, database and app data in `./data`, cache in `./cache`.

## Coolify usage

Use `docker-compose.coolify.yml` as a Coolify "Docker Compose" resource, or as the base for a one-click service template. Coolify auto-generates the admin password (`SERVICE_PASSWORD_ADMIN`) and the public URL (`SERVICE_URL_FILEBROWSERQUANTUM_3923`), and creates the bind-mounted directories/config file for you.

## Notes

- The container runs as `user: "0:0"` (root) because the FileBrowser Quantum image runs internally as UID 1000, and bind-mounted host directories created by Docker/Coolify are root-owned by default — without this, you'll hit `permission denied` errors on the database file.
- `config.yaml` is required by the image; it will crash with a `FATAL` error on startup if missing.
