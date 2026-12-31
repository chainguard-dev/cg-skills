---
name: guardener-dockerfile-migration
description: >-
  Migrates a Dockerfile onto Chainguard Containers with build verification:
  translates the file layer by layer, builds original and migrated images
  with Docker, compares packages, files, and image config, runs functional
  tests, and writes a migration report. Use when asked to migrate, convert,
  rewrite, or harden a Dockerfile to Chainguard images (cgr.dev) and Docker
  is available to verify the result; requires Docker and chainctl, and a
  full run takes five to thirty minutes of builds. Not for GitHub Actions
  workflow migrations, Helm charts or Kubernetes manifests, apko or melange
  image builds, Chainguard Libraries (language dependency) setup, or images
  that have no Dockerfile source.
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
---

# Guardener Dockerfile migration

Migrate one Dockerfile (single or multi-stage) onto Chainguard Containers,
and verify the result: the migrated image builds, keeps every FROM on an
allowed Chainguard source, runs as the user the original runs as, matches the
original's packages and configuration except where the report explains the
difference, and passes functional checks. A run whose validation gate does not pass
writes the report with the reasons and leaves the draft as
`Dockerfile.chainguard.unverified`.

The loop is translate → build → compare → test, per layer, then a final
validation gate. Builds are real execution: `docker build` runs the
Dockerfile's RUN lines locally with network access, which is why the
workflow gates the first build on the user's confirmation and never adds
credentials of its own.

Copy this checklist into your reply and tick items as you complete them:

```
- [ ] 1. Preflight passed
- [ ] 2. User confirmed the build after a summary of what it does
- [ ] 3. Build invocation captured; original built as the baseline
- [ ] 4. Org / mirror / FIPS / probe preferences clarified
- [ ] 5. Working directory created outside the build context; RUN_ID minted
- [ ] 6. File mapped: stages, package managers, referenced context files, UID and GID
- [ ] 7. Every layer translated, built, compared, and tested
- [ ] 8. Build failures fixed with the playbook (or none occurred)
- [ ] 9. FROM gate passed; stage-end USER verified
- [ ] 10. Final validation gate passed (or run marked unverified)
- [ ] 11. Report written; outputs delivered and kept out of the image; swap only on confirmation
```

## The workflow

### 1. Preflight

Run `scripts/preflight.sh <context-dir>`. If Docker is not running or
chainctl is missing or logged out, stop and relay preflight's messages to the
user: each names what is missing and links its install instructions, so the
user can install it or ask you to. Do not install anything on the skill's
initiative. Without Docker there is no verification, so do not continue with
an unverified rewrite.

### 2. Trust gate — always

Read the Dockerfile, the context's `.dockerignore`, and any
Dockerfile-specific `<name>.dockerignore` beside the Dockerfile, then
summarize in a few lines what the build does: what it fetches and what it
executes. Don't restate
that `docker build` sends the context to Docker — the user already builds
this image and knows that; focus on what runs. Get the user's confirmation before the
first build. This is not skipped for files the user says are their own —
the point is that the user sees what is about to execute, not that the file
is suspected.

### 3. Capture the build

Record the exact invocation that builds the original today: context path,
`-f`, every `--build-arg`, `--platform`, `--target`, named contexts, and any
`--secret` or `--ssh` mounts the user already passes. Build the original once
with it, under the build bound like every build in this workflow
(`timeout -k 30 1200 docker build ...`; bounds in the Time and cleanup
section). If the original does not build
locally, stop and say so — with no baseline there is nothing to compare a
migration against, and migrating blind produces exactly the unverifiable
file this skill refuses to emit.

Credential rule: never add, discover, or forward credentials on your own —
no SSH agent, no Docker socket mounts, no secrets lifted from the
environment, no `--privileged` or host-network builds. Mounts the user
supplied in the captured invocation pass through unchanged and are named in
the report.

### 4. Clarify, once

Read `~/.config/chainguard/dockerfile-migration-preferences.md` first; if it
exists, use its answers and ask only what it does not cover. The path is
deliberately agent-neutral — any agent running this skill finds the same
answers there. Then ask the rest together, in one message:

- **Organization**: resolve from `chainctl iam organizations list`. Exactly
  one → use it and say so. Several → settle it from evidence before you
  ask: first an organization that an image address in the repository
  names, then the only organization whose catalog has the image the
  original's last base image maps to (`chainctl images repos list --parent
  <org> --repo <name>`). Say which evidence chose it. Ask "which
  organization?" only when more than one is left, and with no user to ask
  and no saved answer, stop the run and report the list. Never offer or
  pick `cgr.dev/chainguard` as the default answer. None → say
  so. The run then has no organization registry, and the free public
  catalog at `cgr.dev/chainguard` is not the default. It needs the user's
  yes (hard rule 9).
- **External mirror**: does the company pull Chainguard images through its
  own registry or artifact manager? Settle it from evidence, in the order
  in Which registry does this machine pull through?
  (`references/lookup-avenues.md`), and stop at the first step that
  answers. Only step 3 asks the user. Never read or print a credential.
  1. A client's settings declare a mirror for `cgr.dev`: builds under that
     client are redirected, so keep `cgr.dev` names and say so.
  2. A company registry provably serves the organization's images, found
     through an image address in the repository or a registry the machine
     is signed in to: use it, and say how you found it.
  3. The original Dockerfile pulls its own base images from a company
     registry: ask "Your Dockerfile pulls its base images from X. Do your
     builds pull Chainguard images through it too? If so, paste the
     address of one image as your builds pull it." Work the pattern out of
     that address and check one image through it. With no user to ask,
     keep `cgr.dev` names and make this the first line of the report's
     Warnings.
  4. None of these: the run has no mirror. Do not ask. Image references
     start at `cgr.dev/<organization>`.
- **FIPS**: are FIPS images required? (FIPS variants carry a `-fips`
  suffix, e.g. `python-fips`.)
- **Probes**: run app startup and HTTP probes during validation? Binary and
  file checks always run regardless.
- **Digest pinning**: pin FROM lines to image digests? Recommended for
  reproducible builds; say whether the original is pinned, and that a pin
  holds the image at that build unless digestabot or Renovate keeps it
  current. Running unattended, match the original.

Offer to save new answers to that preferences file for later migrations;
write it only after the user confirms.

### 5. Work outside the build context

Create a temporary directory with `mkdir` + `chmod 700` **outside** the build
context for the evolving Dockerfile, report draft, build logs, and archives,
and build with `-f` pointing there. A working file inside the context gets
swept up by `COPY . .` — it contaminates the migrated image, invalidates the
comparison, and busts Docker's layer cache on every edit. Nothing is written
beside the original until step 11, and the original file is never edited.

Save a listing of the build context's files in that directory now. Delivery
lists the context again and compares the two, so a log or draft this run
left in the context is found before it reaches an image:

```sh
(cd <context> && find . -path ./.git -prune -o -type f -print | sort) > "$workdir/context-before.txt"
```

If the original Dockerfile has a sibling `<name>.dockerignore`, copy it
beside each temporary Dockerfile under the matching name
(`<temp-name>.dockerignore`) before any build. BuildKit selects the ignore
file by the name of the file passed with `-f`, ahead of the context's
`.dockerignore`, so a relocated Dockerfile without the copy loses those
rules and a file the original build excluded gets swept into the image.

Mint one run identifier alongside the directory — `RUN_ID=$(date +%s)-$$` —
and name every container this run starts `migr-$RUN_ID-<purpose>` (see Time
and cleanup bounds): two concurrent migrations sharing a fixed name would
collide, and one run's cleanup would remove the other run's container.

The docker commands in this skill carry `timeout -k 30 <seconds>`. If
preflight reported `gtimeout`, use that name in place of `timeout`; if it
reported neither, run the command without the prefix and record in the
report that builds ran without a time bound.

### 6. Map the file

List the stages, the base image and package manager per stage, and classify
every instruction: filesystem (RUN, COPY, ADD) or metadata (everything
else). Read the context files the Dockerfile references — `requirements.txt`,
`package.json`, `go.mod` — because they decide which packages the runtime
needs. Note any `pip`, `npm`, or `mvn` usage: the report gets a one-line
pointer to Chainguard Libraries for those (see
`references/package-translation.md`).

Record the UID and GID the original runs as, and whether it starts under an
assigned UID, per Keep the original's UID and GID in
`references/users-entrypoints-paths.md`. The migration keeps both.

If a base image is a deep stack with no one-line equivalent (ros,
tensorflow, a vendor image), plan the stage with
`references/complex-bases.md` before translating line by line.

List what the running container needs from its image, per The shipped stage
takes the non-dev image in `references/from-and-registry-rules.md`. The list
decides whether the stage the Dockerfile ships can leave the `-dev` image.
When it cannot, ask the user before building whether to ship that stage on
`-dev`.

### 7. Migrate layer by layer, in order, per stage

For each instruction, using `references/from-and-registry-rules.md`,
`references/package-translation.md`, and
`references/users-entrypoints-paths.md`:

- **FROM**: pick the target image and tag per the registry rules, and take
  it from the first source that has it: the mirror, then
  `cgr.dev/<organization>`, then a free `cgr.dev/chainguard` image only
  after you ask the user and the user says yes (hard rule 9). The stage
  the Dockerfile ships takes the non-dev tag. When it has RUN lines, split
  it into a `-dev` build stage and a non-dev stage, unless the running
  container needs what only `-dev` has. On the
  public catalog, when the original pins a version whose major.minor does not
  match the purpose-built image's `latest`, ask the user to choose between
  purpose-built `latest` (accepting the version drift) and `wolfi-base` plus
  the versioned apk package (no drift) — a migration must not change the
  runtime version without consent. Before you write the line, confirm the
  reference exists in that source and get its digest via the no-pull
  avenues in `references/lookup-avenues.md` — a pinned original, or a
  digest opt-in from the clarify step, means the FROM is pinned to that
  digest (hard rule 8), and the report records it either way; pull it
  (`timeout -k 30 600 docker pull <image>`) and record
  its config (`docker inspect`: user, entrypoint, cmd, env, workdir) — the
  USER discipline and the config comparison both need it.
- **RUN**: translate the package manager; validate every package name with
  `scripts/apk-lookup.sh` before building; drop `ca-certificates`; wrap
  root-needing RUNs in `USER root` … `USER <image user>` in the same block.
  In the final stage, return to the original's UID and GID instead.
  If a package is dropped, apply the internal-consistency rule.
- **COPY/ADD**: keep; fix ownership for the non-root user, except where the
  original sets ownership itself (Keep the original's UID and GID); remap
  postgres-family init-script paths. For a `COPY --from`, `RUN --mount`
  with a `from=` source, or ADD that names an external image, look up the
  Chainguard image of the same name first, in the same source order (the
  mirror, then the organization catalog, then `chainctl images tags list
  --public --repo NAME` and the user's yes), and migrate the
  source when one exists, reporting it as a mapping; when none exists,
  keep the line, and the report names it with the linkage warning from
  the artifact-copy rule in `references/from-and-registry-rules.md`.
- **Metadata**: pass through; do not add base-image defaults the original
  overrides; check CMD against a purpose-built image's ENTRYPOINT.

After each filesystem instruction or contiguous group: build the migrated
prefix, build the original prefix to the same point (cheap — step 3 warmed
the cache; both builds under the build bound), run
`scripts/compare-images.sh` on the pair, and run one focused
functional check before touching a layer that depends on this one. A build
that succeeds while a library went missing is what the compare catches and
the build does not. Record every check; step 10 reuses the record.

Prefix builds carry the captured build args, platform, contexts, and
user-supplied mounts — but not `--target` (a prefix ending before that stage
cannot resolve it; build the current stage instead). Emit only lines that
were in the last successful build.

Details, including what not to build for: `references/validation-and-report.md`.

### 8. Fix failed builds

Use `references/build-fix-playbook.md`: read the error and its surrounding
log, apply the matching fix, rebuild. A pull or auth failure is reported to
the user — it is never solved by switching to another registry. For a
refused sign-in, give the user the sign-in command
(`references/from-and-registry-rules.md`, The FROM allowlist). When `apk`
cannot reach the package host, ask the user for their package proxy
(`references/package-translation.md`).

### 9. Gate the FROMs

First read every FROM in the migrated file and confirm that each
`cgr.dev/chainguard` reference is one the user approved in this run. The
gate below accepts any `cgr.dev/*` reference, so it does not check the
image source order (hard rule 9).

Run `scripts/check-from-oracle.sh` on the migrated file with the captured
platform, target, build args, build contexts, and mirror, for example:
`timeout -k 30 1260 scripts/check-from-oracle.sh --platform <p> --target <stage> --build-arg NAME=value --build-context NAME=SOURCE --mirror <prefix> Dockerfile.chainguard <context>`
(two internal buildx calls, each bounded at 600 seconds). It checks every
base image BuildKit itself resolves against the allowlist; its OK line is
the gate. A REJECTED from it stops the run; fix the base rather than
working around the check. Then run `scripts/check-from-lines.sh` with the same
options minus the context path; it reads every FROM textually, reachable
or not, its UNVERIFIED lines go into the report's Warnings, and a
REJECTED from it stops the run too. How to source the options (the daemon
platform, one run per platform, `--build-platform` when cross-building)
is in the introduction of `references/from-allowlist-constructs.md`,
which also lists the constructs and how each check handles them. Paste
both result lines into your reply before proceeding.

Then read the last USER line of every stage (hard rule 4):

- **Build stages**: a stage that used `USER root` ends with its image's
  user.
- **Final stage**: it ends with the UID and GID that step 6 recorded for
  the original. It ends with `USER root` or `USER 0:0` only when the
  original runs as root. When the original runs as another user, a final
  stage that ends as root is a defect: fix it before step 10.

### 10. Validate — a hard gate

Build both files in full with the captured invocation (including `--target`),
each under the build bound (`timeout -k 30 1200`).
Run `scripts/compare-images.sh` on the final images, compare the image
configs field by field, and run the remaining functional tests, all per
`references/validation-and-report.md`. The gate passes only when both images
build, the comparisons were actually performed, every difference is resolved
or explained, and the mandatory tests pass. A comparison that could not be
performed fails the gate — it is not an empty diff.

When the original passed the assigned-UID start in step 6, run it on the
migrated image too (`references/users-entrypoints-paths.md`).

### 11. Report and hand over

Write `migration-report.md` in the format shown in
`references/validation-and-report.md`. If step 10 passed, copy the report
and `Dockerfile.chainguard` beside the original and offer — do not perform —
a swap of the original on the user's confirmation. When the original had a
Dockerfile-specific ignore file, deliver `Dockerfile.chainguard.dockerignore`
beside `Dockerfile.chainguard` with the same rules, so the delivered pair
builds with the same exclusions the original did. If step 10 did not pass,
copy the report and `Dockerfile.chainguard.unverified` instead, say plainly
why, and do not offer a swap. A run that stopped before every line of the
migrated file built delivers the report alone (Outcomes, same reference).

Delivery puts these files inside the build context, so a Dockerfile that
copies its whole directory copies them into the image. Before you copy
anything beside the original, follow Delivered files and the image in
`references/validation-and-report.md`.

## Hard rules

These are the rules whose violation is irreversible or silently wrong. Each
reference file carries the detail; the one-line forms:

1. **FROM allowlist**: every FROM stays on `cgr.dev/*`, the configured
   mirror, `scratch`, or a declared stage alias — a FROM that drifts
   produces an image nobody maintains, and the step-9 gate rejects it:
   `scripts/check-from-oracle.sh` decides with BuildKit's own resolution,
   and `scripts/check-from-lines.sh` advises, reporting what it cannot
   verify. The gate exists to catch mistakes in a migration; it is not a
   guarantee that a Dockerfile written to defeat it cannot pass.
2. **Never swap registries to make a pull work**: report the underlying
   error instead; a swapped registry is a migration that silently stopped
   being one.
3. **Emit only tested lines**: untested lines are where final builds die.
4. **Stage-end USER invariant**: a build stage that went `USER root` ends
   as the image user, and the final stage ends as the UID and GID the
   original runs as, root included (`references/users-entrypoints-paths.md`).
5. **Internal consistency**: a dropped package takes its ENV, ARG, symlinks,
   and invocations with it, or the file builds and lies.
6. **Never install ca-certificates**: the bundle is already in every
   Chainguard image.
7. **No credentials of your own** (step 3): user-supplied mounts pass
   through; nothing else does.
8. **Digest rule**: a pinned original, or a user who opted in at the
   clarify step, → migration pinned to the Chainguard image's own digest;
   otherwise unpinned stays unpinned; mirror digests come from
   the mirror's manifest digest (RepoDigests after a pull as the fallback)
   or are dropped with a warning
   (`references/from-and-registry-rules.md` documents the one deliberate
   deviation from Guardener here).
9. **Free images last, and only on a yes**: take every image from the
   mirror first, then `cgr.dev/<organization>`, then a free
   `cgr.dev/chainguard` image only after you ask the user and the user
   says yes. With no user to ask, stop and report the image as missing.
   The step-9 gate does not check this
   (`references/from-and-registry-rules.md`, Image source order).

When running unattended with no user to ask, prefer any real migration path
over keeping the original image, except for image sources: never write a
free `cgr.dev/chainguard` image without the user's yes (hard rule 9). The
trust gate (step 2) and the swap
confirmation (step 11) still require a human; without one, stop at the
report instead of swapping files.

## Time and cleanup bounds

Absolute bounds, one per command class: builds 20 minutes (1200 s), pulls
10 minutes (600 s), `docker save` and SBOM scans 10 minutes (600 s),
container runs and probes 60 seconds. Probes bind to 127.0.0.1 on an
ephemeral port; detached servers are stopped right after their probe.
Package-index lookups (`scripts/apk-lookup.sh`) download the apk index over
the network, so their container run gets the 10-minute bound, not the
60-second probe bound. A stalled build or a container that serves forever
would otherwise hang the run; the bound converts the hang into a reported
failure (`timeout` exits 124).

Enforcement is split by who runs the docker command. The bundled scripts
(`scripts/apk-lookup.sh`, `scripts/compare-images.sh`) bound their internal
docker calls with the `timeout` utility (`gtimeout` where that is its
installed name) and, with neither installed, run docker unbounded after one
stderr warning; preflight reports which name it found. Every docker command
the workflow itself issues —
build, pull, run, save, probe — is written with `timeout -k 30 <seconds>`
inline:

```sh
timeout -k 30 1200 docker build -t app-migrated -f "$workdir/Dockerfile.chainguard" . > "$workdir/build.log" 2>&1
timeout -k 30 600 docker pull cgr.dev/chainguard/python:latest
```

`timeout` kills only the docker client; a container the run started keeps
running daemon-side. So every container the workflow starts — a probe, a
functional check, a detached server — gets a `--name` built from the step-5
run identifier (`migr-$RUN_ID-<purpose>`), and exactly that name is removed
right after the check or after a timeout:

Correct:

```sh
timeout -k 30 60 docker run --rm --name migr-$RUN_ID-probe --entrypoint python cgr.dev/chainguard/python:latest --version
docker rm -f migr-$RUN_ID-probe >/dev/null 2>&1 || true
```

Wrong (no `--name`: when the run times out, the client dies but the
container keeps running on the daemon with nothing to remove it by. A fixed
literal name is also wrong — concurrent runs collide on it, and one run's
cleanup removes the other's container):

```sh
timeout -k 30 60 docker run --rm cgr.dev/chainguard/python:latest --version
```

Tell the user up front that a full run is five to thirty minutes of builds.
