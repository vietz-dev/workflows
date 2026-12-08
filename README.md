# workflows

Reusable GitHub Actions workflows for vietz-dev applications.

## `deploy-images.yaml`

Push to `main`, live in the homelab. The workflow builds every image of an
app, tags it `<YYYYMMDDHHmmss>-<sha7>` (UTC commit time) and pushes it to
`ghcr.io/vietz-dev/<name>`. The last image in `images` is the **signal image**:
it is built only after all other images were pushed, and Flux watches only it.
A HMAC-signed POST to the app's Flux `Receiver` (`<app>-images` in namespace
`<app>`) then triggers the scan; Flux writes the tag into
`vietz-dev/homelab` and rolls the app out. No `latest` tag is pushed.

The cluster side (ImageRepository, ImagePolicy, ImageUpdateAutomation,
Receiver) comes from the homelab app template:
`vietz-dev/homelab` → `.agents/skills/app-golden-path/SKILL.md`.

Caller, e.g. `.github/workflows/deploy.yaml` in the app repository:

```yaml
name: Deploy

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions: {}

concurrency:
  group: deploy
  cancel-in-progress: false

jobs:
  deploy:
    permissions:
      contents: read
      packages: write # push images to ghcr.io
    uses: vietz-dev/workflows/.github/workflows/deploy-images.yaml@<commit-sha> # main
    with:
      app: myapp
      # Signal image last. Optional per image: context, file, target, build-args.
      images: >-
        [{"name": "myapp-api", "file": "apps/api/Dockerfile"},
         {"name": "myapp-web", "file": "apps/web/Dockerfile"}]
    secrets:
      flux-webhook-token: ${{ secrets.FLUX_IMAGE_WEBHOOK_TOKEN }}
```

`FLUX_IMAGE_WEBHOOK_TOKEN` is the shared token from OpenBao
`kv/infrastructure/flux/image-webhook`. Without it, or when the Receiver is
unreachable, the run still succeeds with a warning and Flux picks the image up
at its next scan (10 minutes).

Inputs: `app` (Flux namespace), `images` (JSON array), `platforms`
(default `linux/amd64`), `webhook-url` (default
`https://flux-webhook.vietz.dev`). Output: `tag`.
