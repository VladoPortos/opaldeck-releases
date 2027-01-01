# Opaldeck

Stream your own films, TV shows, music and audiobooks. One Docker container runs the server and the web player. Each household profile keeps its own progress. The server and all players are free, with no advertising or subscriptions.

**[Download a build](https://github.com/VladoPortos/opaldeck-releases/releases) · [Read the guide](https://opaldeck.com/docs/) · [Watch the Android preview](https://www.youtube.com/watch?v=7TjiEhUOULI) · [Join the beta](https://opaldeck.com/#beta)**

## Server 0.1.2

Large grids of uncached covers load faster. The server also reuses end-credit matches and encodes each new seek preview once.
Episode pictures stay available when a startup scan refreshes the same file.
See the [measurements and update instructions](https://github.com/VladoPortos/opaldeck-releases/releases/tag/v0.1.2) for the results and limits.

## Episode controls

Tap or click the video to show the controls. **Previous episode** and **Next episode** appear beside the 10-second controls when a playable episode is available. You can jump to an episode you have already watched, even with autoplay off. The **Skip intro** button also has more room for its label.

## Choose a player

| Platform | What to use |
| --- | --- |
| Server and browser | Linux x86-64 Docker image. Start below, then open the web player. No desktop or mobile app is required. |
| Windows | [Portable x64 ZIP](https://github.com/VladoPortos/opaldeck-releases/releases/download/v0.1.1/Opaldeck-0.1.1-windows-x64.zip) · Extract both files and open `Opaldeck.exe`. This build is unsigned. Windows may show a warning. |
| macOS | [Signed and notarized Mac ZIP](https://github.com/VladoPortos/opaldeck-releases/releases/download/v0.1.1/Opaldeck-1.0-50-macOS-universal.zip) · Apple silicon or Intel, macOS 26+. Unzip and drag the app to Applications. |
| Android | [Signed APK](https://github.com/VladoPortos/opaldeck-releases/releases/download/v0.1.1/Opaldeck-1.0-13-android.apk) · Android 7.0+. The APK and Google Play builds use different signing certificates. Stay on one channel to keep your downloads. |
| iPhone and iPad | Request a TestFlight invitation through the beta form. |

Only the files listed under **Assets** on a release are available for direct installation. Check the SHA-256 digest before installing. The automatically generated GitHub source archives contain this distribution repository. They do not contain the applications.

[Server 0.1.2 package report](https://github.com/VladoPortos/opaldeck-releases/releases/download/v0.1.2/opaldeck-0.1.2-security.md) · [Earlier Vite assessment](security/v0.1.0.md)

The apps need a reachable Opaldeck server and a viewer account. You supply the media. Use files you have permission to play. See [app setup](https://opaldeck.com/docs/mobile-apps/) and [app privacy](https://opaldeck.com/app-privacy/).

## Run the server

**Release 0.1.2** · [Container registry](https://github.com/VladoPortos/opaldeck-releases/pkgs/container/opaldeck) · [Download an offline archive and checksums](https://github.com/VladoPortos/opaldeck-releases/releases/tag/v0.1.2)

Install [Docker Engine](https://docs.docker.com/engine/install/) and the [Compose plugin](https://docs.docker.com/compose/install/linux/). On a Linux x86-64 host, save [compose.yaml](compose.yaml) in a new directory. Run the following commands there. Replace `/srv/media` with an **existing absolute path** to your media.

```sh
printf 'OPALDECK_MEDIA=/srv/media\n' > .env
docker compose config --quiet
docker compose up -d
docker compose logs --tail=80 opaldeck
```

The template uses `ghcr.io/vladoportos/opaldeck:0.1.2`. To install from a downloaded image archive instead, run `docker load -i opaldeck-0.1.2-linux-amd64.docker.tar.gz` before starting Compose. The archive version must match the template.

1. Copy the newest one-time setup code from the log. It expires after ten minutes. Keep it private.
2. On the Docker host, open [the web player](http://127.0.0.1:8765). For a headless server, use an SSH tunnel such as `ssh -L 8765:127.0.0.1:8765 user@your-server` and open that link on your computer.
3. Choose **Claim this server** and create the owner account. Sign in and open the Admin profile.
4. Open **Settings → Libraries → Add library**. Choose Movies, TV shows, Music or Audiobooks. Select the corresponding folder inside `/media`.
5. Save the library. Wait for its first scan, then open a title and select **Play**. Set account and profile permissions under **Manage → Access**.

## Storage and permissions

| Host | Container | Access |
| --- | --- | --- |
| Docker volume `opaldeck-appdata` | `/appdata` | Read and write. Keep on local storage. Contains settings, accounts, database, artwork, cache, conversion files and private remote-access state. |
| Folder specified by `OPALDECK_MEDIA` | `/media` | Read only. For example, `/srv/media/Films` appears as `/media/Films`. |

The container runs as UID and GID `10001:10001`. Grant that user read access to the files and traversal access to their parent directories. Leave media ownership with the people who manage it. Keep app data separate from media. Allow space for temporary conversions.

For media on several disks, keep the `appdata` volume and replace the single media bind in the service's `volumes` list with one entry per folder. This example mounts a film collection and a music collection.

```yaml
      - type: bind
        source: /mnt/video/Films
        target: /media/Films
        read_only: true
        bind:
          create_host_path: false
      - type: bind
        source: /mnt/audio/Music
        target: /media/Music
        read_only: true
        bind:
          create_host_path: false
```

Check that every disk is mounted before starting the container. Run `docker compose config --quiet` and `docker compose up -d` again after changing the template. Add each library using its container path.

## Connect another device

The default port listens only on the Docker host. A phone's `127.0.0.1` points to the phone itself.

For private HTTPS, enable MagicDNS and HTTPS in your Tailscale network. Open **Settings → Private remote access**, choose a unique name and turn it on. Authorize the new node. Connect the other device to the same tailnet and enter the displayed HTTPS address in the player. Opaldeck still requires its own sign-in. [Remote access guide](https://opaldeck.com/docs/remote-access/).

On a trusted home network you can change the port mapping to `"192.168.1.20:8765:8765"`, using your host's LAN address. Recreate the service and connect to `http://192.168.1.20:8765`. Plain HTTP exposes sign-in details and media to that network. Prefer HTTPS. Never forward port 8765 directly to the internet.

## Updates and backups

1. Make a backup in **Settings → Backups** and download a copy. Keep it private. Back up your media separately.
2. Stop the service and preserve a separate copy of the complete appdata volume with its matching image version. This also protects configuration, keys and Tailscale identity.
3. Read the new release notes. Change the image tag in `compose.yaml`, then run `docker compose pull` and `docker compose up -d`.
4. Check the logs, sign in and play a title before retiring the previous copy. An older image may need its matching appdata snapshot.

Use `docker compose down` to stop and remove the container while retaining its volume. **Do not use `down -v` during an upgrade.** [Backup guide](https://opaldeck.com/docs/backups/).

## Optional GPU acceleration

Keep the non-root user (`10001:10001`), `no-new-privileges:true`, `cap_drop: [ALL]`, and read-only media mounts. Do not enable `privileged: true`.

### NVIDIA GPU

Requirements: Linux NVIDIA driver `530.41.03` or newer (Windows WSL `531.61` or newer) and the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html).

Add these settings under the `opaldeck` service in `compose.yaml`:

```yaml
    environment:
      NVIDIA_DRIVER_CAPABILITIES: compute,video,utility
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
```

### Intel GPU (VAAPI and OpenCL)

Find the host render node and its numeric group ID:

```sh
ls -l /dev/dri/renderD*
stat -c '%g' /dev/dri/renderD128
```

Add these settings under the `opaldeck` service in `compose.yaml`:

```yaml
    devices:
      - /dev/dri/renderD128:/dev/dri/renderD128
    group_add:
      - "REPLACE_WITH_RENDER_GROUP_ID"
```

## Help test Opaldeck

We need feedback on real libraries, hardware and networks. [Join the beta](https://opaldeck.com/#beta) and tell us what you use. When reporting a problem, include the app and server versions, the device, the steps and what happened. Remove private titles, addresses, tokens and setup codes.

We are keeping Opaldeck's own source private while we test playback and upgrades across the apps. We hope to open the source later. There is no set date. This repository distributes builds, installation files and third-party notices.

[Support development on Ko-fi](https://ko-fi.com/vladoportos). Donations are optional and do not affect features or beta access.

## Third-party open-source software

The container image bundles FFmpeg 9.0.2 compiled under GNU General Public License version 3 (`--enable-gpl --enable-version3`, without `--enable-nonfree`) as a separate child executable.
Its license texts, patches, checksums, and build instructions are in [ffmpeg/BUILD.md](ffmpeg/BUILD.md), [ffmpeg/patches/ffmpeg-9.0.2/](ffmpeg/patches/ffmpeg-9.0.2/), and [ffmpeg/licenses/](ffmpeg/licenses/).

Inside the container image, `/opt/opaldeck/licenses/` contains the exact FFmpeg build configuration (`ffmpeg-build.txt`), FFmpeg license texts, installed Debian package versions (`debian-packages.tsv`), Debian copyright files (`debian-copyright/`), and Tailscale helper third-party licenses (`/opt/opaldeck/tsnet-licenses.txt`).
