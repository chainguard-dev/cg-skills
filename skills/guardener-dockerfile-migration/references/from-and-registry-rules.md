# FROM lines and registries

## Contents

- [The FROM allowlist](#the-from-allowlist)
- [Image source order](#image-source-order)
- [Registry kinds and the preference chain](#registry-kinds-and-the-preference-chain)
- [Minimal runtime bases fall back to the public catalog](#minimal-runtime-bases-fall-back-to-the-public-catalog)
- [Purpose-built image over base image](#purpose-built-image-over-base-image)
- [Tag selection](#tag-selection)
- [The shipped stage takes the non-dev image](#the-shipped-stage-takes-the-non-dev-image)
- [Version pins on the public catalog](#version-pins-on-the-public-catalog)
- [Digest rule](#digest-rule)
- [chainguard-base vs wolfi-base](#chainguard-base-vs-wolfi-base)
- [Stage aliases](#stage-aliases)

## The FROM allowlist

Every FROM in the migrated Dockerfile must resolve to one of:

1. `cgr.dev/*` — the public catalog (`cgr.dev/chainguard/...`), a customer
   organization (`cgr.dev/<org>/...`), or a customer UUID path. The match is
   on the exact host: `cgr.dev/` at the start of the reference.
2. The configured external mirror prefix, matched on a `/` boundary. If the
   mirror is `my-corp.example.io/chainguard-remote`, then
   `my-corp.example.io/chainguard-remote/python` is allowed and
   `my-corp.example.io/chainguard-remote-extra/python` is not.
3. `scratch`.
4. A stage alias declared by an earlier `FROM ... AS <alias>` in the same file.

Nothing else. Not `ghcr.io/chainguard-images/*`, not `docker.io/chainguard/*`,
not `public.ecr.aws/chainguard/*`, not a lookalike host such as
`cgr.dev.evil.example.com` — even when those appear to serve the same image.
The reason this is a hard gate: the entire value of the migration is that the
result pulls from a Chainguard source with Chainguard's provenance; a FROM
that drifts to another host silently produces an image nobody is maintaining.
This rule exists because a build-fix pass once "solved" a failing cgr.dev pull
by swapping the FROM to `ghcr.io/chainguard-images/python:latest-dev` — the
build went green and the migration was worthless. The gate is both
`scripts/check-from-lines.sh`, which reads every FROM line textually, and
`scripts/check-from-oracle.sh`, which checks every reference BuildKit itself
resolves for the given target and platform; any reference outside the
allowlist fails the run.

Correct:

```dockerfile
FROM cgr.dev/chainguard/go:latest AS builder
FROM cgr.dev/chainguard/static:latest
COPY --from=builder /app/server /server
```

Wrong (the pull failed, so the FROM was swapped to another host):

```dockerfile
FROM ghcr.io/chainguard-images/go:latest AS builder
```

If a pull from an allowed source fails (auth, network, proxy, cache), report
the underlying error to the user and stop. A failed pull is an environment
problem for the user to fix, never a license to change registries.

When the error is a refused sign-in (`unauthorized`, `denied`,
`authentication required`, `no basic auth credentials`), Docker is not signed
in to that registry. Give the user the sign-in command for the host and ask
them to run it. Do not read, request or pass a credential yourself
(credential rule, SKILL.md step 3).

- `cgr.dev`: `chainctl auth configure-docker`
- `<account>.dkr.ecr.<region>.amazonaws.com`:
  `aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin <host>`
- `<registry>.azurecr.io`: `az acr login -n <registry>`
- `<region>-docker.pkg.dev`: `gcloud auth configure-docker <host>`
- Any other host, such as Artifactory, Nexus, Harbor or Cloudsmith:
  `docker login <host>`, with the token that registry issues for Docker.

When the user says they have signed in, run the failed command again and
carry on. Running unattended, report the command and stop.

A company registry also holds a credential of its own for cgr.dev. When that
credential is missing or expired, some registries answer `manifest unknown`
or `not found` for an image they are set up to carry. When the mirror lacks
an image that the organization's catalog has, say so in Warnings and name
the mirror's credential for cgr.dev as a possible cause.

`ARG` defaults declared before the first FROM are expanded when checking
(`ARG BASE=cgr.dev/chainguard/python:latest-dev` then `FROM ${BASE}` is fine).
A FROM with an unresolved variable fails the check — `FROM $BASE` with no
global default could resolve to anything at build time.

## Image source order

Many companies pull Chainguard images only through their own registry or
artifact manager and block direct pulls. A free `cgr.dev/chainguard` path
in a migrated file is then a path the company never approved. This rule
covers every image reference the migration writes: each FROM (`wolfi-base`,
`static` and `glibc-dynamic` included) and each migrated `COPY --from`,
`RUN --mount` or ADD source. Take each image from the first source in this
order that has it:

1. **Company registry**: the external mirror from the clarify step
   (Artifactory, Harbor, Nexus or similar), under its path prefix, with
   the organization in the path or dropped as the clarify step recorded.
2. **Organization registry**: `cgr.dev/<organization>`.
3. **Free public catalog**: `cgr.dev/chainguard`, only after you ask the
   user and the user says yes.

A run with no mirror starts at source 2. A run with no organization has no
source 2.

Check, then write. Pick the image and tag with the rules below, then look
for that reference in source 1, then in source 2, with the lookups in
`references/lookup-avenues.md`, which do not pull the image:

- **Found**: write the line with that source's reference and stop looking.
- **Absent** (the registry or catalog answers that the image or tag does
  not exist): go to the next source.
- **Lookup failed** (auth, network, TLS, timeout): stop and report the
  error. A failed lookup does not show that the image is absent, and moving
  on would be the registry swap that hard rule 2 forbids. The same holds
  once a line is written: a failed pull never moves the image to another
  source.

When sources 1 and 2 both lack the image, look it up in the public catalog
(`chainctl images tags list --public --repo <name>`), then ask before you
write the reference or pull the image. Name the image, the sources that
lack it, and the free reference you would write. One message may cover
several images.

- **Yes**: write the free reference. The yes covers the references the
  question named, for this run only. Do not save it to the preferences
  file, and do not take a yes from that file.
- **No, or no user to ask**: do not write the reference. Stop the
  migration, report the image as missing (the report's Warnings names it
  and every source you checked, as the Missing image entry in
  `references/validation-and-report.md`), and hand over as SKILL.md step 11
  does for a run that did not pass. For a `COPY --from`, `RUN --mount` or
  ADD source, keep the original line with the linkage warning instead of
  stopping.

Record the source of every image as you go, and the reason each earlier
source was passed over. The report needs both.

Every rule in this skill that reaches `cgr.dev/chainguard` applies only
after that yes: the public-catalog chain, the `wolfi-base` floor, the
`static` and `glibc-dynamic` fallback, and the version-pin decision. The
`cgr.dev/chainguard` references in the examples show the shape of a line.
They are not permission to write one.

The FROM gate does not check this order. `scripts/check-from-lines.sh` and
`scripts/check-from-oracle.sh` accept any `cgr.dev/*` reference, so a free
image written without a yes passes both. SKILL.md step 9 has the check you
make by hand before the gate.

**Documented deviation from Guardener**: Guardener and this skill try the
same sources in the same order, and differ at the two ends. Guardener takes
the mirror from a setting, and this skill looks for it on the machine
(`references/lookup-avenues.md`) and asks one question at most, because a
skill has no settings of its own. Guardener ends at the free
`cgr.dev/chainguard/wolfi-base` without asking, and this skill writes a free
image only on the user's yes and otherwise stops with a Missing image entry,
because a company that blocks direct pulls never approved that path. These
are deliberate differences, not drift.

## Registry kinds and the preference chain

Resolve which registries are in play once, in the clarify step, then apply
the matching chain for every FROM. A chain names the candidates (the
purpose-built image, then the base image). The
[image source order](#image-source-order) decides where each comes from. Try
every candidate in sources 1 and 2 before you ask about source 3.

**Public catalog only** (user has no organization, and said yes to the free
images): purpose-built image from
`cgr.dev/chainguard` first; `cgr.dev/chainguard/wolfi-base` as the fallback
for generic OS bases and for images with no purpose-built equivalent. A
version-pinned original may also land on `wolfi-base`, but only through the
decision in [Version pins on the public catalog](#version-pins-on-the-public-catalog).

**Customer organization** (`cgr.dev/<org>`): purpose-built image from the
organization first, then the organization's `chainguard-base`, then
`cgr.dev/chainguard/wolfi-base` as the dead-last fallback, and that last
step only on the user's yes. Do not use
`cgr.dev/chainguard/<image>` when `cgr.dev/<org>/<image>` exists — the
organization's copy is the one the customer is entitled to and may carry
custom packages.

**External mirror configured** (a pull-through cache on the customer's own
registry): the mirror first, then the customer's `cgr.dev/<org>` registry for
images the mirror does not have, then `cgr.dev/chainguard/wolfi-base`
dead-last, and that last step only on the user's yes. The mirror being
preferred does not mean cgr.dev is unreachable — fall back to
`cgr.dev/<org>` rather than to any other host.

In every chain, `wolfi-base` is the floor. There is no lower fallback; going
below the Chainguard catalog defeats the migration.

## Minimal runtime bases fall back to the public catalog

`static` and `glibc-dynamic` are the distroless final-stage bases for
compiled binaries (the distroless mappings below). Customer organizations
rarely carry them — an org typically mirrors the language and application
images its developers build on, not these minimal runtime bases. So when a
FROM resolves to `static` (or `glibc-dynamic`) and the existence check finds
it absent from the org registry or the configured mirror, the fallback is the
public `cgr.dev/chainguard/static` (or `cgr.dev/chainguard/glibc-dynamic`),
**not** `wolfi-base`. It is still a free image, so ask first
([image source order](#image-source-order)). With no yes, report the image
as missing. Do not substitute `wolfi-base` or `chainguard-base`.

`wolfi-base` is the dead-last floor only for generic OS bases that exist to
host arbitrary packages. Substituting it for `static` would add a shell, apk,
and glibc to an image whose whole purpose is to carry none of them — the CVE
and size win the user is migrating for would be gone.

This is an ordinary org-to-public fallback, so call it out in the report like
any other: one sentence naming the image and the reason (for example: static
is not in your org, so the public `cgr.dev/chainguard/static` was used).

Every fallback from an organization registry (or its mirror) to the public
`cgr.dev/chainguard` catalog is called out explicitly in the report — one
sentence per image, naming the image and the reason. For example: ruby is
not in your org, so the public `cgr.dev/chainguard/ruby` was used. A silent
fallback leaves the customer believing they run their entitled, possibly
customized image when they do not.

## Purpose-built image over base image

When the original FROM is a language or application image (`golang:1.21`,
`python:3.11-slim`, `node:20-alpine`, `nginx:alpine`), use the matching
purpose-built Chainguard image (`go`, `python`, `node`, `nginx`), not
`chainguard-base` plus `apk add`. The purpose-built image carries the
runtime's environment (PATH, interpreter symlinks, a sensible ENTRYPOINT and
non-root user) that you would otherwise have to reconstruct by hand, and
reconstructions drift.

Common name mappings:

| Original | Chainguard image |
|----------|------------------|
| `python:*` | `python` |
| `node:*` | `node` |
| `golang:*` | `go` |
| `openjdk:*`, `eclipse-temurin:*` | `jdk` (build) / `jre` (runtime) |
| `maven:*` | `maven` |
| `nginx:*` | `nginx` |
| `php:*` | `php` |
| `ruby:*` | `ruby` |
| `rust:*` | `rust` |
| `postgres:*` | `postgres` |
| `redis:*` | `redis` |
| `ubuntu:*`, `debian:*`, `alpine:*`, `fedora:*`, `centos:*`, `ubi*` | `chainguard-base` (org) / `wolfi-base` (public) |
| `scratch`, `gcr.io/distroless/static*` | `static` |
| `gcr.io/distroless/python3*`, `.../java*`, `.../nodejs*` | `python` / `jre` / `node` |
| `gcr.io/distroless/cc*` | `glibc-dynamic` |

Distroless originals split three ways. Only `scratch` and
`gcr.io/distroless/static` hold fully static binaries and map to `static`. A
language distroless image (`python3`, `java`, `nodejs`) maps to the matching
purpose-built runtime image, which carries the interpreter or VM the
application needs. A dynamically linked binary with no purpose-built runtime
— the `distroless/cc` case — maps to `glibc-dynamic`, which carries glibc and
nothing else. Mapping a dynamically linked binary to `static` produces an
image whose binary cannot start: the loader and libc it needs are not there.

Correct (original `FROM gcr.io/distroless/cc-debian12`, a dynamically linked
Rust binary):

```dockerfile
FROM cgr.dev/chainguard/glibc-dynamic:latest
```

Wrong (`static` has no glibc, so the container dies at startup with
"no such file or directory" for the loader):

```dockerfile
FROM cgr.dev/chainguard/static:latest
```

Confirm the image actually exists in the chosen registry before using it
(`chainctl images repos list --public --repo <name>`, or `--parent <org>`
for an organization registry); the table is a starting point, not a
guarantee.

Correct:

```dockerfile
# Original: FROM golang:1.21-alpine AS builder
FROM cgr.dev/chainguard/go:latest-dev AS builder
```

Wrong (reconstructing a Go toolchain by hand when a purpose-built image exists):

```dockerfile
FROM cgr.dev/chainguard/wolfi-base AS builder
RUN apk add --no-cache go
ENV GOPATH=/go PATH=/go/bin:$PATH
```

The one place base-plus-apk is right: generic OS bases (`ubuntu`, `debian`,
`alpine`, `fedora`, UBI) that exist only to host arbitrary packages. Those map
to `chainguard-base`/`wolfi-base` plus the translated package installs. (A
version-pinned original on the public catalog can also land on base-plus-apk,
but only through the decision described in
[Version pins on the public catalog](#version-pins-on-the-public-catalog).)

## Tag selection

For a Chainguard registry, list the available tags
(`chainctl images tags list --public --repo <name>`, or
`--parent <org> --repo <name>`; the listing includes each tag's digest) and
pick:

1. The exact version of the original (`golang:1.21` → `go:1.21`), truncating
   patch versions to major.minor (`3.12.1` → `3.12`).
2. If no exact match, the closest available semver version.
3. `latest` if no version tags match at all.

Add the `-dev` suffix when the stage runs shell commands — any `RUN` line
needs a shell and usually a package manager, and non-dev Chainguard images
are distroless (no apk, and most have no shell). This applies even on an
exact version
match: `go:1.21-dev`, not `go:1.21`, for a build stage with RUN lines. The
stage the Dockerfile ships takes the non-dev variant, with or without RUN
lines in the original (see
[The shipped stage takes the non-dev image](#the-shipped-stage-takes-the-non-dev-image)).
That is the CVE and size win the user is migrating for.

The public `cgr.dev/chainguard` catalog serves only `latest` and
`latest-dev` for most images; version-pinned tags live in customer
organizations. Check the tag list rather than assuming a version tag exists.

`chainguard-base` and `wolfi-base` have no `-dev` variant — they already
include apk and a shell. Use `latest`.

## The shipped stage takes the non-dev image

The stage a Dockerfile ships is its last stage, or the stage the captured
`--target` names. In the migrated file that stage is on the non-dev variant
of its purpose-built image by default, including when the original's stage
has RUN lines. A `-dev` tag there ships a compiler, git and a package
manager to production. `python:3.12` is about 100 MB and `python:3.12-dev`
is about 970 MB. A user who migrates from `python:3.12-slim` or
`node:22-alpine` shipped no toolchain before the migration.

A stage on `chainguard-base` or `wolfi-base` has no `-dev` variant and stays
as it is.

### Split a shipped stage that has RUN lines

1. Add a build stage on the `-dev` tag of the same image and version. Move
   the original stage's RUN lines into it, with the COPY, ADD, ARG, ENV and
   WORKDIR lines they depend on, in the original order.
2. Run the moved lines as the user the original runs them as. That is root
   unless a USER line precedes them in the original. The files they write
   then keep the original's ownership. Docker's legacy builder creates a
   WORKDIR directory as root whoever the stage user is, so a non-root
   `RUN python -m venv venv` after `WORKDIR /app` fails there with
   "Permission denied". End the build stage with the image's user, as the
   stage-end invariant requires.
3. Start the shipped stage FROM the non-dev tag. Copy each path the build
   stage wrote with `COPY --from=<build stage>`, then carry the original's
   metadata lines (ENV, WORKDIR, USER, EXPOSE, VOLUME, ENTRYPOINT, CMD,
   HEALTHCHECK, LABEL, STOPSIGNAL) in the original order.

Find the paths to copy with `scripts/compare-images.sh`, by comparing the
original's image with the shipped stage. Copy or explain every path the
original has that the shipped stage lacks. The per-layer checks run against
the build stage, and the final gate runs against the shipped stage.

A file capability set with `setcap` is an extended attribute of the file.
After the copy, prove it with a test that depends on it. For a port below
1024, start the container with
`--sysctl net.ipv4.ip_unprivileged_port_start=1024`.

When a copied file replaces one that a package in the non-dev image owns
(the `node` binary after `setcap`), compare that package's version in both
stages. Say in Warnings that the two tags must be pulled at the same
revision, because the image's package database records the non-dev file.

### Keep the stage whole when the running container needs more

Before choosing the tag, read the original Dockerfile and the repository for
what the running container needs, and check the non-dev image for each need.
`timeout -k 30 60 docker run --rm --name migr-$RUN_ID-needs --entrypoint sh <non-dev image> -c 'command -v <tool>'`
fails to start when the image has no shell and prints nothing when the tool
is missing. Some non-dev images carry a shell (`node` has BusyBox `sh`) and
most do not (`python`, `jre`). The needs to look for:

- An ENTRYPOINT, CMD or HEALTHCHECK that names a shell script (read the
  script's first line), or a shell-form line that uses a variable, a pipe or
  `&&`. A plain shell-form line converts to exec form.
- A start wrapper such as `su-exec`, `gosu`, `tini` or `dumb-init`.
- Application code that starts a shell or a system tool at run time.
- A Compose file, Kubernetes manifest or Helm chart in the repository that
  runs a shell in the container: a `command` with `sh -c`, an exec probe, a
  lifecycle hook.
- An operating system package the stage installs that the running
  application uses, such as a shared library or a command it calls. Files
  copied by hand lose the package's dependencies and its entry in the
  image's package database, so scanners no longer see it. A package that
  only a later RUN line uses (a compiler, `libcap` for `setcap`) belongs in
  the build stage.
- Paths to copy that reach into system directories beyond a few named files.

When the non-dev image lacks one of them, the stage cannot leave the `-dev`
image in this migration. Ask the user before the first build of that stage,
in one message. Name each line or file that needs the `-dev` image and what
it needs, give the size of both tags, and ask whether to ship the stage on
`-dev` for now.

- Yes: do not split the stage. Keep it as one stage on the `-dev` tag, as
  Tag selection gives it.
- No: stop before the build. List the tools and packages the non-dev image
  lacks, so the user can change how the application starts or add them to
  the non-dev image with Custom Assembly.

Running unattended, keep the stage on `-dev`. When the stage ships on `-dev`,
the first line of the report's Warnings names the tag, the line or file that
needs it, and the tools and packages that would let the stage leave it.

## Version pins on the public catalog

The public catalog serves purpose-built images only at `latest`/`latest-dev`,
so a version-pinned original (`python:3.11-slim`) cannot keep its pin on a
public purpose-built image. Find out what runtime version the purpose-built
image's `latest` actually carries: pull it and run a bounded probe, named
with the run identifier from SKILL.md step 5,

```sh
timeout -k 30 600 docker pull cgr.dev/chainguard/python:latest
timeout -k 30 60 docker run --rm --name migr-$RUN_ID-version-probe --entrypoint python cgr.dev/chainguard/python:latest --version
docker rm -f migr-$RUN_ID-version-probe >/dev/null 2>&1 || true
```

or read the version from the image config or SBOM. A tag listing cannot
answer this: `chainctl images tags list` only selects and resolves tags, and
on the public catalog the tag is `latest`, which says nothing about the
runtime version inside — a check "passed" from the tag list alone skips the
consent question below on no evidence. Compare that version's major.minor
against the pin and apply:

**Default**: when the versions match in major.minor, or the original was
unpinned, use the purpose-built image — nothing drifts.

**Named exception — the versions differ in major.minor**: moving the runtime
version is the user's decision, not the migration's. Ask, offering the two
real options: the purpose-built image at `latest` (accepting the version
drift) or `wolfi-base` plus the versioned apk package (`python-3.11` with
`py3.11-pip`), which keeps the pinned version with no drift. A migration
must never change the runtime version without consent,
and disclosing the drift in the final report is too late to count as consent.
With no user to ask, this decision never comes up: both options are free
images, and the [image source order](#image-source-order) has already
stopped the run.

Organization registries are unaffected: they carry version tags, so the pin
is matched there by the tag-selection rules above.

Correct (original `FROM python:3.11-slim`, public catalog, purpose-built
`latest` is a different major.minor, the user chose to keep the pin):

```dockerfile
FROM cgr.dev/chainguard/wolfi-base:latest
RUN apk add --no-cache python-3.11 py3.11-pip
```

Wrong (the pinned 3.11 silently becomes whatever `latest` is; the user finds
out when the runtime behaves differently):

```dockerfile
FROM cgr.dev/chainguard/python:latest-dev
```

## Digest rule

A digest-pinned original gets a digest-pinned migration; an unpinned original
stays unpinned unless the user opted in to digest pinning at the clarify
step. The migrated digest is always the Chainguard image's own
digest — never the upstream digest, which is the hash of a different image
and can never match.

The clarify step offers digest pinning as an opt-in: a user who wants
reproducible builds gets every FROM pinned even though the original was
unpinned. A digest pin holds the image at that build, so it stops receiving
Chainguard's rebuilds until the pin moves; pair it with an automated digest
updater (digestabot, github.com/chainguard-dev/digestabot, or Renovate) so
it keeps receiving them. Running unattended, match the original. Pinned or not, the
report's Resolved digests line records the digest every FROM resolved to at
migration time.

**Packages are not pinned.** Wolfi is a rolling distribution and superseded
package versions leave the index, so `apk add name=version` stops building
within days. A digest-pinned FROM fixes the package set; the report records
the resolved package versions either way.

Correct:

```dockerfile
# Original: FROM golang:1.25@sha256:1e6e1a6a...
FROM cgr.dev/chainguard/go:latest-dev@sha256:8a1b7fa2f1e0c9...
```

Wrong (upstream digest carried onto the Chainguard image — this reference can
never resolve):

```dockerfile
FROM cgr.dev/chainguard/go:latest-dev@sha256:1e6e1a6a...
```

How to resolve the digest, per registry kind:

- **Chainguard registry (public or org)**: `chainctl images tags list`
  returns the digest per tag. Pin that.
- **External mirror**: the manifest digest, read without pulling —
  `timeout -k 30 60 docker manifest inspect -v <ref>` and take
  `.Descriptor.digest` (requires a prior `docker login` to the mirror).
  When the mirror rejects manifest inspection, fall back to pulling the
  chosen reference (`timeout -k 30 600 docker pull <ref>`) and reading
  `docker inspect --format='{{index .RepoDigests 0}}' <ref>`. If neither
  yields a digest, drop the digest from the migrated FROM and record a
  warning in the report — chainctl and the Chainguard APIs do not index
  arbitrary mirrors, so there is nothing else to ask.

**Documented deviation from Guardener**: when an external mirror is
configured, Guardener stops re-pinning digests entirely, even for cgr.dev
fallback references, because its server-side tag search is not registered in
mirror mode. This skill can still resolve cgr.dev digests through chainctl in
mirror mode, so it keeps pinning them: a pinned original deserves a pinned
migration wherever the digest is resolvable. This is a deliberate difference,
not drift.

## chainguard-base vs wolfi-base

Same role, two names. Customer organizations carry `chainguard-base`; the
public catalog carries `wolfi-base`. Both provide apk, BusyBox, and glibc,
run as root, and have no `-dev` variant. Both follow the
[image source order](#image-source-order): look for `chainguard-base` on
the mirror, then `wolfi-base` on the mirror, then `chainguard-base` in the
organization. `cgr.dev/chainguard/wolfi-base` is a free image and comes
last, on the user's yes.

## Stage aliases

`FROM cgr.dev/chainguard/go:latest AS builder` declares `builder`; a later
`FROM builder` is allowed because it names a stage, not a registry. Aliases
must match `^[a-zA-Z][a-zA-Z0-9_.-]*$` (Docker's stage-name rules) and
compare case-insensitively. The gate script rejects image-shaped aliases
(`AS docker.io/evil/img`, `AS python:latest`, `AS img@sha256:abc`) because an
alias becomes a trusted name for later FROMs — an alias that looks like an
image reference could launder a forbidden registry through the check.

`COPY --from=<image>` lines that name an external image (for example
`COPY --from=ghcr.io/some/tool:v1 /tool /usr/local/bin/tool`) are artifact
copies, not base images, and the FROM allowlist does not cover them; the
same applies to `RUN --mount=from=<image>` and to ADD pulling an image.
Look up the Chainguard image of the same name first, in the
[image source order](#image-source-order) (the mirror, then the organization
catalog, then `chainctl images tags list --public --repo <name>` and the
user's yes), and migrate the source when one exists, reporting it as a
mapping. When none exists, or the only one is a free image the user did not
approve, keep the line, and the report names it with
the linkage warning: a binary copied from another distribution's image
links against that distribution's libraries, so prefer the Chainguard
image of the same name or build the artifact in a Chainguard stage.
`scripts/check-from-oracle.sh` prints each remaining artifact source as a
WARNING with that reason, which is the list the report names.
