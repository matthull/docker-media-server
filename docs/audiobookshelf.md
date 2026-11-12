# Audiobookshelf

Audiobook and podcast server — the audiobook counterpart to Jellyfin, with per-user listening
progress synced across its web, iOS and Android apps.

**Web UI:** `http://<host>:13378`

**Opt-in.** It sits behind the `audiobooks` Compose profile, so add it to `.env`:

```bash
COMPOSE_PROFILES=audiobooks          # comma-separate if you enable others, e.g. audiobooks,cloudflare
```

## First-Time Setup

1. **Create the host directories first.** The container runs as `${PUID}:${PGID}`; if Docker creates
   the bind-mount directories itself they are root-owned and the server cannot write its database.
   ```bash
   mkdir -p "$MEDIA_ROOT"/{audiobooks,podcasts} "$CONFIG_ROOT"/config/audiobookshelf/{config,metadata}
   ```
2. **Create the root user** — the first visit to the web UI asks for one.
3. **Add a library** — Settings > Libraries > Add. Type *Books*, folder `/audiobooks`. Add a second of
   type *Podcasts* at `/podcasts` if you want one.
4. **Add users** — Settings > Users, so each person gets their own progress.

## Things to Know

- **Folder layout matters.** One folder per book, `Author/Title/` (optionally `Author/Series/Title/`).
  Loose files at the library root are grouped badly.
- **Acquisition is manual.** Nothing in this stack grabs audiobooks automatically: Readarr was archived
  upstream, and its successors are too young to depend on. Drop files into `audiobooks/` and the
  library scanner picks them up.
- **Not on the `/data` mount.** Audiobookshelf never imports from SABnzbd, so hardlinks are irrelevant
  and it gets its own narrower mounts.
- **Health check** hits `/healthcheck`, which the server exposes without auth.

## Links

- [Docs](https://www.audiobookshelf.org/docs) · [GitHub](https://github.com/advplyr/audiobookshelf)
