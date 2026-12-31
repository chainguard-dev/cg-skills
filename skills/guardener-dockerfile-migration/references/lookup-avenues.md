# Lookup avenues

Every data question the migration asks, with one default command and one
named exception. The skill's rules all live in this directory; only data —
package indexes, image configs, tag lists, SBOMs — comes from the network.

## Contents

- [Does package X exist? What provides binary or library Y?](#does-package-x-exist-what-provides-binary-or-library-y)
- [Does image X exist in a Chainguard registry, and which tags?](#does-image-x-exist-in-a-chainguard-registry-and-which-tags)
- [Which registry does this machine pull through?](#which-registry-does-this-machine-pull-through)
- [Does image X exist on the external mirror, and what is its digest?](#does-image-x-exist-on-the-external-mirror-and-what-is-its-digest)
- [What is an image's user, entrypoint, cmd, env, workdir?](#what-is-an-images-user-entrypoint-cmd-env-workdir)
- [Debian or Fedora package name to Wolfi name?](#debian-or-fedora-package-name-to-wolfi-name)
- [Compare two images?](#compare-two-images)
- [Org tokens](#org-tokens)

## Does package X exist? What provides binary or library Y?

Default: `scripts/apk-lookup.sh`, which runs apk inside a Chainguard
container against the same index the migrated build will use:

```sh
scripts/apk-lookup.sh exact shadow            # exact name, exit 1 if absent
scripts/apk-lookup.sh exact curl git jq       # batch: one container run
scripts/apk-lookup.sh search openblas         # substring search
scripts/apk-lookup.sh cmd useradd             # which package provides a binary
scripts/apk-lookup.sh so libssl.so.3          # which package provides a library
scripts/apk-lookup.sh --org example-org exact mypkg   # org index, authenticated
```

The public index (apk.cgr.dev/chainguard) needs no auth. An organization
index needs a token — the script mints and passes it itself; see
[Org tokens](#org-tokens).

Exception: when the agent has the cg-apk MCP server
(`cg-apk:search_packages`), use it for name lookups. It has no
provides-search, so `cmd:` and `so:` questions still go through the script.

If Docker cannot run a lookup container at all, the lookup has failed —
report the environment problem (Docker worked at preflight and broke since)
instead of answering from another source. A package list from anywhere but
the build's own index can disagree with what the build will actually see.

## Does image X exist in a Chainguard registry, and which tags?

Default: chainctl. Tag listings include the digest per tag, which is what the
digest rule pins.

```sh
chainctl images repos list --public --repo python     # does the repo exist (public catalog)
chainctl images tags list --public --repo python      # tags + digests (public catalog)
chainctl images repos list --parent example-org --repo python   # org catalog
chainctl images tags list --parent example-org --repo python
```

Exception: the cg-oci MCP server (`cg-oci:list_tags`, `cg-oci:get_config`)
when present. Prefer single-image lookups over unbounded catalog listings in
either avenue — enumerate a specific repo's tags, not the whole org.

Neither avenue pulls the image. For the image source order
(`references/from-and-registry-rules.md`): a listing that includes the tag
means the registry has the reference, and an empty or not-found answer
means it lacks it. A command that fails for another reason (auth, network)
is a failed lookup: stop and report the error.

## Which registry does this machine pull through?

The clarify step settles whether the company pulls Chainguard images through
its own registry, and asks the user only when the evidence here runs out.
The answer is source 1 of the image source order
(`references/from-and-registry-rules.md`). That section lists every source
by priority: the company registry, then `cgr.dev/<organization>`, then a
free `cgr.dev/chainguard` image on the user's yes.
Work through the subsections in order and stop at the first that gives an
answer. The commands below print names and addresses only. They are the
only way you open the clients' settings files. Do not `cat` one, do not read
one with a file tool, do not print another key, and do not call a credential
helper: the files' other fields and the helpers return credentials
(credential rule, SKILL.md step 3).

### A mirror declared for cgr.dev

Three clients let an administrator declare a mirror for any registry. Each
then redirects its own pulls of `cgr.dev/...` to the mirror, so a company
that builds with that client keeps `cgr.dev` names in its Dockerfiles. This
skill builds with Docker, whose default builder does not read these files,
so its own builds still pull from `cgr.dev`. Record the declared mirror in
the report. Run the command for each file that exists:

```sh
# Podman, Buildah, Skopeo: $HOME/.config/containers/registries.conf, else /etc/containers/registries.conf
grep -A 8 -E '^[[:space:]]*(prefix|location)[[:space:]]*=[[:space:]]*"cgr\.dev' "$HOME/.config/containers/registries.conf"
# containerd: one folder per upstream registry
grep -o -E '^[[:space:]]*\[host\."[^"]+"\]' /etc/containerd/certs.d/cgr.dev/hosts.toml
# BuildKit: /etc/buildkit/buildkitd.toml, or $HOME/.config/buildkit/buildkitd.toml when rootless
grep -A 3 -F '[registry."cgr.dev"]' /etc/buildkit/buildkitd.toml
```

The mirror's address is the `location` under `[[registry.mirror]]`, the URL
in a `[host."..."]` name, or an entry of `mirrors = [...]`. A file that is
missing, or that does not name `cgr.dev`, declares nothing. Docker's daemon
setting `registry-mirrors` mirrors Docker Hub only, so it never declares a
mirror for `cgr.dev`.

### The registries the machine is signed in to

Docker's client configuration is `config.json` in the folder that the
`DOCKER_CONFIG` variable names, or in `~/.docker` when the variable is not
set. Some build hosts and CI runners set it, so check the variable before
you choose the path. Then print the names under `auths` and `credHelpers`,
and do the same for Podman's file when it exists:

```sh
printenv DOCKER_CONFIG
jq -r '(.auths // {}) + (.credHelpers // {}) | keys[]' "${DOCKER_CONFIG:-$HOME/.docker}/config.json"
jq -r '(.auths // {}) + (.credHelpers // {}) | keys[]' "$HOME/.config/containers/auth.json"   # Linux: "$XDG_RUNTIME_DIR/containers/auth.json"
```

Then act on the outcome:

- **It prints names**: leave out `cgr.dev` and every host that ends in
  `.cgr.dev`, which are sources 2 and 3 of the image source order. Leave
  out the public registries too (`docker.io`, `index.docker.io`, `ghcr.io`,
  `quay.io`, `gcr.io`, `registry.k8s.io`, `public.ecr.aws`,
  `mcr.microsoft.com`). Keep the rest as candidates for the next check,
  and name them in the report.
- **It prints nothing, or the file does not exist**: there are no signed-in
  candidates.
- **`jq` is not installed** (`command -v jq` prints nothing): do not read
  the file another way. There are no signed-in candidates.

Some names say which product they are, which helps you word the report:

| Name | Product |
|---|---|
| `<account>.dkr.ecr.<region>.amazonaws.com` | Amazon ECR |
| `<location>-docker.pkg.dev` | Google Artifact Registry |
| `<name>.azurecr.io` | Azure Container Registry |
| `<name>.jfrog.io` | JFrog Artifactory, hosted |
| `docker.cloudsmith.io` | Cloudsmith |
| any other name | A self-hosted registry such as Artifactory, Nexus or Harbor |

A name from this list is only a candidate. It gives the host and not the
path, and the same product serves one image at different paths.

### A company registry that serves the same image

A registry is the mirror when it serves the organization's image under some
path. Prove that without asking:

1. Collect candidates. From the repository, take every image address in a
   Dockerfile (`FROM`, `COPY --from`), a Compose file, a Kubernetes
   manifest, Helm values or a CI file that sits on a registry other than
   `cgr.dev` and the public ones above. Each leading part of its path is a
   candidate prefix: `acme.jfrog.io/cgr-private/team/app` gives
   `acme.jfrog.io/cgr-private/team`, `acme.jfrog.io/cgr-private` and
   `acme.jfrog.io`. Each signed-in name is a candidate too, as a prefix with
   no path, which covers a registry that serves each repository on its own
   hostname or port.
2. Pick the image to test: the Chainguard image and tag that the original's
   last base image maps to.
3. For each candidate, longest first and at most six, look the image up
   through it (next section) in both shapes:
   - `<prefix>/<organization>/<image>:<tag>`. Found: the candidate is the
     mirror, and the organization stays in the path.
   - `<prefix>/<image>:<tag>`. Found is not enough here, because a mirror
     of Docker Hub also has a `python`. Look up
     `cgr.dev/<organization>/<image>:<tag>` with the same command and
     compare the digests. Equal: the candidate is the mirror, and the
     organization is dropped.

A candidate that answers not found, `unauthorized` or `denied` is not
proven. Go to the next one. These lookups are guesses, so a refusal here is
not an error to report. A mirror that has cached an older build of the tag
fails the digest comparison, and the run then goes on as if it had found no
mirror.

When no candidate is proven, look at where the original Dockerfile pulls its
own base images from. A company registry there is the evidence that
`cgr.dev` names may not pull on the company's build network, and the one
case in which SKILL.md step 4 asks the user.

### From one image address to the mirror's pattern

An image address, proven above or pasted by the user, shows the pattern.
Chainguard's pull-through guides show two shapes:

- **The organization stays in the path**:
  `acme.jfrog.io/cgr-private/<organization>/python`,
  `harbor.acme.example/cgr-proxy/<organization>/python`,
  `us-central1-docker.pkg.dev/<project>/chainguard-pull-through/<organization>/python`.
- **The organization is dropped**: `acme.jfrog.io/cgr-private/python`,
  `<account>.dkr.ecr.<region>.amazonaws.com/cg-ecr/python`.

Split the address at the image's name, the last path segment before the tag
or digest:

- The segment before it is the organization's name, or `chainguard` for the
  free catalog: everything before that segment replaces `cgr.dev`.
- Otherwise: everything before the image's name replaces
  `cgr.dev/<organization>`.
- The image's name is not a Chainguard image name: the company renames or
  rebuilds its images, and no pattern maps them. Ask which internal image
  stands for each Chainguard image the migration needs.

The part you kept is the mirror prefix for the FROM gate. Check it before
you write a line: look up the first base image the migration needs through
the mirror (next section). Record the prefix, and whether the organization
stays in the path, with the other answers.

## Does image X exist on the external mirror, and what is its digest?

Default: a manifest inspection, which answers existence and digest in one
bounded call without pulling any layers. It requires a prior `docker login`
to the mirror.

```sh
timeout -k 30 60 docker manifest inspect my-corp.example.io/chainguard-remote/python:latest-dev >/dev/null && echo exists
timeout -k 30 60 docker manifest inspect -v my-corp.example.io/chainguard-remote/python:latest-dev
```

Read the outcome before you write the line
(`references/from-and-registry-rules.md`, Image source order). These
outcomes are for the mirror once the clarify step has settled it. A
candidate still being tested follows A company registry that serves the
same image, where a refusal only means the candidate is not proven:

- **Exit 0**: the mirror has the reference.
- **The registry answers that the manifest does not exist** (for example
  `manifest unknown`, `not found`, `no such manifest`): the mirror lacks
  it. Go to the next source.
- **Anything else** (`unauthorized`, `denied`, a TLS or network error, exit
  124 from the bound): the lookup failed. Stop and report the error. Some
  registries answer `unauthorized` or `denied` for an image they do not
  carry, so ask the user which it is, and give them the sign-in command
  for the host (`references/from-and-registry-rules.md`, The FROM
  allowlist). With no user to ask, stop. The one exception is a mirror that
  rejects manifest inspection itself, which has the fallback below.

The digest to pin is the manifest digest — `.Descriptor.digest` in the
verbose output (for a multi-platform reference, the descriptor whose
platform matches the build).

Fallback, when the mirror rejects manifest inspection (some registries
disable the endpoints it uses): pull and read RepoDigests.

```sh
timeout -k 30 600 docker pull my-corp.example.io/chainguard-remote/python:latest-dev
docker inspect --format '{{index .RepoDigests 0}}' my-corp.example.io/chainguard-remote/python:latest-dev
```

The pull runs under the workflow's 10-minute pull bound; `docker inspect`
reads local metadata and needs no bound.

If neither avenue yields a digest, drop the digest from the migrated FROM
and record a warning. There is no other exception: chainctl and the
Chainguard MCP servers do not index arbitrary mirrors, so asking them
about a mirror path returns nothing useful. For Chainguard registries
(public or org), `chainctl images tags list` stays the default — the tag
listing already carries the digest.

## What is an image's user, entrypoint, cmd, env, workdir?

Default: pull and inspect.

```sh
timeout -k 30 600 docker pull cgr.dev/chainguard/python:latest
docker inspect --format '{{json .Config}}' cgr.dev/chainguard/python:latest
```

The `.Config` object carries User, Env (including PATH), Entrypoint, Cmd,
WorkingDir, ExposedPorts, Volumes, Labels, and Shell — everything the
config comparison and the USER discipline need.

Exception: `cg-oci:get_config` when the MCP server is present, which answers
without pulling the image.

## Debian or Fedora package name to Wolfi name?

Default: the Debian/Fedora/Alpine name tables and the Wolfi rename patterns
(`python3-X` → `py3-X`, `X-devel` → `X-dev`, and the rest), confirmed with
`scripts/apk-lookup.sh` — the table proposes, the index disposes.

No named exception; confirm every candidate name with
`scripts/apk-lookup.sh`.

## Compare two images?

Default, and only avenue: `scripts/compare-images.sh <original> <migrated>`.
It inventories packages via an SBOM scan (syft binary if installed, else a
syft container over a `docker save` archive) and files and shared libraries
via `docker create` + `docker export` — it never executes anything inside
either image, because distroless runtime images have no shell to execute
with. If no scanner path works, the script exits non-zero and says the
comparison was not performed; treat that as a failed gate, never as "no
differences".

## Org tokens

An organization's apk index requires auth. Mint a short-lived token and pass
it as an environment variable:

```sh
HTTP_AUTH="basic:apk.cgr.dev:user:$(chainctl auth token --audience apk.cgr.dev)"
```

`apk-lookup.sh --org <org>` does exactly this and exports HTTP_AUTH into the
lookup container's environment. Never echo the token, never write it to a
file, never put it on a command line where other processes can read it —
passing it as an inherited environment variable to `docker run` via
`-e HTTP_AUTH` (value taken from the environment, not the command line)
keeps it out of process listings.
