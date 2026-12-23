# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md


## Repository-specific

### Purpose

This repository holds Bash scripts that build LVM-enabled Enterprise Linux 9 AMIs for AWS. The scripts partition a target disk, mount it under a chroot (default `/mnt/ec2-root`), install packages into it, and finish the image. `README.md` says the images are meant to meet the partitioning requirements of the DISA STIGs.

The `build` workflow calls the `build.yml` reusable workflow in `plus3it/spel` and passes this repository's branch as `AMIGEN9_SOURCE`, so spel builds images with these scripts. There is no application code, library, or Terraform in this repository.

### What not to run

A person runs these. They partition disks, create volumes and filesystems, mount and unmount, and install packages as root:

- `DiskSetup.sh`, `MkChrootTree.sh`, `OSpackages.sh`, `PostBuild.sh`, `AWSutils.sh`, `Umount.sh`, `XdistroSetup.sh`, and `DualMode-GRUBsetup.sh`. `DiskSetup.sh` and `XdistroSetup.sh` exit unless run as root. `--help` is safe where a script supports it, for example `./DiskSetup.sh --help`.
- The `build` workflow (`workflow_dispatch`, or a pull request review with `/build` in its body). It runs the CodeBuild projects named in `SPEL_PROJECTS` (default `spel-commercial` and `spel-govcloud`).

### Checks you can run

- `make lint` runs every lint target below.
- `make sh/lint` runs shellcheck on every `*.sh` file (`.shellcheckrc` sets `external-sources=true`).
- `make ec/lint` checks `.editorconfig`.
- `make yaml/lint` lints the workflow and Dependabot files.
- `make json/lint` lints `*.json` files; none are tracked here (`docs/examples/blockmap.json.tpl` does not match).

### Files

- `*.sh`: the build steps. The docs in `docs/README_<script>.md` describe each one's flags.
- `err_exit.bashlib` and `no_sel.bashlib`: sourced by the scripts (`source "${PROGDIR}/err_exit.bashlib"`). `err_exit` logs with `logger`; `no_sel.bashlib` runs `setenforce 0` when SELinux is enforcing.
- `docs/`: per-script READMEs, plus `README_Cross-Distro_bootstrap.md`, `README_OracleLinux.md`, and `README_dependencies.md`.
- `docs/examples/blockmap.json.tpl`: example block-device map used in `docs/README_Cross-Distro_bootstrap.md`.
- `install-manifests/`: RPM name lists. `rhel9-clones.txt` is passed with `-M` in `docs/README_Cross-Distro_bootstrap.md`.
- `Dockerfile`: only `FROM plus3it/tardigrade-ci:<version>`. It pins the tardigrade-ci version and builds nothing else.

### Testing

There are no tests here and no `tests/` directory. Run `make lint`, which is what the `lint` workflow runs in CI. The scripts can only be exercised by building an image, which a person does.

### CI/CD

- `.github/workflows/lint.yml` (`Run lint and static analysis checks`): runs on `pull_request`. It calls `plus3it/actions-workflows/.github/workflows/lint.yml`. At the pinned commit (tag 1.12.0) that workflow runs `make docker/run target="lint"` and `actionlint`.
- `.github/workflows/build.yml` (`Build images`): runs on `workflow_dispatch`, or on `pull_request_review` when the review body contains `/build`. The `prepare` job sets the builders, projects, version, and the `AMIGEN9_SOURCE` clone URL and branch. The `build` job calls `plus3it/spel/.github/workflows/build.yml` at a pinned commit. Dispatch inputs `SPEL_VERSION`, `SPEL_FORCE`, `SPEL_BUILDERS`, and `SPEL_PROJECTS` override the defaults. The default builders are `minimal-*-9-hvm` for alma, centos-9stream, ol, rhel, and rl, plus `minimal-amzn-2023-hvm`. The default version is the date plus the short SHA, with `-pr<number>` for a review. The job grants `contents: write` and `pull-requests: write` only to satisfy GitHub's static permission check (see the comment in the file).
- `.mergify.yml`: approves and merges Dependabot pull requests.

### Releases

This repository has no `.bumpversion.cfg`, no `CHANGELOG.md`, no `release.yml`, and no git tags. It is not versioned or released, so skip the shared "Before you finish" steps 3 and 4. Image versions come from the `build` workflow's `SPEL_VERSION`.
