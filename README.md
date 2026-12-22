# ffmpeg-normalize

Container images with [ffmpeg-normalize](https://github.com/slhck/ffmpeg-normalize), which brings audio files, and the sound of videos, to the same loudness. It measures each file with FFmpeg, works out the gain and has FFmpeg write a normalized copy, by EBU R128 loudness, RMS or peak level. `latest` includes [FFmpeg](https://ffmpeg.org/), which ffmpeg-normalize cannot work without; the `slim` images leave it out and are meant for building your own. ffmpeg-normalize is installed from PyPI into a virtual environment on Ubuntu or Alpine, for `linux/amd64` and `linux/arm64`, and the images are rebuilt when ffmpeg-normalize or FFmpeg publishes a release and when the base image changes.

This is an unofficial build, not affiliated with or endorsed by the ffmpeg-normalize or FFmpeg projects. Report problems with the image in this repository and problems with ffmpeg-normalize itself in its [issue tracker](https://github.com/slhck/ffmpeg-normalize/issues).

## Quick start

Normalize a recording in the current directory to -23 LUFS, the level EBU R128 sets for broadcasting:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/ffmpeg-normalize interview.wav -o interview-normalized.wav
```

The output format follows the file name after `-o`. Without `-o`, the result goes to `normalized/interview.mkv`, a Matroska file with uncompressed audio; `-ext` changes the extension for a whole set of files:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/ffmpeg-normalize *.mp3 -b:a 192k -ext mp3
```

More examples:

```sh
# A podcast episode at -16 LUFS, as MP3
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/ffmpeg-normalize episode.wav --preset podcast -b:a 128k -o episode.mp3

# A video: the sound is normalized, the picture is copied unchanged
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/ffmpeg-normalize lecture.mp4 -c:a aac -b:a 192k -o lecture-normalized.mp4

# An album: every track gets the same gain, so quiet tracks stay quieter than loud ones
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/ffmpeg-normalize *.flac --batch -nt rms -t -20 -ext flac

# Measure a file and print its loudness as JSON, without writing a new one
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work:ro" \
  ghcr.io/randomcontainers/ffmpeg-normalize song.flac --dry-run --print-stats

# Write ReplayGain tags into a file and leave its audio as it is
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  ghcr.io/randomcontainers/ffmpeg-normalize song.mp3 --replaygain
```

Your shell expands `*.mp3` before the container starts, so patterns work only for files in the current directory and below. ffmpeg-normalize skips output files that already exist unless you pass `-f`; with `--batch` it stops instead. `--replaygain` changes the input file itself. It works on MP3, MP4/M4A, Ogg Vorbis and Opus files, and leaves an empty `normalized` directory behind.

`--help` lists all options, and the [upstream documentation](https://github.com/slhck/ffmpeg-normalize/tree/master/docs) explains them.

## Choosing the level

| Option | Effect |
|---|---|
| `-t <level>` | Target level: LUFS for EBU R128 (default -23), dB for RMS and peak |
| `-nt ebu`, `-nt rms`, `-nt peak` | How the level is measured (default `ebu`) |
| `-tp <level>` | Highest true peak for EBU R128, in dBTP (default -2) |
| `-lrt <range>` | Loudness range target for EBU R128, in LU (default 7) |
| `--preset <name>` | Options from a preset: `podcast` (-16 LUFS), `streaming-video` (-14 LUFS) or `music` (RMS, -20 dB, batch) |
| `--verify` | Measures the finished file again and fails when it misses the target |

With EBU R128, FFmpeg's `loudnorm` filter applies one constant gain when it can. When the input has a larger loudness range than `-lrt`, or the gain would push peaks over `-tp`, it changes the gain over time instead and ffmpeg-normalize prints a warning. The filter then also outputs 192 kHz audio, so add `-ar 48000` or the rate you want. `--keep-loudness-range-target` keeps the range of the input, which avoids the first of the two cases. The gain also varies when the measured range is 0, as with a steady tone or a very short file.

Your own presets are JSON files. Mount the directory that has `presets/<name>.json` in it and point `XDG_CONFIG_HOME` to its parent:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" \
  -v "$HOME/.config/ffmpeg-normalize:/config/ffmpeg-normalize:ro" -e XDG_CONFIG_HOME=/config \
  ghcr.io/randomcontainers/ffmpeg-normalize voice.wav --preset voice -o voice-normalized.wav
```

## What is in the image

| | slim | default |
|---|---|---|
| ffmpeg-normalize and its Python dependencies, installed from `requirements.lock` | yes | yes |
| `ffmpeg` and `ffprobe` | no | yes |

`ffmpeg-normalize` is in `/usr/local/bin`, linked from a virtual environment in `/usr/local/lib/ffmpeg-normalize` that uses the distro's `python3`. pip and the commands of the dependencies stay in the virtual environment.

FFmpeg in `latest` is the [randomcontainers/ffmpeg](https://github.com/randomcontainers/ffmpeg) build, with encoders for MP3 (LAME), Opus, Vorbis, FLAC and AAC (FFmpeg's own encoder, no fdk-aac). Run it by replacing the entrypoint, for example to see the streams of a file before you pick one with `-as`:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" --entrypoint ffprobe \
  ghcr.io/randomcontainers/ffmpeg-normalize -hide_banner lecture.mp4
```

## Default or slim

Use the default image (`latest`) to normalize files.

`slim` has ffmpeg-normalize and Python, and no `ffmpeg`. On its own it can print the help, the version and the presets; anything that reads a file, `--dry-run` included, stops with `Could not find ffmpeg in your $PATH or $FFMPEG_PATH`. It is the base for your own image when you want another FFmpeg than the one in `latest`, such as the distro's smaller or older package or a build with fdk-aac (see [Extending the slim image](#extending-the-slim-image)).

The default image is also published as `ghcr.io/randomcontainers/ffmpeg-normalize-ffmpeg`, built in the [ffmpeg-normalize-ffmpeg](https://github.com/randomcontainers/ffmpeg-normalize-ffmpeg) repository with the same contents and a different digest.

## Tags

`<version>` is an ffmpeg-normalize release such as `1.46.7`. `<minor>` and `<major>` are its shorter forms, `1.46` and `1`, and follow the newest release in that series.

| Default (with FFmpeg) | Slim (without FFmpeg) | Base |
|---|---|---|
| `latest`, `<version>`, `<minor>`, `<major>` | `slim`, `<version>-slim`, `<minor>-slim`, `<major>-slim` | Ubuntu |
| `ubuntu`, `<version>-ubuntu`, `<minor>-ubuntu`, `<major>-ubuntu` | `slim-ubuntu`, `<version>-slim-ubuntu`, `<minor>-slim-ubuntu`, `<major>-slim-ubuntu` | Ubuntu |
| `<version>-ubuntu26.04` | `<version>-slim-ubuntu26.04` | Ubuntu 26.04 |
| `alpine`, `<version>-alpine`, `<minor>-alpine`, `<major>-alpine` | `slim-alpine`, `<version>-slim-alpine`, `<minor>-slim-alpine`, `<major>-slim-alpine` | Alpine |
| `<version>-alpine3.24` | `<version>-slim-alpine3.24` | Alpine 3.24 |

The images are currently built on Ubuntu 26.04 and Alpine 3.24. Tags without a distro version move to the next distro release when the project does; tags ending in `ubuntu26.04` or `alpine3.24` stay on that release and are no longer rebuilt once the project moves to the next one. Every tag of the current ffmpeg-normalize version, including the exact version, is rebuilt in place (see [Updates](#updates)), so pin a digest when you need the same bytes every time.

## Platforms

`linux/amd64` and `linux/arm64`, for both Ubuntu and Alpine. Both are built natively on GitHub-hosted runners, without emulation. ffmpeg-normalize and its dependencies are pure Python, so the same wheels from `requirements.lock` are installed on all four combinations of distro and architecture.

## Files and permissions

The working directory is `/work`. The image runs as UID 1000, and any other UID works too: `HOME` is then `/`, and caches go to `/cache`, which anyone can write to. ffmpeg-normalize writes next to your files, so run it as your own user:

| Runtime | Flag |
|---|---|
| Docker on Linux (rootful), GitHub Actions | `--user "$(id -u):$(id -g)"` |
| Rootless Podman | `--userns=keep-id` |
| Rootless Docker | `--user 0:0` (root in the container is your user on the host) |
| Docker Desktop on macOS or Windows | none, file ownership is mapped for you |

To replace a file with its normalized version, give the same name to `-o` and add `-f`. ffmpeg-normalize then writes a temporary file in the same directory and renames it when FFmpeg has finished. In all other cases it writes straight to the output file, so an interrupted run leaves an incomplete one. `--replaygain` uses `/tmp` in the container for a temporary normalized copy, with uncompressed audio and the video if there is one.

## Extending the slim image

Use a `slim` tag as the base for an image with another FFmpeg. This one uses Alpine's package:

```dockerfile
FROM ghcr.io/randomcontainers/ffmpeg-normalize:slim-alpine@sha256:...
USER root
RUN apk add --no-cache ffmpeg
USER 1000:1000
```

On Ubuntu, start from `slim-ubuntu` and install the `ffmpeg` package with `apt-get`. ffmpeg-normalize takes `ffmpeg` from `PATH`, or the program that `FFMPEG_PATH` names, so a static build copied into the image works as well. Upstream recommends FFmpeg 7 and supports 5 or later.

ffmpeg-normalize runs from a virtual environment in `/usr/local/lib/ffmpeg-normalize`; the `python3` on `PATH` is the distro's interpreter and cannot import it. For scripts that use its Python API, call `/usr/local/lib/ffmpeg-normalize/bin/python3`. The distro packages it needs are listed in `/usr/local/share/randomcontainers/ffmpeg-normalize/runtime-deps`. The entrypoint is `["tini", "--", "ffmpeg-normalize"]`; set your own `ENTRYPOINT` if your image runs a script. To pick up new ffmpeg-normalize releases and base image fixes, let Dependabot or Renovate update the digest in your `FROM` line.

## Verifying

Each image has a build provenance attestation from this repository's GitHub Actions run, signed by the shared build workflow in `randomcontainers/ci`:

```sh
gh attestation verify oci://ghcr.io/randomcontainers/ffmpeg-normalize:latest \
  --repo randomcontainers/ffmpeg-normalize --signer-repo randomcontainers/ci
```

Each image also has a keyless cosign signature from the same workflow, for admission controllers that check cosign signatures:

```sh
cosign verify ghcr.io/randomcontainers/ffmpeg-normalize:latest \
  --certificate-identity https://github.com/randomcontainers/ci/.github/workflows/build.yml@refs/tags/v1 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository randomcontainers/ffmpeg-normalize
```

Images from `ghcr.io/randomcontainers/ffmpeg-normalize-ffmpeg` are built in [randomcontainers/ffmpeg-normalize-ffmpeg](https://github.com/randomcontainers/ffmpeg-normalize-ffmpeg), so use `randomcontainers/ffmpeg-normalize-ffmpeg` in `--repo` and `--certificate-github-workflow-repository`.

Each platform image also carries an SPDX SBOM that lists the distro and Python packages in it with their versions:

```sh
docker buildx imagetools inspect ghcr.io/randomcontainers/ffmpeg-normalize:latest --format '{{ json .SBOM }}'
```

ffmpeg-normalize and its Python dependencies are installed from [`requirements.lock`](requirements.lock), which pins every package to a version and its SHA-256 hashes, and pip refuses anything else. The URL and hash of each installed wheel are in `/usr/local/share/randomcontainers/ffmpeg-normalize/source`, and the installed versions in `buildinfo` next to it.

## Updates

The project checks [ffmpeg-normalize on PyPI](https://pypi.org/project/ffmpeg-normalize/) several times a day. A release is picked up once it is 24 hours old and PyPI holds a provenance attestation showing it was published from the [slhck/ffmpeg-normalize](https://github.com/slhck/ffmpeg-normalize) repository. The new version and a regenerated `requirements.lock` are then committed together and the images are rebuilt. Only the newest release is built; tags of older versions stay as they were last built. Dependency versions in the lock must have been on PyPI for at least a day. The lock is also regenerated weekly at the same ffmpeg-normalize version, so new releases of Rich, mutagen and the other dependencies reach the current tags between ffmpeg-normalize releases.

The images of the current version are also rebuilt when the Ubuntu or Alpine base image changes, the default ones when a new FFmpeg image is published, and all of them at least every 7 days, so distro security fixes reach the current tags.

## Building

```sh
docker build -f Dockerfile.ubuntu --target slim --build-arg VERSION=<version> -t ffmpeg-normalize:local .
```

Use `Dockerfile.alpine` for the Alpine image. `<version>` must be the version pinned in `requirements.lock`; the build stops otherwise. The default image is generated from the `combos` section of `package.yml` by [randomcontainers/ci](https://github.com/randomcontainers/ci) and layers this image onto the FFmpeg image.

The command that produced `requirements.lock` is on its second line; it resolves for Python 3.14, the version on both bases. To regenerate the lock at the version in `package.yml`, run `rc lock requirements.lock` in this directory. `rc` is the command-line tool of randomcontainers/ci, and it needs uv on `PATH`.

## Licenses

ffmpeg-normalize is released under the [MIT license](https://github.com/slhck/ffmpeg-normalize/blob/master/LICENSE.md). The image adds its Python dependencies: mutagen (GPL-2.0-or-later), tqdm (MPL-2.0 and MIT), Pygments (BSD-2-Clause, with one lexer under Apache-2.0), and Rich, rich-argparse, ffmpeg-progress-yield, markdown-it-py and mdurl (MIT). It also has pip (MIT), which includes packages under the Apache-2.0, BSD-2-Clause, BSD-3-Clause, ISC, MIT, MPL-2.0 and PSF-2.0 licenses. The complete SPDX expression is in the image's `org.opencontainers.image.licenses` label, and each package's license files are in `/usr/local/share/randomcontainers/ffmpeg-normalize/licenses/`.

All of these packages are pure Python, so the installed files are their source. The wheels they were installed from are named in `/usr/local/share/randomcontainers/ffmpeg-normalize/source`.

`latest` also contains FFmpeg, licensed under GPL-3.0-or-later as it is built here, with libraries under other licenses. Its license files and corresponding source are described in the [ffmpeg repository](https://github.com/randomcontainers/ffmpeg#licenses).

The files in this repository are available under the MIT license, see [LICENSE](LICENSE).

## Requesting a tool

To suggest another tool, use the [Request a tool](https://github.com/randomcontainers/.github/issues/new?template=tool-request.yml) form.
