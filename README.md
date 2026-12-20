# GitHub Actions for Fastforge

This repository stores the GitHub Actions for the [Fastforge](https://github.com/fastforgedev/fastforge) tool. which can be used to do a variety of tasks.

## List of Actions

1. [fastforgedev/actions/setup](setup/action.yml) - Setup the Fastforge environment for your app.
2. [fastforgedev/actions/package](package/action.yml) - Package your app into OS-specific bundles.
3. [fastforgedev/actions/publish](publish/action.yml) - Publish your app into popular testing or distribution platforms.
4. [fastforgedev/actions/upload-artifact](upload-artifact/action.yml) - Upload build artifacts to S3-compatible object storage (drop-in replacement for `actions/upload-artifact@v4`).
5. [fastforgedev/actions/download-artifact](download-artifact/action.yml) - Download build artifacts from S3-compatible object storage (drop-in replacement for `actions/download-artifact@v4`).

The actions drive the standalone `fastforge` binary. `setup` downloads it from
the [Fastforge releases](https://github.com/fastforgedev/fastforge/releases) —
there is no `dart pub global activate` step and no Dart dependency beyond the
Flutter SDK your app already builds with.

## Usage

```yaml
jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4

      - uses: subosito/flutter-action@v2
        with:
          channel: stable

      - uses: fastforgedev/actions/setup@main
        with:
          fastforge-version: "0.7.0" # optional, defaults to the latest release

      - name: Package
        id: package
        uses: fastforgedev/actions/package@main
        with:
          platform: macos
          target: dmg
          working-directory: .
          artifact-name: "my-app-{{build_name}}-{{platform}}.{{ext}}"

      - name: Publish
        uses: fastforgedev/actions/publish@main
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          path: ${{ steps.package.outputs.artifact-paths }}
          target: github
          github-repo: ${{ github.repository }}
          github-release-title: v1.0.0
          publish-args: '{"release-tag":"v1.0.0"}'
```

## `fastforgedev/actions/setup`

| Input                     | Description                                                                                         |
| ------------------------- | --------------------------------------------------------------------------------------------------- |
| `fastforge-version`       | Version to install, without a leading `v`. Defaults to the latest release for the runner platform.  |
| `install-dir`             | Where to install binaries. Defaults to `$HOME/.local/bin` (macOS/Linux) or `%LOCALAPPDATA%\fastforge\bin` (Windows). |
| `token`                   | GitHub token used to look up the latest release. Defaults to the workflow token.                    |
| `crossxcodebuild`         | Set to `true` to also install `crossxcodebuild` from [`crossswift/crossswift`](https://github.com/crossswift/crossswift/releases) (verified with `SHA256SUMS.txt`). |
| `crossxcodebuild-version` | Specific `crossxcodebuild` version to install (e.g. `0.0.1` or `v0.0.1`). Implies `crossxcodebuild: true`. |

| Output                    | Description                                                      |
| ------------------------- | ---------------------------------------------------------------- |
| `version`                 | The installed Fastforge version.                                 |
| `path`                    | The directory the binaries were installed into.                  |
| `crossxcodebuild-version` | The installed `crossxcodebuild` version, when enabled.           |

## `fastforgedev/actions/package`

`platform` and `target` are required and map to `fastforge package`. `target`
accepts a comma separated list (`deb,appimage`), and every target of one
platform shares a single `flutter build`.

| Input                        | Description                                                                          |
| ---------------------------- | ------------------------------------------------------------------------------------ |
| `platform`                   | `android`, `ios`, `linux`, `macos`, `ohos`, `web` or `windows`.                       |
| `target`                     | `apk`, `aab`, `app`, `appimage`, `deb`, `dmg`, `exe`, `hap`, `ipa`, `msix`, `pkg`, `rpm`, `zip`, `direct` or `custom`. |
| `working-directory`          | Directory holding `pubspec.yaml`. Defaults to `.`.                                    |
| `artifact-name`              | Mustache template for the artifact name, for example `{{name}}-{{build_name}}-{{platform}}.{{ext}}`. |
| `channel`                    | Distribution channel, replaces the flavor segment of the default artifact name.        |
| `output`                     | Directory the artifacts are written to. Defaults to the `output` of `distribute_options.yaml`, or `dist/`; needs a Fastforge with `fastforge package --output`. |
| `skip-clean`                 | `true` skips `flutter clean` before packaging.                                        |
| `build-target`               | The `--target` passed to `flutter build`, for example `lib/main_prod.dart`.            |
| `build-flavor`               | The `--flavor` passed to `flutter build`.                                             |
| `build-target-platform`      | The `--target-platform` passed to `flutter build`.                                    |
| `build-export-options-plist` | The `--export-options-plist` passed to `flutter build`.                               |
| `flutter-build-args`         | Extra `flutter build` arguments, comma separated, for example `verbose,obfuscate`.     |
| `build-args`                 | Generic builder arguments, comma separated (e.g. `project=App.xcodeproj,scheme=App,configuration=Release`). |
| `build-name`                 | Marketing version override (e.g. `1.2.3`), forwarded as `--build-name`.                |
| `build-number`               | Build number override (e.g. `42`), forwarded as `--build-number`.                      |
| `build-settings`             | JSON object of Xcode / CrossXcodeBuild build settings, forwarded as repeatable `--build-setting KEY=VALUE` flags. |
| `dart-define`                | JSON object of `--dart-define` values, for example `{"APP_ENV":"production"}`.         |
| `hook-pre` / `hook-post`     | Shell commands around the packaging step, with `BUILD_OUTPUT_DIRECTORY`, `OUTPUT_DIRECTORY`, … in their environment. |

On Windows runners, when `platform` is `windows` and `target` includes `exe`, the action automatically installs Inno Setup 6 (`ISCC.exe`) via Chocolatey if it is not already present.

| Output             | Description                                                                |
| ------------------ | -------------------------------------------------------------------------- |
| `artifact-paths`   | Comma separated list of the packaged artifacts, relative to `working-directory`. |
| `artifact-count`   | Number of artifacts that were packaged.                                    |
| `output-directory` | The `output` input when it was set, `dist/` otherwise.                      |

Artifacts are written to `<output-directory>/<app version>/<artifact name>`.
Every packaging step of a release passes `artifact-name` explicitly: the
`artifact_name` key of `distribute_options.yaml` is only read by the legacy
`fastforge release` command, and the `output` input covers the one key that the
action used to take from that file, so a project does not need one at all.

## `fastforgedev/actions/publish`

`path` and `target` are required and map to `fastforge publish`. `path` accepts
a comma separated list — the `artifact-paths` output of the package action can
be passed straight through, and every artifact is published in turn. Because
`fastforge publish` takes one artifact at a time, the action also runs the
publisher once per artifact.

| Input               | Description                                                                                     |
| ------------------- | ----------------------------------------------------------------------------------------------- |
| `path`              | Artifact(s) to publish, relative to `working-directory`.                                         |
| `target`            | `appgallery`, `appstore`, `cos`, `custom`, `fir`, `firebase`, `firebase-hosting`, `github`, `minio`, `oss`, `pgyer`, `playstore`, `qiniu`, `s3` or `vercel`. |
| `working-directory` | Directory to run `fastforge` from. Defaults to `.`.                                              |
| `app-version`       | Version of the app. Only needed when there is no `pubspec.yaml` to read it from.                  |
| `publish-args`      | JSON object of additional publisher arguments, for example `{"release-tag":"v1.0.0"}`. Values must be strings. |

The provider inputs of the action (`github-repo`, `github-release-title`,
`firebase-*`, `minio-*`, `playstore-*`, `qiniu-*`, `vercel-*`) are kept from the
Dart era for backwards compatibility. Anything they do not cover — the GitHub
`release-tag`, or every option of the `s3`, `oss`, `cos`, `appstore`, `pgyer`
and `custom` targets — is passed with `publish-args`, which takes precedence
over them. `fastforge publish --help` lists all of the available arguments.

Credentials always come from the environment of the step, never from inputs:

| Target                      | Environment                                            |
| --------------------------- | ------------------------------------------------------ |
| `github`                    | `GITHUB_TOKEN`                                         |
| `firebase`, `firebase-hosting` | `FIREBASE_TOKEN`                                    |
| `pgyer`                     | `PGYER_API_KEY`                                        |
| `playstore`                 | `PLAYSTORE_CREDENTIALS` (path to a service account JSON) |
| `s3`, `minio`, `qiniu`, `oss`, `cos` | `S3_*`, `MINIO_*`, `QINIU_*`, `OSS_*`, `COS_*` |

## `fastforgedev/actions/upload-artifact`

Drop-in replacement for `actions/upload-artifact@v4` backed by any S3-compatible object store (AWS S3, Cloudflare R2, MinIO, Alibaba Cloud OSS, Tencent Cloud COS, Backblaze B2, etc.). All `with:` inputs and outputs match `actions/upload-artifact@v4`; S3 configuration is supplied via environment variables.

| Input                  | Default    | Description                                                                                                                   |
| ---------------------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `name`                 | `artifact` | Artifact name.                                                                                                                |
| `path`                 | *(required)* | File, directory, or glob pattern to upload. Supports multiple lines and `!` exclusion patterns.                             |
| `if-no-files-found`    | `warn`     | Behavior when no files match: `warn`, `error`, or `ignore`.                                                                   |
| `retention-days`       | `""`       | Stored as `x-amz-meta-retention-days` metadata; configure S3 bucket lifecycle rules for actual expiration.                    |
| `compression-level`    | `6`        | Zip compression level (`0` for Stored / no compression, `1`–`9` for Deflate).                                                 |
| `overwrite`            | `false`    | If `true`, overwrite an existing artifact with the same name; if `false`, fail on conflict.                                   |
| `include-hidden-files` | `false`    | If `true`, include hidden files and directories (leading `.`).                                                                |

| Output            | Description                                                                                 |
| ----------------- | ------------------------------------------------------------------------------------------- |
| `artifact-id`     | Unique identifier for the uploaded artifact (the S3 object key).                            |
| `artifact-url`    | Download URL for the uploaded artifact (uses `S3_PUBLIC_BASE_URL` when configured).         |
| `artifact-digest` | SHA-256 digest of the uploaded `.zip` archive (`sha256:<hex>`).                             |

## `fastforgedev/actions/download-artifact`

Drop-in replacement for `actions/download-artifact@v4` backed by S3-compatible object storage.

| Input            | Default                    | Description                                                                                                          |
| ---------------- | -------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `name`           | `""`                       | Name of the artifact to download. When omitted, all artifacts for the run are downloaded.                            |
| `path`           | `.`                        | Destination directory for extracted files.                                                                           |
| `pattern`        | `""`                       | Glob pattern matching artifact names to download (ignored when `name` is set).                                       |
| `merge-multiple` | `false`                    | When downloading multiple artifacts, extract them into `path` directly (`true`) instead of `<path>/<name>/` (`false`). |
| `github-token`   | `""`                       | Kept for compatibility with `actions/download-artifact@v4`; ignored in S3 mode.                                      |
| `repository`     | `${{ github.repository }}` | Repository (`owner/repo`) scope to download from.                                                                    |
| `run-id`         | `${{ github.run_id }}`     | Workflow run ID scope to download from.                                                                              |

| Output          | Description                                      |
| --------------- | ------------------------------------------------ |
| `download-path` | Absolute path where the artifact(s) were extracted. |

### S3 Environment Variables

Both `upload-artifact` and `download-artifact` read S3 settings from the step environment so `with:` stays 100% compatible with the official GitHub actions. Dedicated `FASTFORGE_ARTIFACT_S3_*` variables take precedence over generic `S3_*` / `AWS_*` variables, allowing artifact storage to use a separate bucket or prefix from `fastforge publish`:

| Setting         | Environment Variable Precedence (high → low)                                                  | Default               | Required |
| --------------- | --------------------------------------------------------------------------------------------- | --------------------- | -------- |
| Endpoint        | `FASTFORGE_ARTIFACT_S3_ENDPOINT` → `S3_ENDPOINT` → `AWS_ENDPOINT_URL_S3` → `AWS_ENDPOINT_URL` | —                     | Yes      |
| Bucket          | `FASTFORGE_ARTIFACT_S3_BUCKET` → `S3_BUCKET`                                                  | —                     | Yes      |
| Region          | `FASTFORGE_ARTIFACT_S3_REGION` → `S3_REGION` → `AWS_REGION`                                   | `us-east-1`           | No       |
| Access Key      | `FASTFORGE_ARTIFACT_S3_ACCESS_KEY` → `S3_ACCESS_KEY` → `AWS_ACCESS_KEY_ID`                    | —                     | Yes      |
| Secret Key      | `FASTFORGE_ARTIFACT_S3_SECRET_KEY` → `S3_SECRET_KEY` → `AWS_SECRET_ACCESS_KEY`                | —                     | Yes      |
| Session Token   | `FASTFORGE_ARTIFACT_S3_SESSION_TOKEN` → `AWS_SESSION_TOKEN`                                   | —                     | No       |
| Key Prefix      | `FASTFORGE_ARTIFACT_S3_KEY_PREFIX` → `S3_KEY_PREFIX`                                          | `artifacts`           | No       |
| Path Style      | `FASTFORGE_ARTIFACT_S3_FORCE_PATH_STYLE` → `S3_FORCE_PATH_STYLE`                              | `true`                | No       |
| Public Base URL | `FASTFORGE_ARTIFACT_S3_PUBLIC_BASE_URL` → `S3_PUBLIC_BASE_URL`                                | Object URL fallback   | No       |

Objects are stored at `[<key_prefix>/]<repository>/<run_id>/<name>.zip` (or `[<key_prefix>/]<FASTFORGE_ARTIFACT_SCOPE>/<name>.zip` when `FASTFORGE_ARTIFACT_SCOPE` is set).

### Migrating from `actions/upload-artifact@v4` / `actions/download-artifact@v4`

Configure the S3 environment variables once at the workflow or job level, ensure `fastforgedev/actions/setup` has run in the job, and swap `uses:`:

```yaml
env:
  S3_ENDPOINT: ${{ vars.ARTIFACT_S3_ENDPOINT }}
  S3_BUCKET: ${{ vars.ARTIFACT_S3_BUCKET }}
  S3_REGION: ${{ vars.ARTIFACT_S3_REGION }}
  S3_ACCESS_KEY: ${{ secrets.ARTIFACT_S3_ACCESS_KEY }}
  S3_SECRET_KEY: ${{ secrets.ARTIFACT_S3_SECRET_KEY }}

jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - uses: fastforgedev/actions/setup@main

      - name: Package
        uses: fastforgedev/actions/package@main
        with:
          platform: macos
          target: dmg

      - name: Upload Artifact
        uses: fastforgedev/actions/upload-artifact@main
        with:
          name: macos-dmg
          path: |
            dist/
            !dist/**/*.dSYM

  release:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: fastforgedev/actions/setup@main

      - name: Download Artifacts
        uses: fastforgedev/actions/download-artifact@main
        with:
          pattern: macos-*
          path: artifacts
          merge-multiple: true
```

## Troubleshooting

### `setup` fails with `No release provides a prebuilt binary for <target>`

The installer reads the [Fastforge releases](https://github.com/fastforgedev/fastforge/releases) and picks the newest one that ships an archive for the runner platform. It reports this when

- the newest release is still a **draft**. Drafts are invisible to the releases API unless the token has access to the `fastforgedev/fastforge` repository, and the automatic `GITHUB_TOKEN` of another repository does not, or
- that release carries no archive for the runner platform: `install.sh` covers macOS and Linux, `install.ps1` covers Windows, an archive per OS and architecture has to exist in the release.

Fix it by publishing the release and making sure it carries an archive for every platform the workflow builds on. `fastforge-version` only helps when the version is a *published* release, since draft assets cannot be downloaded anonymously.

## License

[MIT](./LICENSE)
