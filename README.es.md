# Yonathan Gutierrez Rodríguez

Soy ingeniero de sistemas. Desarrollo servicios de backend e infraestructura en la nube. Antes de llevar un servicio a producción, quiero saber **qué permisos necesita realmente** y cómo podremos investigar un fallo sin exponer datos de los clientes.

[Portafolio](https://www.yonathangutierrez.dev/) · [Blog](https://www.yonathangutierrez.dev/blog/) · [LinkedIn](https://www.linkedin.com/in/yonathan-gutierrez-rodriguez-742a32bb/) · [Read in English](README.md)

## Proyectos

### [Políticas de seguridad en Kubernetes](https://github.com/C0rporeus/platform-governance-operator)

Desarrollé un operador en Go para ayudar a los equipos a dejar de ejecutar contenedores como `root`. Primero pueden auditar las cargas existentes, luego emitir advertencias al desplegar y finalmente exigir el cumplimiento mediante webhooks de admisión. Cada equipo puede aplicar reglas más estrictas en su namespace sin debilitar las del clúster.

[Ejemplo de una política](https://github.com/C0rporeus/platform-governance-operator/blob/main/config/samples/core_v1alpha1_securitybaseline.yaml) · [Guía de adopción](https://github.com/C0rporeus/platform-governance-operator/blob/main/docs/USER-GUIDE.md)

### [Observabilidad de servicios en Go y Rust](https://github.com/C0rporeus/enterprise-observability-blueprint)

Cuando baja el volumen de transacciones, reviso la latencia y la tasa de errores en Grafana. Después sigo una traza hasta los registros de la petición. El Collector de OpenTelemetry separa las métricas de negocio de las de servicio. Mi objetivo es poder investigar una petición sin tener que registrar todo su contenido.

[Configuración del Collector](https://github.com/C0rporeus/enterprise-observability-blueprint/blob/main/otelcol/config.yaml) · [Por qué generar métricas a partir de spans](https://github.com/C0rporeus/enterprise-observability-blueprint/blob/main/docs/adrs/0003-span-derived-metrics-for-red-dashboards.md)

### [Mi plataforma de publicación](https://www.yonathangutierrez.dev/blog/)

Firebase Hosting sirve el [frontend en Next.js](https://github.com/C0rporeus/front-end). Cuando alguien abre un artículo, la [API en Go sobre Cloud Run](https://github.com/C0rporeus/go-api-rest) genera el HTML y los metadatos para compartirlo en redes. Así puedo publicar sin recompilar el sitio.

El texto alternativo de una imagen debe durar tanto como el artículo. La URL firmada de la vista previa debe caducar. El editor guarda la descripción junto a la dirección permanente de la imagen y la API genera una firma temporal al servir la vista previa. Una prueba de regresión verifica que al editar la descripción la firma quede fuera del contenido guardado.

[Prueba de regresión del editor](https://github.com/C0rporeus/front-end/blob/main/components/content/AdminImages.test.tsx) · [Firma de URL en Go](https://github.com/C0rporeus/go-api-rest/blob/main/src/api/services/image_signing.go)

[![Estado de las pruebas del frontend](https://github.com/C0rporeus/front-end/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/C0rporeus/front-end/actions/workflows/ci.yml)

## Artículos

- [Una firma válida no autoriza una release](https://www.yonathangutierrez.dev/blog/07897f1b-616c-4a98-9a2e-f2aba80efba3/)
- [Políticas como código en Kubernetes](https://www.yonathangutierrez.dev/blog/55ba8524-46fb-4076-8559-16766d9b149d/)
- [Observabilidad profunda con OpenTelemetry](https://www.yonathangutierrez.dev/blog/99862751-d8d5-4df3-8818-c022fed5770a/)
- [Probar como en producción sin tocar producción](https://www.yonathangutierrez.dev/blog/ae36a138-b51b-45df-bda8-2714a77f15f9/)

## Experiencia

Trabajo con sistemas distribuidos, desde el diseño de las API hasta el aprovisionamiento de infraestructura, la entrega continua y la operación en producción. Mi experiencia en sistemas de pagos influye en cómo diseño las integraciones, limito el acceso a datos sensibles y aplico el cifrado en tránsito y en reposo.

En cada despliegue me interesa que quede constancia de qué se compiló, quién autorizó el cambio y qué versión llegó a producción.

**Lenguajes** · Go, Rust, TypeScript, C#, Python<br>
**Infraestructura** · Kubernetes, AWS, Azure, GCP, Terraform, CDK, Docker<br>
**Observabilidad** · OpenTelemetry, Jaeger, Prometheus, Grafana
