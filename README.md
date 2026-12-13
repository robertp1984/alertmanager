# alertmanager

Prometheus AlertManager with support for configuration templates.

A Docker image of [Prometheus Alertmanager](https://github.com/prometheus/alertmanager) built on
`debian:trixie-slim` and published to Docker Hub as
[`robertp22/alertmanager`](https://hub.docker.com/r/robertp22/alertmanager).
A Helm chart for Kubernetes is in [`charts/alertmanager`](charts/alertmanager) and is published to
`oci://ghcr.io/robertp1984/charts/alertmanager` (see [Kubernetes (Helm)](#kubernetes-helm)).

On startup the entrypoint copies the template directory `/etc/alertmanager.tpl` recursively to
`/etc/alertmanager`:

- `*.tpl` files are rendered with `envsubst` (e.g. `alertmanager.yml.tpl` → `alertmanager.yml`),
  replacing `${VAR}` placeholders with environment variables and secrets from the optional secrets
  file (`/secrets`),
- all other files (e.g. notification templates `*.tmpl`) are copied unchanged.

This lets you keep secrets such as Slack webhook URLs or API keys out of the config files.
Alertmanager is then started with:

```
--config.file=/etc/alertmanager/alertmanager.yml --storage.path=/alertmanager
```

## Image tags

| Tag       | Description                                   |
|-----------|-----------------------------------------------|
| `latest`  | Latest build from the `main` branch           |
| `0.35.0`  | Alertmanager version (from `ARG VERSION` in `alertmanager/Dockerfile`) |

## Usage

### Run with the default config

```sh
docker run -d --name alertmanager -p 9093:9093 robertp22/alertmanager:0.35.0
```

The AlertManager UI is available at standard URL http://localhost:9093.

### Run with config templates and secrets

1. Create a template directory, e.g. `config/`, with `alertmanager.yml.tpl` using placeholders:

   ```yaml
   route:
     receiver: slack

   receivers:
     - name: slack
       slack_configs:
         - api_url: ${SLACK_WEB_HOOK_URL}
           channel: '#alerts'
   ```

   Subdirectories and other files (e.g. `templates/slack.tmpl`) are copied as they are.

2. Create a secrets file, e.g. `secrets`, **outside** the template directory:

   ```
   # Slack
   SLACK_WEB_HOOK_URL=https://hooks.slack.com/services/SECRET-URL
   ```

3. Mount both and run:

   ```sh
   docker run -d --name alertmanager -p 9093:9093 \
     -v "$(pwd)/config:/etc/alertmanager.tpl:ro" \
     -v "$(pwd)/secrets:/secrets:ro" \
     robertp22/alertmanager:0.35.0
   ```

   The container logs `Loading secret from file with key=SLACK_WEB_HOOK_URL` and
   `Rendered: alertmanager.yml.tpl -> alertmanager.yml`, then starts with the rendered config.


Instead of a secrets file you can pass variables with `-e`, e.g.
`-e SLACK_WEB_HOOK_URL=https://hooks.slack.com/services/SECRET-URL`.

> Keep the secrets file out of the template directory, otherwise it is copied to
> `/etc/alertmanager` like any other file.

| Variable       | Default                 | Description                      |
|----------------|-------------------------|----------------------------------|
| `TPL_DIR`      | `/etc/alertmanager.tpl` | Template directory               |
| `CONF_DIR`     | `/etc/alertmanager`     | Rendered configuration directory |
| `SECRETS_FILE` | `/secrets`              | Secrets file                     |

### Run with a plain config

```sh
docker run -d --name alertmanager -p 9093:9093 \
  -v "$(pwd)/alertmanager.yml:/etc/alertmanager/alertmanager.yml:ro" \
  robertp22/alertmanager:0.35.0
```

## Kubernetes (Helm)

The chart deploys the image as a Deployment with a Service and an optional Ingress. Configuration
files are passed in through values and stored in a ConfigMap mounted at `/etc/alertmanager.tpl`, so the
entrypoint renders them exactly as described above.

### Install

From the registry:

```sh
helm install alertmanager oci://ghcr.io/robertp1984/charts/alertmanager --version 0.1.0 -f my-values.yaml
```

From the source tree:

```sh
helm install alertmanager ./charts/alertmanager -f my-values.yaml
```

Without any values the pod starts with the sample `alertmanager.yml` shipped in the image, which is
only useful for a smoke test.

### Configuration and secrets

1. Create a Secret with the values to substitute:

   ```sh
   kubectl create secret generic api-keys \
     --from-literal=SLACK_WEB_HOOK_URL=https://hooks.slack.com/services/SECRET-URL
   ```

2. Create `my-values.yaml`:

   ```yaml
   env:
     - name: SLACK_WEB_HOOK_URL
       valueFrom:
         secretKeyRef:
           name: api-keys
           key: SLACK_WEB_HOOK_URL

   config:
     files:
       alertmanager.yml.tpl: |
         route:
           receiver: slack
         receivers:
           - name: slack
             slack_configs:
               - api_url: '${SLACK_WEB_HOOK_URL}'
                 channel: '#alerts'
                 send_resolved: true
                 title: '[{{ .Status | toUpper }}] {{ .CommonLabels.alertname }}'
                 text: '{{ .CommonAnnotations.description }}'
   ```

Notes:

- File contents are stored in the ConfigMap as they are; Helm does not process them, so Alertmanager
  template syntax (`{{ ... }}`) is safe to use.
- Only `*.tpl` files are rendered with `envsubst`, and every `$` in them is treated as a variable
  reference. Put content with literal `$` into a non-`.tpl` file (e.g. `slack.tmpl`).
- ConfigMap keys cannot contain `/`, so all files land directly in `/etc/alertmanager.tpl`.
- To manage the ConfigMap yourself, set `config.existingConfigMap: <name>` instead of `config.files`.

### Ingress

The Ingress is disabled by default. Example:

```yaml
ingress:
  enabled: true
  className: nginx
  hosts:
    - host: alertmanager.example.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: alertmanager-tls
      hosts:
        - alertmanager.example.com
```

### Values

| Value                         | Default                  | Description                                                |
|-------------------------------|--------------------------|------------------------------------------------------------|
| `replicaCount`                | `1`                      | Number of pods (keep at 1, see limitations)                |
| `image.repository`            | `robertp22/alertmanager` | Image repository                                           |
| `image.tag`                   | `0.35.0`                 | Image tag (falls back to the chart `appVersion` if empty)  |
| `image.pullPolicy`            | `Always`                 | Image pull policy                                          |
| `nameOverride`                | `""`                     | Override the chart name                                    |
| `fullnameOverride`            | `""`                     | Override the full resource name                            |
| `podAnnotations`              | `{}`                     | Extra pod annotations                                      |
| `podLabels`                   | `{}`                     | Extra pod labels                                           |
| `securityContext`             | no privilege escalation, all capabilities dropped | Container security context        |
| `service.type`                | `ClusterIP`              | Service type                                               |
| `service.port`                | `9093`                   | Service port                                               |
| `service.containerPort`       | `9093`                   | Port Alertmanager listens on in the container              |
| `ingress.enabled`             | `false`                  | Create an Ingress                                          |
| `ingress.className`           | `nginx`                  | Ingress class                                              |
| `ingress.annotations`         | `{}`                     | Ingress annotations                                        |
| `ingress.hosts`               | `[]`                     | Hosts and paths                                            |
| `ingress.tls`                 | `[]`                     | TLS settings                                               |
| `resources`                   | `{}`                     | Container resource requests and limits                     |
| `livenessProbe`               | `GET /-/healthy`         | Liveness probe                                             |
| `readinessProbe`              | `GET /-/ready`           | Readiness probe                                            |
| `env`                         | `[]`                     | Environment variables (e.g. from Secrets) for `envsubst`   |
| `config.files`                | `{}`                     | Files for `/etc/alertmanager.tpl` (filename → content)     |
| `config.existingConfigMap`    | `""`                     | Use an existing ConfigMap instead of `config.files`        |
| `volumes`                     | `[]`                     | Additional pod volumes                                     |
| `volumeMounts`                | `[]`                     | Additional container volume mounts                         |
| `nodeSelector`                | `{}`                     | Node selector                                              |

### Limitations

- Run a single replica: no cluster peers are configured, so several replicas would each send every
  notification.
- No persistent storage: silences and the notification log are lost when the pod restarts.
- Pods are not restarted when the configuration changes; after `helm upgrade` run
  `kubectl rollout restart deployment/alertmanager` (the Deployment is named `<release>-alertmanager`,
  or just `<release>` when the release name already contains `alertmanager`).

### Local testing

A local values file can be kept next to the chart as `charts/alertmanager/values-local.yaml`; it is
listed in `.helmignore`, so it is never packaged:

```sh
helm upgrade --install alertmanager ./charts/alertmanager -f charts/alertmanager/values-local.yaml
```

## Build locally

With Docker Compose:

```sh
docker compose build
```

Or with plain Docker:

```sh
docker build --build-arg VERSION=0.35.0 -t robertp22/alertmanager:0.35.0 ./alertmanager
```

## Upgrading Alertmanager

1. Change `ARG VERSION` in `alertmanager/Dockerfile`.
2. Update the tag and `VERSION` arg in `compose.yaml` (for local testing only).
3. Update `appVersion` in `charts/alertmanager/Chart.yaml` and `image.tag` in
   `charts/alertmanager/values.yaml`.
4. Bump the chart `version` in `charts/alertmanager/Chart.yaml`. CI skips publishing a chart version
   that already exists in the registry, so an unchanged version is not published again.
5. Push to `main`. CI builds and publishes the new image and chart.

## CI/CD

The GitHub Actions workflow `.github/workflows/build-and-publish-artifacts.yml` runs on every push to
`main`.

The `build` job:
- reads the version from `alertmanager/Dockerfile`,
- builds the image and pushes `latest` and `<version>` tags to Docker Hub,
- generates a build provenance attestation for the image.

The `helm` job runs after `build` and:
- lints the chart with `helm lint`,
- logs in to GitHub Container Registry,
- skips the rest if the chart version from `Chart.yaml` is already published,
- packages the chart with `--app-version` set to the version from `alertmanager/Dockerfile`,
- pushes it to `oci://ghcr.io/<owner>/charts` and generates an attestation for it.

Required repository secrets: `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`. GHCR uses the built-in
`GITHUB_TOKEN`.

## Repository layout

| Path                  | Contents                                   |
|-----------------------|--------------------------------------------|
| `alertmanager/`       | Dockerfile and entrypoint of the image     |
| `charts/alertmanager` | Helm chart                                 |
| `.github/workflows/`  | CI/CD workflow                             |
| `compose.yaml`        | Local image build with Docker Compose      |
