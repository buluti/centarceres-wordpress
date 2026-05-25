# CentarCeres WordPress Migration Repository

This repository is used to document and prepare the migration of the CentarCeres WordPress/Elementor website.

The current production site runs on WordPress + Elementor.

The long-term goal is to move toward a clean static site workflow, most likely using Astro, with local editing in VS Code and deployment to Hetzner.

## Purpose of this repository

This repository contains:

- migration notes
- SEO preservation documentation
- current WordPress structure notes
- URL and metadata inventory
- plugin/theme notes
- deployment planning
- future static migration preparation

## Important

Raw backups are intentionally excluded from git.

Do not commit:

- `.wpress` exports
- SQL database dumps
- `wp-content/uploads`
- cache folders
- backup archives

Raw backups are stored locally outside this repository.
