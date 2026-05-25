# Local Restore Guide

Backup folder: `D:\project\ceres\easywp_site_backup\25052026`

The first local restore attempt should use the All-in-One WP Migration `.wpress` export because it should include the database, plugins, themes, media, and Elementor content. WordPress core is provided by the Docker image, so the backup does not need to include `wp-admin` or `wp-includes`.

## Start the Runtime

1. Copy `.env.example` to `.env`.
2. Adjust local passwords in `.env` if needed.
3. Start Docker:

```powershell
docker compose up -d
```

4. Open WordPress at `http://localhost:8080`.
5. Open phpMyAdmin at `http://localhost:8081`.

## Restore the Backup

1. Complete the fresh WordPress setup screen if it appears.
2. In WordPress admin, install and activate the All-in-One WP Migration plugin.
3. Import the `.wpress` backup from the local backup folder:

```text
D:\project\ceres\easywp_site_backup\25052026\centarceres-com-20260525-183540-giv64kiu8uiu.wpress
```

4. After import, log in with the restored production admin credentials.
5. Re-save permalinks from WordPress admin if local page routes return 404.

## Verify Locally

- Confirm the home page loads.
- Spot-check main public pages and menus.
- Confirm Elementor-rendered pages display correctly.
- Confirm media files load from the local site.
- Check forms, redirects, SEO plugin state, and Serbian language content.

## If Import Limits Block Restore

This runtime already raises PHP upload and post limits to `256M` in `docker/php/uploads.ini`. If the All-in-One WP Migration plugin still blocks import because of its own import limit, document the exact error before changing the runtime.
