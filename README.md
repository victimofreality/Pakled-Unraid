# Pakled for Unraid

Pakled compares video encoder quality and writes verified encodes to a separate staging directory. This amd64 beta installs with read-only media mounts and a Web UI bound to the Unraid host's loopback interface.

## Install the beta

In the Unraid terminal, add the DockerMan template.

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

Open **Docker → Add Container** and select **pakled-beta**. Enter four existing directories. Use small test folders for Movies and Television. Use separate directories for App data and Staging with write access for UID 99 and GID 100. Keep the media mounts read-only. Apply the template once port 8787 is free.

On your computer, replace `YOUR_UNRAID_HOST` with the server name or address.

```sh
ssh -N -L 8787:127.0.0.1:8787 root@YOUR_UNRAID_HOST
```

Keep the tunnel open and visit [Pakled](http://127.0.0.1:8787). Start with **Settings → Setup check**.

Software encoding works without passing a GPU through. To use Intel QSV, add the intended render device in DockerMan and add `--group-add GID` in Extra Parameters, replacing `GID` with the numeric group from `stat -c %g /dev/dri/renderD128` for the device you selected. Keep the existing loopback binding. Run the generated hardware test in Setup check before queuing an encode. NVIDIA NVENC remains in pilot testing.

## Releases and support

The [beta release](https://github.com/victimofreality/Pakled-Unraid/releases/tag/unraid-0.3.1-dev.3-4b541d6) contains the reviewed image reference, source archives, third-party notices and SHA-256 checksums.

Verify the Linux amd64 image by pulling its registry digest.

```sh
(
  set -eu
  image=ghcr.io/victimofreality/pakled@sha256:d85d34f3f22ead2ae2ecf98a945d9d5eb24c5b3d6296cf14daa2e3ca98739495
  docker pull --platform linux/amd64 "$image"
  test "$(docker image inspect --format '{{.Id}}' "$image")" = \
    sha256:87535699fbc8a6dd2d6c8ebf142be7f613161a4b18c4a58f19788d6fda506c38
)
```

For beta feedback, include your Unraid version, GPU, encoder and setup-check outcome. Remove usernames, media paths and service addresses before posting. [Report an issue](https://github.com/victimofreality/Pakled-Unraid/issues)
