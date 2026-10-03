# Updating Blank Box

Download the new **Linux / Docker installation ZIP** and extract it into a separate folder. Create a complete recovery point first. Use your installed trusted verifier to check the new package.

## Native Linux

Open a terminal in the new extracted folder:

```sh
python3 /opt/blankbox/current/release_files.py . --trusted-key /opt/blankbox/current/release-trust.json
sudo ./install-linux.sh
```

The installer retains your library, account, port, access mode, sources and backup settings. You can keep using your usual address.

## Docker

Copy your existing `.env` and local Compose overrides into the new folder. Keep the same project, image setting, UID/GID and volume or bind folder. Relative paths must still point to the same existing folders. Keep the current container available, then run:

```sh
./upgrade-docker.sh
```

The helper keeps your existing numeric user, including 10001-owned installations. New installations default to `1000:1000`. Updating does not move storage or change folder ownership.

Sign in, refresh your browser and check a few existing items, artwork and sources. Keep the previous application/image and paired recovery snapshot.

## Compatibility and rollback

The current Linux/Docker update migrates beta.8/beta.9 catalogs from schema 20 to 22. Older code needs the paired pre-update catalog/assets snapshot; preserve later edits before restoring it. The separate experimental Windows package remains beta.8/schema 20 and cannot open the upgraded catalog.

Use the [full update and rollback guide](https://github.com/blankboxcode/blankbox-community/blob/v0.1.0-beta.10/UPDATES.md) for verification, recovery preparation and rollback commands. Library recovery cannot recreate missing linked original files.
