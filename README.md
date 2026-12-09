# Opaldeck releases

Official Docker image releases and install guide for Opaldeck, a fast, local-first media server for films, TV shows, music and audiobooks.

This public repository contains container release documentation, Compose templates, and third-party open-source license notices only. The Opaldeck application source is maintained in a separate private repository.

## Container image

- Registry: `ghcr.io/vladoportos/opaldeck`
- Architecture: Linux `amd64` (`x86_64`)
- Runtime: non-root user (`10001:10001`), persistent `/appdata` volume, read-only `/media` mounts, built-in web interface and optional Tailscale helper

ARM64 builds and an optional Vulkan (`libplacebo`) image variant are planned for later releases.

## Quick start

1. Install [Docker Engine](https://docs.docker.com/engine/install/) and the [Compose plugin](https://docs.docker.com/compose/install/linux/).
2. Download [compose.yaml](compose.yaml).
3. Create a `.env` file beside `compose.yaml`:

   ```sh
   OPALDECK_MEDIA=/srv/media
   ```

4. Give UID `10001` read access to files under `OPALDECK_MEDIA` and search access to their parent folders.
5. Start the container:

   ```sh
   docker compose up -d
   docker compose logs opaldeck
   ```

6. Read the one-time setup code in the container log.
7. Open `http://127.0.0.1:8765` on the Docker host, enter the setup code, and create the owner account.

The example publishes port `8765` on `127.0.0.1` only.
To allow access on a trusted home network, bind the port to the host's LAN address instead, or place Opaldeck behind an HTTPS reverse proxy or its built-in Tailscale integration.
Do not forward the plain HTTP port through an internet router.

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

## Third-party open-source software

The container image bundles FFmpeg 9.0.2 compiled under GNU General Public License version 3 (`--enable-gpl --enable-version3`, without `--enable-nonfree`) as a separate child executable.
Its license texts, patches, checksums, and build instructions are in [ffmpeg/BUILD.md](ffmpeg/BUILD.md), [ffmpeg/patches/ffmpeg-9.0.2/](ffmpeg/patches/ffmpeg-9.0.2/), and [ffmpeg/licenses/](ffmpeg/licenses/).

Inside the container image, `/opt/opaldeck/licenses/` contains the exact FFmpeg build configuration (`ffmpeg-build.txt`), FFmpeg license texts, installed Debian package versions (`debian-packages.tsv`), Debian copyright files (`debian-copyright/`), and Tailscale helper third-party licenses (`/opt/opaldeck/tsnet-licenses.txt`).
