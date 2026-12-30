# Yonathan Gutierrez Rodríguez

Systems Engineer working across backend development and cloud infrastructure.

[Portfolio](https://www.yonathangutierrez.dev/) · [Artículos en español](https://www.yonathangutierrez.dev/blog/) · [LinkedIn](https://www.linkedin.com/in/yonathan-gutierrez-rodriguez-742a32bb/) · [Leer en español](README.es.md)

## What I build

### [Kubernetes policy enforcement](https://github.com/C0rporeus/platform-governance-operator)

How do you introduce a stricter security policy without blocking every deployment on day one? My Go operator lets platform teams audit workloads, warn developers, then enforce the policy through admission webhooks.

[See a security baseline](https://github.com/C0rporeus/platform-governance-operator/blob/main/config/samples/core_v1alpha1_securitybaseline.yaml) · [Read the adoption guide](https://github.com/C0rporeus/platform-governance-operator/blob/main/docs/USER-GUIDE.md)

### [Observability for Go and Rust services](https://github.com/C0rporeus/enterprise-observability-blueprint)

I use OpenTelemetry to follow a request from a Grafana dashboard to its trace and logs. The Collector routes business metrics separately from service metrics, so teams can investigate a drop in transactions alongside changes in latency and error rates.

[Inspect the Collector configuration](https://github.com/C0rporeus/enterprise-observability-blueprint/blob/main/otelcol/config.yaml) · [Why derive metrics from spans?](https://github.com/C0rporeus/enterprise-observability-blueprint/blob/main/docs/adrs/0003-span-derived-metrics-for-red-dashboards.md)

### [A publishing platform in production](https://www.yonathangutierrez.dev/blog/)

My [Next.js frontend](https://github.com/C0rporeus/front-end) runs on Firebase Hosting. A [Go API on Cloud Run](https://github.com/C0rporeus/go-api-rest) renders articles and social previews when readers request them. I can publish a post without rebuilding the site.

One detail I care about is what happens to an image description after upload. The editor captures the original filename before storage replaces it with an ID. Authors can edit the suggested text, and the API preserves it when rendering the article.

[Editor test](https://github.com/C0rporeus/front-end/blob/main/components/UI/TiptapImages.test.ts) · [Go implementation](https://github.com/C0rporeus/go-api-rest/blob/main/src/api/services/image_alt.go)

[![Frontend CI status](https://github.com/C0rporeus/front-end/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/C0rporeus/front-end/actions/workflows/ci.yml)

## Writing in Spanish

- [Políticas como código en Kubernetes](https://www.yonathangutierrez.dev/blog/55ba8524-46fb-4076-8559-16766d9b149d/)
- [Observabilidad profunda con OpenTelemetry](https://www.yonathangutierrez.dev/blog/99862751-d8d5-4df3-8818-c022fed5770a/)
- [Probar como en producción sin tocar producción](https://www.yonathangutierrez.dev/blog/ae36a138-b51b-45df-bda8-2714a77f15f9/)

## Engineering background

My experience spans backend services, distributed systems, and production operations. In recent years, I have focused on reliability engineering and cloud-native environments, while continuing to design and maintain application code.

I work end-to-end: from application logic and API design to infrastructure provisioning, CI/CD pipelines, and production observability.

My work on payment systems and sensitive data includes API integrations, least-privilege access and encryption in transit and at rest.

**Languages** · Go, Rust, TypeScript, C#, Python<br>
**Infrastructure** · Kubernetes, AWS, Azure, GCP, Terraform, CDK, Docker<br>
**Observability** · OpenTelemetry, Jaeger, Prometheus, Grafana
