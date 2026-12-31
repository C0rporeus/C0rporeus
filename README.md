# Yonathan Gutierrez Rodríguez

I’m a systems engineer building backend services and cloud infrastructure. Before a service goes live, I want to know **which permissions it actually needs** and how we can investigate a failure without exposing customer data.

[Portfolio](https://www.yonathangutierrez.dev/) · [Artículos en español](https://www.yonathangutierrez.dev/blog/) · [LinkedIn](https://www.linkedin.com/in/yonathan-gutierrez-rodriguez-742a32bb/) · [Leer en español](README.es.md)

## What I build

### [Kubernetes policy enforcement](https://github.com/C0rporeus/platform-governance-operator)

I built a Go operator to help teams move workloads away from running as root. Teams can audit existing workloads, warn developers at deployment time and then enforce the rule through admission webhooks. A team can tighten the policy in its namespace while the cluster-wide baseline stays in force.

[See a security baseline](https://github.com/C0rporeus/platform-governance-operator/blob/main/config/samples/core_v1alpha1_securitybaseline.yaml) · [Read the adoption guide](https://github.com/C0rporeus/platform-governance-operator/blob/main/docs/USER-GUIDE.md)

### [Observability for Go and Rust services](https://github.com/C0rporeus/enterprise-observability-blueprint)

When transaction volume drops, I start with latency and error rates in Grafana, then follow a trace to the relevant logs. The OpenTelemetry Collector routes business and service metrics separately. My goal is to make a request easy to investigate without having to log its full contents.

[Inspect the Collector configuration](https://github.com/C0rporeus/enterprise-observability-blueprint/blob/main/otelcol/config.yaml) · [Why derive metrics from spans?](https://github.com/C0rporeus/enterprise-observability-blueprint/blob/main/docs/adrs/0003-span-derived-metrics-for-red-dashboards.md)

### [A publishing platform in production](https://www.yonathangutierrez.dev/blog/)

My [Next.js frontend](https://github.com/C0rporeus/front-end) runs on Firebase Hosting. A [Go API on Cloud Run](https://github.com/C0rporeus/go-api-rest) renders articles and social previews when readers request them. I can publish a post without rebuilding the site.

An image description should last as long as the article. A signed preview URL should expire. The editor saves the description alongside the image’s permanent address, and the API generates a time-limited signature when it serves the preview. A regression test checks that editing the description keeps the signature out of the saved content.

[Editor regression test](https://github.com/C0rporeus/front-end/blob/main/components/content/AdminImages.test.tsx) · [URL signing in Go](https://github.com/C0rporeus/go-api-rest/blob/main/src/api/services/image_signing.go)

[![Frontend CI status](https://github.com/C0rporeus/front-end/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/C0rporeus/front-end/actions/workflows/ci.yml)

## Writing in Spanish

- [Una firma válida no autoriza una release](https://www.yonathangutierrez.dev/blog/07897f1b-616c-4a98-9a2e-f2aba80efba3/)
- [Políticas como código en Kubernetes](https://www.yonathangutierrez.dev/blog/55ba8524-46fb-4076-8559-16766d9b149d/)
- [Observabilidad profunda con OpenTelemetry](https://www.yonathangutierrez.dev/blog/99862751-d8d5-4df3-8818-c022fed5770a/)
- [Probar como en producción sin tocar producción](https://www.yonathangutierrez.dev/blog/ae36a138-b51b-45df-bda8-2714a77f15f9/)

## Engineering background

I work on distributed systems from API design through infrastructure provisioning, CI/CD and production operations. My work on payment systems has shaped how I design integrations, limit access to sensitive data and use encryption in transit and at rest.

In a release pipeline, I look for evidence of what was built, who authorized the deployment and which version reached production.

**Languages** · Go, Rust, TypeScript, C#, Python<br>
**Infrastructure** · Kubernetes, AWS, Azure, GCP, Terraform, CDK, Docker<br>
**Observability** · OpenTelemetry, Jaeger, Prometheus, Grafana
