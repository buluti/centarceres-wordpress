# CentarCeres WordPress Repository

This repository is used to take ownership of the existing CentarCeres WordPress/Elementor site before making migration or architecture decisions.

Current priority:

- preserve production backups outside git
- run WordPress locally with Docker
- restore the EasyWP backup locally
- verify local behavior against production

## Local WordPress Runtime

The local runtime uses the official WordPress image, MariaDB, phpMyAdmin, and persistent Docker volumes.

1. Copy the example environment file:

```powershell
Copy-Item .env.example .env
```

2. Start the runtime:

```powershell
docker compose up -d
```

3. Open:

- WordPress: `http://localhost:8080`
- phpMyAdmin: `http://localhost:8081`

4. Follow the restore guide:

[docs/local-restore-guide.md](docs/local-restore-guide.md)

## Backup Location

The verified local EasyWP backup is stored outside this repository:

```text
D:\project\ceres\easywp_site_backup\25052026
```

See [docs/local-backup-status.md](docs/local-backup-status.md) for the backup inventory.

## Important

Raw backups are intentionally excluded from git.

Do not commit:

- `.wpress` exports
- SQL database dumps
- `wp-content`
- uploads
- cache folders
- backup archives

Raw backups must stay outside this repository.
