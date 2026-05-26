# Local Restore Status

Checkpoint date: 2026-05-26

Local WordPress runtime: `http://localhost:8080`

## Status

- Local Docker WordPress runtime is working.
- EasyWP backup was restored locally.
- WordPress admin access works.
- Checked pages render correctly locally.
- Yoast sitemap works at `http://localhost:8080/sitemap_index.xml`.
- `robots.txt` is generated locally by Yoast for `localhost`, so it differs from production.

## Local-Only Changes

To make the restored EasyWP site run outside EasyWP, these were disabled locally:

- Redis object cache drop-in
- EasyWP must-use plugin
- NitroPack
- Image Optimization

These are local Docker runtime changes only.

## Migration Note

Production `robots.txt` must be preserved and reviewed later during any Hetzner or static-site migration.
