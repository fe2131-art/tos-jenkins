# Jenkins for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for [Jenkins](https://www.jenkins.io/) —
an open-source automation server for building, testing and deploying
software — for TerraMaster NAS devices running TOS 7.0+.

Jenkins is an open-source automation server for building, testing and
deploying software. It runs jobs and pipelines from a web UI on port 8080.
Packaged from the official Jenkins Docker image (MIT license). On first start
Jenkins shows the setup wizard; the initial admin password is in the data
folder at secrets/initialAdminPassword. The inbound agent port 50000 is not
published by this package. Jenkins runs on Java and uses more memory than
most apps on this store, so keep enough free RAM on the NAS.

## Package contents

The submitted package (`jenkins-fe2131art.tar.gz`, attached to this
repository's Releases) follows the TOS 7 Application Development Guide,
Chapter 9 (Docker Development) and contains exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `jenkins-fe2131art.lang` | Multilingual listing text (26 languages) |
| `jenkins-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`jenkins/jenkins:2.593-jdk21` (multi-architecture: `linux/amd64` +
`linux/arm64`), pinned to a fixed version tag. The image runs as its own
`jenkins` user (uid 1000) and mounts the data folder at
`/var/jenkins_home` (JENKINS_HOME), where jobs, builds, plugins, users and
the initial admin password live; the entrypoint copies the image's reference
files into an empty home directory on first boot, as documented upstream.
The image ships no built-in healthcheck; the package probes `/login` with
the image's own `curl`, which answers 200 once the web server is up,
including during the first-run setup wizard.

Web UI port: **18097** (host) → 8080 (container). The inbound agent port
50000/tcp exposed by the image for JNLP agents is intentionally not
published: the package serves the web UI, and an agent that needs 50000 can
be wired up by the user. No authentication is set up by default: Jenkins
shows the setup wizard on first start, and the initial admin password is in
the data folder at `secrets/initialAdminPassword` — no password is baked
into the package. Jenkins runs on Java (Temurin 21) and uses more memory
than most apps on this store; no `JAVA_OPTS` override is set, so the
default JVM heap applies.

Separate packages are provided per architecture (the only difference is the
`platform` field in `config.ini`, as required by the TOS Developer Platform):

- `jenkins_x86_64.tar.gz` — for x86_64 TNAS models
- `jenkins_aarch64.tar.gz` — for ARM64 TNAS models (requires the TOS
  built-in Docker Manager / DockerEngine app)

Both packages pass the official `TOSAppSelfTestingTool` v1.0.3-beta
specification check (`-c`) with "check passed" (29/29 rules, 0 warnings).

## First run

1. Install **DockerEngine** from the TOS App Center (required dependency).
2. Install this app from the App Center and open it.
3. The setup wizard appears on first start. Get the initial admin password
   from the data folder at `secrets/initialAdminPassword`, create your admin
   account, and install the suggested plugins.

## Building the package

```bash
python3 build_packages.py --app jenkins --publisher "<your registered developer name>"
```

This rebuilds both architecture packages from `src/jenkins/`; the four
files inside are byte-identical to the released archives. (The tarball
hashes themselves vary run to run because this script does not pin
tar/gzip timestamps — the released archives were built by the deterministic
pipeline, which fixes them to the epoch.)

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-jenkins#privacy-policy

## Licence

Upstream licence: MIT (full text in `upstream-LICENSE.txt`).
This packaging is not affiliated with or endorsed by the upstream project; all trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
