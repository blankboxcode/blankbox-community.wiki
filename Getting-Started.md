# Getting started

We recommend beginning with one item you can check easily. You do not need to import your entire library to try Blank Box.

1. Open the [beta.8 release](https://github.com/blankboxcode/blankbox-community/releases/tag/v0.1.0-beta.8). Choose `blankbox-community-0.1.0-beta.8.zip` for Linux or Docker on Linux; choose `blankbox-community-0.1.0-beta.8-windows-x64.zip` for experimental Windows x64. The source ZIP and GitHub's automatic source archives are not the guided installation package.
2. Verify and extract the installation package, keeping its files together. Follow its `START-HERE.md` and platform guide. First-download publisher trust requires independent confirmation of the signing-key fingerprint; a checksum alone does not establish the publisher. The [Updates guide](https://github.com/blankboxcode/blankbox-community/blob/v0.1.0-beta.8/UPDATES.md) explains the verifier.
3. For an empty Linux library, run `sudo ./setup-linux.sh` from the extracted package folder. Choose [direct or home-network access](https://github.com/blankboxcode/blankbox-community/wiki/Access-on-Your-Home-Network). For a restore drill, follow [Recovery](https://github.com/blankboxcode/blankbox-community/wiki/Backup-and-Recovery) instead; the normal wizard creates a separate installation.
4. Open the appropriate address. Claim the first local owner profile using the recovery key read privately on the server. Keep the key for password recovery; normal sign-in uses your username and password.
5. Complete the setup screens. Add one physical item, index a configured source folder, or deliberately connect Plex/Jellyfin. Selecting a source category in setup does not connect that service or start an import. Allow time for the optional starter reference databases on first startup.
6. Check the item's details and source, save one correction and protect the work with a backup and an empty-directory restore drill.

Use the exact [Linux](https://github.com/blankboxcode/blankbox-community/blob/v0.1.0-beta.8/guides/LINUX.md), [Docker](https://github.com/blankboxcode/blankbox-community/blob/v0.1.0-beta.8/guides/DOCKER.md) or [Windows](https://github.com/blankboxcode/blankbox-community/blob/v0.1.0-beta.8/guides/WINDOWS.md) guide for commands. Source folders must already be mounted and readable by the service account. A backup destination must be separately writable. Indexing and linking do not copy or rename original files.

If a step fails, retain the extracted package and existing data, record the step and a redacted error, and use [Setup help](https://github.com/blankboxcode/blankbox-community/issues/new?template=02-setup-help.yml). Do not delete a library to retry installation.
