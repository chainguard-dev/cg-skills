# Users, entrypoints, and paths

## Contents

- [USER discipline](#user-discipline)
- [Keep the original's UID and GID](#keep-the-originals-uid-and-gid)
- [File ownership for the non-root user](#file-ownership-for-the-non-root-user)
- [Internal consistency when a package is dropped](#internal-consistency-when-a-package-is-dropped)
- [ENTRYPOINT and CMD on purpose-built images](#entrypoint-and-cmd-on-purpose-built-images)
- [Do not add base-image defaults the original overrides](#do-not-add-base-image-defaults-the-original-overrides)
- [Postgres init scripts](#postgres-init-scripts)
- [PHP and composer](#php-and-composer)

## USER discipline

Most Chainguard images run as a non-root user (usually UID 65532, named
`nonroot` in many images, `node` in the node image, and so on). Read the
actual value from the chosen image's config:

```sh
docker inspect --format='{{.Config.User}}' cgr.dev/chainguard/python:latest
```

If the value is empty, the image runs as root and no USER handling is needed.
Otherwise, every RUN that needs root (any `apk add`, most chown/chmod) gets
wrapped in the same emitted block:

```dockerfile
USER root
RUN apk add --no-cache wget
USER 65532
```

The trailing USER restores exactly what `docker inspect` returned — do not
reconstruct it from the original Dockerfile's `useradd` lines or guess a
name. A wrap without the trailing USER silently leaves every later layer, and
the final image, running as root, because `USER root` persists until changed.
When writing new USER or `--chown` values yourself, prefer the numeric UID
over the name — the UID works even where /etc/passwd is absent.

**Stage-end invariant**: however the privileged RUNs were grouped, every
stage that emitted `USER root` at any point must end with the image user
before the next FROM or end of file. If the final stage is
`FROM <alias> AS default` and the aliased stage ended as root, the default
stage inherits root — emit the USER line in the default stage too. The final
stage is the exception: it ends as the UID and GID the original runs as, root
included ([Keep the original's UID and GID](#keep-the-originals-uid-and-gid)). A
final image that runs as root when the original did not is a security
regression.

Correct:

```dockerfile
FROM cgr.dev/chainguard/nginx:latest
USER root
RUN apk add --no-cache curl
USER 65532
```

Wrong (later layers and the final image run as root):

```dockerfile
FROM cgr.dev/chainguard/nginx:latest
USER root
RUN apk add --no-cache curl
```

## Keep the original's UID and GID

The user an application runs as is part of how it behaves. Files it wrote to
a volume belong to that UID, so an image that starts as a different one
cannot write them. Some platforms, OpenShift among them, start a container
under an assigned UID in group 0, and an image has to be built for that. The
migration keeps both behaviours as the original has them.

In step 6, record three things from the baseline image:

1. **The UID and GID it runs as.** Read `User` from the baseline image's
   config. If it is a name, copy `/etc/passwd` out of the image
   (`docker create` and `docker cp`, which never run it) and record the
   numeric UID and GID.
2. **What the Dockerfile does for an assigned UID.** Look for ownership
   given to group 0 (`--chown=<uid>:0`, `chgrp -R 0`), group permissions set
   equal to the owner's (`chmod -R g=u`, `chmod -R g+rwX`), a numeric `USER`
   whose group is 0, and an entrypoint that adds a passwd entry for the
   current UID. Record each line and the paths it covers.
3. **Whether it starts under an assigned UID.** Start the baseline under a
   UID that neither image has, in group 0, and run the startup probe on it:

   ```sh
   timeout -k 30 60 docker run -d --name migr-$RUN_ID-anyuid --user 1000680000:0 <the startup probe's flags> <baseline-image>
   # run the startup probe, then remove the container
   docker rm -f migr-$RUN_ID-anyuid >/dev/null 2>&1 || true
   ```

   If the baseline starts and answers as it does under its own UID, the
   original supports an assigned UID, whether or not item 2 found the lines
   that explain it.

In step 7, keep what you recorded:

- **The final image runs as the UID and GID the original runs as, root
  included.** For a non-root original, end the final stage with
  `USER <uid>:<gid>` in place of the image user, and create the user where
  the original did (User and group creation in
  `references/package-translation.md`). For an original that runs as root
  (`User` empty, `0` or `root`), write `USER 0:0` after the final stage's
  FROM line and leave it, because most Chainguard images default to a
  non-root user. Keep what its entrypoint does about users as it is: a
  `chown` of a mounted volume, `PUID` and `PGID`, a drop to another user
  with `gosu` or `su-exec`.
- **Moving a root image to a non-root user is a change to the application.**
  It breaks volumes the original wrote, ports below 1024, and entrypoints
  that start as root to fix ownership. Treat it as the second kind of fix
  below: propose it, with what it would break for this image, and apply it
  only when the user confirms. Running unattended, keep root. Every report
  for an image kept as root carries one Warnings entry that begins
  `Proposal, not applied: run as a non-root user`, names what would have to
  change for this image (volumes, ports, the entrypoint), and says the user
  can ask for it in a follow-up run.
- **Ownership and permission lines the original wrote stay as written.**
  Keep its `--chown` values, its `chgrp` and `chmod` lines, and the paths
  they cover. Do not rewrite group 0 to the image user's group. Set
  ownership yourself, as the next section describes, only for files whose
  ownership the original left to its base image.
- **A path the Chainguard image adds gets the same treatment.** If the
  application writes to a directory that exists only in the migrated image,
  such as a different home or cache directory, give it the group and mode
  the original's writable paths have.

Correct, for an original with no USER line, which runs as root:

```dockerfile
FROM cgr.dev/chainguard/python:latest-dev
USER 0:0
RUN apk add --no-cache ffmpeg
ENTRYPOINT ["/app/run.sh"]
```

Wrong (the image now starts as UID 65532, so an entrypoint that fixes volume
ownership and then drops privileges exits at start):

```dockerfile
FROM cgr.dev/chainguard/python:latest-dev
USER root
RUN apk add --no-cache ffmpeg
USER 65532
ENTRYPOINT ["/app/run.sh"]
```

Also wrong (`USER root` adds every group the Chainguard image lists root in,
which the original process did not have):

```dockerfile
FROM cgr.dev/chainguard/python:latest-dev
USER root
```

Sometimes the original's way does not work on the Chainguard image. The
build or the start tells you: a `usermod` or `gosu` that is not there, a
`permission denied` on a path the image user owns, a passwd file the
entrypoint cannot edit. Sort the fix into one of two kinds:

- **The fix keeps the UID, the GID and what the entrypoint does.** Give a
  path the image user owns to the original's UID and GID, with the group and
  mode the original's writable paths have. Add the package that provides a
  command the entrypoint calls (`shadow` for `usermod` and `groupmod`,
  `su-exec`, `gosu`), after confirming its name with `scripts/apk-lookup.sh`.
  Add the passwd and group entries the original had. Apply the fix and name
  it in the report. Nothing changes for the person who deploys the image.
- **The fix changes the UID, the GID, a port, or what the entrypoint
  does.** For example, only the image user can run the server, or the image
  cannot switch user at start. Work out the smallest such change and what it
  means for a deployment: volumes to re-own, a security context to edit, a
  port to remap. With a user present, stop and say what the original does,
  what the Chainguard image cannot do, and what you propose. Apply it only
  when the user confirms, and record the change and the confirmation under
  Warnings. Running unattended, do not apply it. The run ends unverified,
  and the proposal is the first reason in the report.

In step 10, when item 3 passed on the baseline, run the same start on the
migrated image and record the result under Functional Tests. A start that
works in the original and fails in the migrated image fails the gate, even
when the report explains it. When the baseline does not start that way,
record under What Was Not Tested that the original does not support an
assigned UID. Do not add that support: it is a change to the application
that the user did not ask for.

## File ownership for the non-root user

Files created as root in a build stage stay root-owned in the final stage:
the non-root runtime user cannot write them, and cannot read them when the
mode bits exclude others (0600, 0700 — a 0644 file stays readable). Set
ownership at copy time rather than reasoning about mode bits:

```dockerfile
COPY --from=builder --chown=65532:65532 /app /app
```

The same applies to directories the application writes at runtime
(`mkdir -p /app/data && chown -R 65532:65532 /app/data`). "Permission
denied" at container start is almost always this.

## Internal consistency when a package is dropped

When a package has no equivalent and is dropped, the Dockerfile lines that
existed only for it must go too:

- Remove earlier `ENV` and `ARG` lines that name it.
- Remove symlinks pointing at its binaries.
- Fix or remove later RUN lines that invoke it.

A dropped package with its ENV still set produces a file that builds but
lies: later readers, and the application itself, act on paths that lead
nowhere. When placing helper binaries or symlinks of your own, put them in a
directory the target image's PATH already lists (`docker inspect` shows the
Env including PATH); a binary outside PATH works in your test command with an
absolute path and then fails in the user's entrypoint.

## ENTRYPOINT and CMD on purpose-built images

Purpose-built Chainguard images often set ENTRYPOINT to the runtime binary
(`/usr/bin/node`, `/usr/bin/python`, `java`...), not to a shell wrapper —
read the actual value from the image config rather than assuming it. When
the entrypoint is the binary, CMD values are passed as arguments to it, and
a Dockerfile written for an upstream image whose entrypoint delegates to CMD
breaks silently:

- Original: `FROM node:20-alpine` (entrypoint script delegates to CMD),
  `CMD ["npm", "start"]`
- Migrated to `cgr.dev/chainguard/node` (ENTRYPOINT `/usr/bin/node`): the
  container runs `node npm start`, and node treats `npm` as a script path.

Whenever the migrated FROM is a purpose-built image, read its ENTRYPOINT
with `docker inspect` and check it against the original file's CMD. If the
CMD is not valid arguments to the new ENTRYPOINT, fix it — default: adjust
CMD to be arguments to the entrypoint binary (`CMD ["app.js"]` under the node
entrypoint). Named exception: when the CMD runs a different program entirely
(`npm start`), reset the entrypoint instead:

```dockerfile
ENTRYPOINT []
CMD ["npm", "start"]
```

If the original Dockerfile sets no CMD and no ENTRYPOINT, it inherits the
image's — verify the inherited pair actually starts the application.

Distroless (non-dev) images have no shell, so shell-form instructions
(`CMD npm start` without brackets) cannot run at all — convert to exec form.

## Do not add base-image defaults the original overrides

When replicating the original base image's configuration (USER, ENV, WORKDIR,
CMD, ENTRYPOINT, SHELL), check the whole original Dockerfile first. If the
original sets its own CMD later, do not add a CMD "to match the base" — the
later instruction overrides it and the added line is pure noise. The same for
ENTRYPOINT, USER, WORKDIR, and SHELL. ENV is the exception: base-image
environment variables (PATH additions, `LANG`, interpreter version markers)
can be needed even when the original sets other ENV values, because ENV
replaces per key — setting one variable leaves the others standing, but
re-setting the same key replaces its whole value (a later `PATH=` wipes the
base's PATH unless it re-includes it).

## Postgres init scripts

Chainguard's postgres image — and images built on it, such as postgis and
timescaledb — reads initialization scripts from `/var/lib/postgres/initdb`,
not upstream's `/docker-entrypoint-initdb.d`. A COPY to the old path
silently no-ops: the image builds, the database starts healthy, and the
schemas and seed data are never applied. Builds and startup probes do not
catch this; only the path rewrite does.

Correct: `COPY schema.sql /var/lib/postgres/initdb/01-schema.sql`
Wrong: `COPY schema.sql /docker-entrypoint-initdb.d/01-schema.sql`

This remap applies only to the postgres family. mysql and mariadb keep
`/docker-entrypoint-initdb.d` — do not rewrite paths for those.

## PHP and composer

The Chainguard `php` image's `-dev` tags include composer. Remove separate
composer installs such as:

```dockerfile
COPY --from=composer:latest /usr/bin/composer /usr/local/bin/composer
```

Keeping the line pulls an upstream artifact the image already provides.
