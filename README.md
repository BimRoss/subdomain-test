# subdomain-test

A tiny static page served at https://subdomain-test.makeacompany.ai — a dogfood example of building in the open: full GitHub → Docker Hub → rancher-admin GitOps → Cloudflare DNS → cert-manager pipeline for a single `index.html`.

## Stack

- `index.html` — the page.
- `Dockerfile` — `nginx:1.27-alpine` + the file. That's it.
- `.github/workflows/build.yml` — builds + pushes `geeemoney/subdomain-test:<version>` to Docker Hub on tag.
- Cluster manifests live in [`BimRoss/rancher-admin`](https://github.com/BimRoss/rancher-admin) under `admin/apps/subdomain-test/`.

## Releasing

```sh
git tag -a v0.1.0 -m "v0.1.0"
git push origin v0.1.0
# bump the image tag in rancher-admin/admin/apps/subdomain-test/deployment.yaml via PR
```
