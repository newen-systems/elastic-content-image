# Quickstart

## What this is

`ghcr.io/newen-systems/elastic-content` is an nginx image that serves Kibana product
docs, Security Labs and ELSER models to an Elastic stack with no internet. It listens
on port 8080 as uid 101, needs no environment variables, and fetches nothing at run
time. `deploy/kubernetes.yaml` runs it in Kubernetes. It does not install anything
into Elasticsearch or Kibana by itself: Kibana pulls from it when you press Install.

## How to use it

1. Copy the tag that matches your Kibana minor version into your registry (skip on a
   connected cluster):
   `skopeo copy --all docker://ghcr.io/newen-systems/elastic-content:9.5 docker://registry.example.com/elastic/elastic-content:9.5`
2. Open `deploy/kubernetes.yaml` and set `image:` to that copy.
3. Apply it in your stack's namespace:
   `kubectl -n elastic-stack apply -f deploy/kubernetes.yaml`
4. Add to `elasticsearch.yml` (ECK: `spec.nodeSets[].config`):
   `xpack.ml.model_repository: http://elastic-content.elastic-stack.svc:8080/models`
5. Add to `kibana.yml` (ECK: `spec.config`):
   `xpack.productDocBase.artifactRepositoryUrl: http://elastic-content.elastic-stack.svc:8080/kb`
6. In Kibana open Agent Builder, then Documentation, and install "Elastic documentation"
   and "Security labs".

You know it works when both show Installed in that page.

If it fails:
- Install fails with `no ML nodes with sufficient capacity`: give the ML node 8Gi of memory.
- Kibana cannot reach the URL: check with
  `kubectl -n elastic-stack run probe --rm -it --image=curlimages/curl -- curl -s http://elastic-content:8080/healthz`
