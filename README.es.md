# Yonathan Gutierrez Rodríguez

Soy ingeniero de sistemas. Desarrollo servicios de backend y trabajo en la infraestructura que los mantiene en producción.

[Portafolio](https://www.yonathangutierrez.dev/) · [Blog](https://www.yonathangutierrez.dev/blog/) · [LinkedIn](https://www.linkedin.com/in/yonathan-gutierrez-rodriguez-742a32bb/) · [Read in English](README.md)

## Proyectos

### [Políticas de seguridad en Kubernetes](https://github.com/C0rporeus/platform-governance-operator)

¿Cómo introducir una regla de seguridad más estricta sin bloquear todos los despliegues el primer día? Desarrollé un operador en Go que permite auditar las cargas de trabajo, advertir a los equipos y, cuando estén preparados, rechazar los despliegues que incumplan la regla.

[Ejemplo de una política](https://github.com/C0rporeus/platform-governance-operator/blob/main/config/samples/core_v1alpha1_securitybaseline.yaml) · [Guía de adopción](https://github.com/C0rporeus/platform-governance-operator/blob/main/docs/USER-GUIDE.md)

### [Observabilidad de servicios en Go y Rust](https://github.com/C0rporeus/enterprise-observability-blueprint)

Uso OpenTelemetry para seguir una petición desde un panel de Grafana hasta su traza y sus registros. El Collector separa las métricas de negocio de las de servicio. Así, cuando cae el número de transacciones, el equipo puede investigar qué ocurrió con la latencia y la tasa de errores durante ese intervalo.

[Configuración del Collector](https://github.com/C0rporeus/enterprise-observability-blueprint/blob/main/otelcol/config.yaml) · [Por qué generar métricas a partir de spans](https://github.com/C0rporeus/enterprise-observability-blueprint/blob/main/docs/adrs/0003-span-derived-metrics-for-red-dashboards.md)

### [Mi plataforma de publicación](https://www.yonathangutierrez.dev/blog/)

Firebase Hosting sirve el [frontend en Next.js](https://github.com/C0rporeus/front-end). Cuando alguien abre un artículo, la [API en Go sobre Cloud Run](https://github.com/C0rporeus/go-api-rest) genera el HTML y los metadatos para compartirlo en redes. Así puedo publicar sin recompilar el sitio.

Un detalle que me importa es qué pasa con el texto alternativo al subir una imagen. El editor toma el nombre original antes de que el almacenamiento lo sustituya por un identificador. Quien escribe puede editar la descripción sugerida y la API la conserva al generar la página.

[Prueba del editor](https://github.com/C0rporeus/front-end/blob/main/components/UI/TiptapImages.test.ts) · [Implementación en Go](https://github.com/C0rporeus/go-api-rest/blob/main/src/api/services/image_alt.go)

[![Estado de las pruebas del frontend](https://github.com/C0rporeus/front-end/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/C0rporeus/front-end/actions/workflows/ci.yml)

## Artículos

- [Políticas como código en Kubernetes](https://www.yonathangutierrez.dev/blog/55ba8524-46fb-4076-8559-16766d9b149d/)
- [Observabilidad profunda con OpenTelemetry](https://www.yonathangutierrez.dev/blog/99862751-d8d5-4df3-8818-c022fed5770a/)
- [Probar como en producción sin tocar producción](https://www.yonathangutierrez.dev/blog/ae36a138-b51b-45df-bda8-2714a77f15f9/)

## Experiencia

Trabajo con servicios de backend y sistemas distribuidos, desde el diseño de las API hasta el aprovisionamiento de infraestructura, la entrega continua y la observabilidad en producción. En los últimos años me he especializado en la fiabilidad de los servicios en la nube.

En sistemas de pagos y proyectos con datos sensibles he trabajado con integraciones de API, permisos de mínimo privilegio y cifrado en tránsito y en reposo.

**Lenguajes** · Go, Rust, TypeScript, C#, Python<br>
**Infraestructura** · Kubernetes, AWS, Azure, GCP, Terraform, CDK, Docker<br>
**Observabilidad** · OpenTelemetry, Jaeger, Prometheus, Grafana
