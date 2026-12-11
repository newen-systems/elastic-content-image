# elastic-content-image

A rootless nginx image that serves what an air-gapped Elastic stack would otherwise
download from Elastic:

| Path | Content | Read by |
|---|---|---|
| `/kb` | bucket listing (`index.xml`) | Kibana `xpack.productDocBase.artifactRepositoryUrl` |
| `/kb/<file>` | product docs for one Kibana minor, newest Security Labs | Kibana |
| `/models/<file>` | ELSER (`elser_model_2`, `elser_model_2_linux-x86_64`) | Elasticsearch `xpack.ml.model_repository` |
| `/SHA256SUMS` | checksum of every file above | you |
| `/healthz` | `ok` | probes |

The image is static. Everything is downloaded and checked when the image is built,
and the running container fetches nothing. New content means a new build and a new
tag.

## Use the released image

A release is built every month and published as this repository's package on
ghcr.io (the Packages link on the GitHub page):

```bash
docker pull ghcr.io/<owner>/elastic-content:9.5            # newest 9.5 build
docker pull ghcr.io/<owner>/elastic-content:9.5-20261211   # one build, never moves
```

Each GitHub release lists the image digest and attaches `SHA256SUMS` for the files
inside.

## Build and test it yourself

You need podman or docker and the internet (or a proxy). Nothing else: the only base
image, `nginxinc/nginx-unprivileged`, already has curl, so there is no package mirror
to set up.

```bash
./build.sh                         # build elastic-content:9.5-local, then smoke-test it
KIBANA_MINOR=9.4 ./build.sh        # docs for another Kibana minor
SKIP_BUILD=1 ./build.sh            # test an image you already have
IMAGE=registry.example.com/elastic/elastic-content:9.5-20261211 PUSH=1 ./build.sh
```

`build.sh` runs the container the way Kubernetes does: read-only root filesystem,
uid 101, no capabilities. Then `smoke-test.sh` checks every path above, every file in
`SHA256SUMS`, and the range requests Elasticsearch uses for model weights.

Behind a proxy, export `HTTPS_PROXY` and `NO_PROXY` first. podman passes them into the
download step, and `build.sh` hands them to docker as build arguments. Neither writes
them into the image. In an enclave with a registry mirror, set `BASE_IMAGE` to the
mirrored copy of the digest the Containerfile pins.

`fetch.sh` fails the build when:

- the bucket listing is truncated;
- no product docs exist for that Kibana minor;
- a docs zip does not match the bucket's MD5 ETag;
- an ELSER `.pt` does not match the sha256 in its `metadata.json`.

## GitLab pipeline

`.gitlab-ci.yml` has no includes, so it runs on any GitLab instance:

1. **build**: buildah builds the image and pushes it as `pipeline-<id>`.
2. **test**: the image runs as a job service, and the job runs `smoke-test.sh` against
   it.
3. **release** (schedule or manual run on the default branch): skopeo copies the tested digest to
   `<minor>-<yyyymmdd>` and `<minor>`.

Merge requests and other pushes run build and test only. Add a monthly pipeline
schedule for the release cadence.

It pushes to the project's own GitLab registry with the job token, so a stock
instance needs no variables. The top of `.gitlab-ci.yml` lists the variables a site can
set: another registry and its login, a registry CA, mirrored images, a runner tag,
and the proxy.

### Runner

buildah runs rootless. It needs a runner whose job containers may create a user
namespace. Docker's default seccomp profile refuses that with
`unshare(CLONE_NEWUSER): Operation not permitted`. Any one of these works:

- a seccomp profile that allows `clone`, `unshare`, `setns`, `mount` and
  `pivot_root`, the same one rootless BuildKit needs;
- a privileged runner;
- a Kubernetes runner whose pods may use user namespaces.

If only some runners qualify, set `BUILD_RUNNER_TAG` to their tag. The test and
release jobs run on any runner.

### Run the pipeline locally

[gitlab-ci-local](https://github.com/firecow/gitlab-ci-local) runs the same jobs
with docker, with no push and no pipeline to wait for. Put registry settings in a
file such as `.gitlab-ci-local-variables.yml`, which is git-ignored. Write each `$` in
a value as `$$`.

```bash
gitlab-ci-local --privileged build test
```

The test job pulls the candidate through your local docker, so log docker in to the
registry first. On an Apple Silicon Mac, use the native arm64 buildah image. Under
Rosetta, buildah cannot re-execute itself.

## Deploy

Point the stack at the in-cluster Service. Plain HTTP is fine:

- Kibana accepts an `http://` repository URL.
- Elasticsearch accepts an `http://` model repository and checks each model's sha256
  again on import.
- The traffic stays inside the namespace, and the content is public.

```yaml
# kibana.yml
xpack.productDocBase.artifactRepositoryUrl: http://elastic-content.elastic-stack.svc:8080/kb
# elasticsearch.yml
xpack.ml.model_repository: http://elastic-content.elastic-stack.svc:8080/models
```

Run the container read-only as uid 101, with an `emptyDir` on `/tmp` (nginx writes
its pid and temp files there). Use readiness and liveness probes on `/healthz`.
Skip a startup probe: nginx serves in under a second, so the readiness probe already
covers start-up.

After rolling out a new tag, reinstall from Kibana: open Agent Builder, then
Documentation.

## License

MIT for this repository. The docs and models the image downloads are Elastic's, under
Elastic's terms.
