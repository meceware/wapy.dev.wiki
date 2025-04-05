## Backup

You can backup the database by running the `backup.sh` script.

```bash
./scripts/backup.sh
```

The script creates a `.sql` file under `.backup` directory. This script can also be scheduled using cron jobs for automated backups.

## Restore

You can restore the database by running the `restore.sh` script.

```bash
./scripts/restore.sh
```

The script will search for the latest backups in the `.backup` directory and display a list for you to select from. Enter the number corresponding to the backup you want to restore.

> Warning: Restoring a backup will overwrite the current database without asking for a confirmation. Ensure this action is necessary before proceeding.

## Upload to Google Drive

The backup folder can be uploaded to Google Drive using the `upload.sh` script. This requires `rclone` to be installed and configured with a remote named `wapy_gdrive`.

```bash
./scripts/upload.sh
```

The script compresses the latest 20 backups into a zip file and uploads it to Google Drive.
