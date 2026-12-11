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

## Run it

**First time: follow [QUICKSTART.md](QUICKSTART.md)** (copy the image, apply
`deploy/kubernetes.yaml`, point Elasticsearch and Kibana at it, install).

| | |
|---|---|
| Image | `ghcr.io/newen-systems/elastic-content:<minor>` (newest) or `:<minor>-<yyyymmdd>` (fixed), `linux/amd64` |
| Tag to use | the Kibana minor version you run: Kibana installs only docs built for its own minor |
| Port | `8080/tcp`, plain HTTP |
| User | uid/gid `101`, no capabilities, runs with a read-only root filesystem |
| Environment variables | none |
| Volumes | `/tmp` must be writable (an `emptyDir` or `--tmpfs /tmp`); nothing else |
| Health | `GET /healthz` returns `200 ok`; ready in under a second |
| Size | about 800 MB |

```bash
docker run -d --name elastic-content --read-only --tmpfs /tmp -p 8080:8080 \
  ghcr.io/newen-systems/elastic-content:9.5
curl -s http://localhost:8080/healthz
```

| Setting | Value |
|---|---|
| `elasticsearch.yml` | `xpack.ml.model_repository: http://<service>:8080/models` |
| `kibana.yml` | `xpack.productDocBase.artifactRepositoryUrl: http://<service>:8080/kb` |

Then in Kibana open Agent Builder, then Documentation, and install "Elastic
documentation" and "Security labs". Elasticsearch fetches ELSER from the image the first
time it deploys the model; give the ML node 8Gi of memory.

A release is built on the 1st of every month. Each GitHub release lists the image
digest and attaches `SHA256SUMS` for the files inside. Verify where the image came from
with `gh attestation verify oci://ghcr.io/newen-systems/elastic-content:<tag> -R
newen-systems/elastic-content-image`.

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

## Refresh the content

Roll out a newer tag, then reinstall from Kibana: Agent Builder, then Documentation. The
running container never changes its content.

## License

MIT for this repository. The docs and models the image downloads are Elastic's, under
Elastic's terms.
