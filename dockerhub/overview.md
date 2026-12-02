# ingress-nginx controller — security-patched build

**Unofficial** build of the [ingress-nginx](https://github.com/kubernetes/ingress-nginx) controller **v1.15.1**
(the last official release) with security fixes backported after the upstream project was retired.

> ⚠️ **The upstream `kubernetes/ingress-nginx` project is retired** and gets no more releases or security fixes
> ([announcement](https://www.kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/)). This image is meant
> to keep existing deployments safe while you migrate to a maintained controller (for example a
> [Gateway API](https://gateway-api.sigs.k8s.io/guides/) implementation). It is not affiliated with or
> endorsed by the Kubernetes project, F5/NGINX or SUSE/Rancher.

## Tags

| Tag | Based on | Digest |
|---|---|---|
| `v1.15.3` | `v1.15.2` rebuilt with Alpine fixes (`libxml2` 2.13.9-r2) | `sha256:d29f2c90e681dbdf522ca490778cb8a03aa26324aada49d7f56a316ed08dab3a` |
| `v1.15.2` | ingress-nginx v1.15.1 + security patches | `sha256:94aae840697d408f0932cb30e9dd9a1ed4cd6b554b0e42d2bfd7ca96eebe3936` |

Platform: `linux/amd64` only. There is no `latest` tag: always pin a version, ideally by digest.

## What's included

- **NGINX 1.27.1 with the "NGINX2Root" fixes** from nginx 1.30.7 (November 2026), backported by hand:
  CVE-2026-123007 (HTTP/2 flow control memory corruption, RCE), CVE-2026-123633, CVE-2026-121810,
  CVE-2026-123634, CVE-2026-118899, CVE-2026-125283, CVE-2026-120967, CVE-2026-123640 and CVE-2026-113425.
- **15 earlier 2026 nginx CVE fixes**, aligned with the SUSE/Rancher fork (`rancher/ingress-nginx`).
- **Go 1.26.11**, **OpenTelemetry Go 1.47.0** (CVE-2026-128085) and **`golang.org/x/net` 0.62.0**
  (2 critical and 7 high CVEs fixed).
- Base OS: Alpine 3.23.8.

`nginx -V` reports `1.27.1`. That is expected: the fixes are applied as patches on top of 1.27.1, the
version ingress-nginx v1.15 was built and tested with.

## Usage

Drop-in replacement for `registry.k8s.io/ingress-nginx/controller:v1.15.1`. With the official Helm chart:

```bash
helm upgrade --install ingress-nginx ingress-nginx \
  --repo https://kubernetes.github.io/ingress-nginx \
  --namespace ingress-nginx --create-namespace \
  --set controller.image.registry=docker.io \
  --set controller.image.image=hikohitokiri/ingress-nginx-controller \
  --set controller.image.tag=v1.15.3 \
  --set controller.image.digest=sha256:d29f2c90e681dbdf522ca490778cb8a03aa26324aada49d7f56a316ed08dab3a
```

Or point an existing Deployment at the new image:

```bash
kubectl -n ingress-nginx set image deployment/ingress-nginx-controller \
  controller=docker.io/hikohitokiri/ingress-nginx-controller:v1.15.3@sha256:d29f2c90e681dbdf522ca490778cb8a03aa26324aada49d7f56a316ed08dab3a
```

Configuration (ConfigMap, annotations, flags) is unchanged from v1.15.1. See the
[official documentation](https://kubernetes.github.io/ingress-nginx/).

## Security status

Docker Scout result for `v1.15.3`: 1 critical, 1 high, 4 medium, 1 low. **No CVEs with a fix available.**

The remaining findings are Alpine packages with no fixed version published yet, and none of them is
loaded with the default configuration (the rest are medium/low in `patch`, `nghttp2`, `busybox` and `libxml2`):

| Package | CVE | When it is used |
|---|---|---|
| `grpc` | CVE-2026-33186 (critical) | Likely a false positive: it is a gRPC-Go server bug. The C++ library is only loaded with `enable-opentelemetry` |
| `protobuf` | CVE-2026-0994 (high) | Only with `enable-opentelemetry` |

Full reports (Markdown, SARIF) and a comparison with the SUSE image:
[security/scans](https://github.com/hitokiri/ingress-nginx/tree/main/security/scans).

## Verification

- Patches applied cleanly on the nginx 1.27.1 source and compared against the SUSE/Rancher patch set.
- Unit tests: 67 packages OK, 0 failures.
- Tested on a k3s cluster: HTTP/1.1, HTTP/2, TLS 1.3, large HTTP/2 uploads and 50 parallel HTTP/2
  requests, with no errors in the logs.
- **Not yet run:** the full upstream e2e suite. Test in staging before rolling out to production.

## Temporary mitigation

If you cannot upgrade yet, disabling HTTP/2 in the controller ConfigMap mitigates CVE-2026-123007
and CVE-2026-123633:

```yaml
data:
  use-http2: "false"
```

## Source and details

- Source code: <https://github.com/hitokiri/ingress-nginx>
- Patch details, tests and build steps: [SECURITY-PATCH-NGINX2ROOT.md](https://github.com/hitokiri/ingress-nginx/blob/main/SECURITY-PATCH-NGINX2ROOT.md)
- License: [Apache 2.0](https://github.com/hitokiri/ingress-nginx/blob/main/LICENSE), same as upstream.
  NGINX is distributed under the [2-clause BSD license](https://nginx.org/LICENSE).
