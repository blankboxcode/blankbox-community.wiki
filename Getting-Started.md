# Getting started

Start with a shelf, a folder or one title you know well. You can grow your library gradually and use physical cataloging, local files or connected services independently.

1. Open [Downloads](https://github.com/blankboxcode/blankbox-community#download). Choose the **Linux / Docker ZIP** or the **Windows x64 ZIP** for your computer. Windows remains the separate experimental beta.8 download; it does not include the current Linux/Docker features. Installation packages include the built interface; source archives are for developers.
2. Verify and extract the installation package, keeping its files together. Follow its `START-HERE.md` and platform guide. First-download publisher trust requires independent confirmation of the signing-key fingerprint; a checksum alone does not establish the publisher. The [Updates guide](https://github.com/blankboxcode/blankbox-community/blob/v0.1.0-beta.10/UPDATES.md) explains the verifier.
3. Follow [ZIP installation](https://github.com/blankboxcode/blankbox-community#install-from-a-zip) or the [Docker quick start](https://github.com/blankboxcode/blankbox-community#quick-start-with-docker). For Linux's setup wizard, choose [direct or home-network access](https://github.com/blankboxcode/blankbox-community/wiki/Access-on-Your-Home-Network). To recover an existing library, follow [Recovery](https://github.com/blankboxcode/blankbox-community/wiki/Backup-and-Recovery) before creating a fresh installation.
4. Open the appropriate address. Claim the first local owner profile using the recovery key read privately on the server. Keep the key for password recovery; normal sign-in uses your username and password.
5. Complete the setup screens. Add one physical item, index a configured source folder, or deliberately connect Plex/Jellyfin. Selecting a source category in setup does not connect that service or start an import. Allow time for the optional starter reference databases on first startup.
6. Open the title, review its details and sources, and save any correction. Add it to a collection if you want a shelf or group. Configure a backup destination before adding more work you want to protect.

## Choose where to begin

- **Your physical collection:** add a title or scan a barcode, review the edition and record the copy's format and location. You can catalog a shelf without connecting a media server or adding files.
- **Files on a drive:** configure a readable folder on the server, index it and review the matches. Linked files stay where they are. For a large library, preview bulk matching before confirming links.
- **An existing media server:** add your Plex/Jellyfin connection and sync its catalog. Connected titles can sit alongside physical copies and local files in the same library.

Read [Using your library](https://github.com/blankboxcode/blankbox-community/wiki/Using-Your-Library) for those workflows and [Organizing collections](https://github.com/blankboxcode/blankbox-community/wiki/Organizing-Collections) for grouping titles and recording activity.

Use the exact [Linux](https://github.com/blankboxcode/blankbox-community/blob/v0.1.0-beta.10/guides/LINUX.md), [Docker](https://github.com/blankboxcode/blankbox-community/blob/v0.1.0-beta.10/guides/DOCKER.md) or [Windows](https://github.com/blankboxcode/blankbox-community/blob/v0.1.0-beta.8/guides/WINDOWS.md) guide for commands. Source folders must already be mounted and readable by the service account. A backup destination must be separately writable. Indexing and linking do not copy or rename original files.

For Docker, our [user and host-folder example](https://github.com/blankboxcode/blankbox-community/blob/v0.1.0-beta.10/guides/DOCKER.md#optional-choose-your-user-and-a-host-data-folder) shows how to use your own UID/GID and a dedicated data bind folder. Keep personal settings in `compose.override.yaml`, beside `compose.yaml`. Update an existing installation with its current user and storage first; changing a mount does not move your library.

If a step fails, retain the extracted package and existing data, record the step and a redacted error, and use [Setup help](https://github.com/blankboxcode/blankbox-community/issues/new?template=02-setup-help.yml). Do not delete a library to retry installation.

For an existing library, follow [Updating Blank Box](https://github.com/blankboxcode/blankbox-community/wiki/Updating-Blank-Box). For password recovery or optional identity-provider sign-in, see [Accounts and Sign-in](https://github.com/blankboxcode/blankbox-community/wiki/Accounts-and-Sign-in).
