# Pakled for Unraid

Pakled compares video encoder quality and writes verified encodes to a separate staging directory. The amd64 beta mounts media read-only and opens directly from the Unraid Docker tab.

## Install the beta

In **Apps**, search for **pakled-beta** and click **Install**. For a manual install, add the DockerMan template in the Unraid terminal, then select **pakled-beta** under **Docker → Add Container**.

```sh
(
  set -eu
  template=/boot/config/plugins/dockerMan/templates-user/my-pakled-beta.xml
  test ! -e "$template"
  download=$(mktemp)
  trap 'rm -f "$download"' EXIT
  curl --fail --location --output "$download" \
    https://raw.githubusercontent.com/victimofreality/Pakled-Unraid/main/pakled.xml
  cp -n "$download" "$template"
)
```

Use small test folders for Movies and Television and keep those mounts read-only. **App data** defaults to `/mnt/user/appdata/pakled-beta`. Choose a separate Staging directory and make sure both App data and Staging are writable by UID 99 and GID 100. Set **Web UI port** to an available port. The default is 8788.

Leave the full App data path in place so Unraid can create the beta folder during installation. If you change the path, point it at a dedicated directory. Pakled writes directly into the directory you map.

After applying, choose **WebUI** from the container menu or open `http://YOUR_UNRAID_HOST:8788/` in your browser. Start with **Settings → Setup check**. The beta has no login. Use it on a trusted network and keep the port off the internet.

Choose **Intel QSV beta** at install for Intel hardware encoding. It passes through `/dev/dri/renderD128` and grants access to group 18 by default. If your Intel GPU uses a different render node, put that path in both **Intel render device** and **QSV device path**. If the device uses a different group, check the numeric GID with `stat -c %g /dev/dri/renderD128` (substitute your device path) and replace `--group-add=18` under **Advanced View → Extra Parameters**. Run the generated HEVC QSV test in **Settings → Setup check** before queuing an encode.

Choose **NVIDIA NVENC beta** after installing the [Unraid Nvidia-Driver plugin](https://forums.unraid.net/topic/98978-plugin-nvidia-driver/). Copy the card's UUID from **Settings → Nvidia Driver** into **NVIDIA GPU UUID** on the install form. Run the generated HEVC NVENC test in **Settings → Setup check**. NVENC remains in pilot testing.

Choose **Standard beta** for software encoding without GPU passthrough. AMD AMF encoding is planned. For a side-by-side install, choose a different container name, Web UI port, app data directory and staging directory.

## Releases and support

The [beta release](https://github.com/victimofreality/Pakled-Unraid/releases/tag/unraid-0.3.1-dev.4) contains the reviewed image reference, source archives, third-party notices and SHA-256 checksums.

Verify the Linux amd64 image by pulling its registry digest.

```sh
(
  set -eu
  image=ghcr.io/victimofreality/pakled@sha256:429240397e7bbcd6d8a15a59c3a422323fc6bd525737bbf41fc042610046b12e
  docker pull --platform linux/amd64 "$image"
  test "$(docker image inspect --format '{{.Id}}' "$image")" = \
    sha256:91c1a654d2f3879ead83143003bfd3e64d541fecb32253f9a11677a23745f8cd
)
```

For beta feedback, include your Unraid version, GPU, encoder and setup-check outcome. Remove usernames, media paths and service addresses before posting. [Report an issue](https://github.com/victimofreality/Pakled-Unraid/issues)
