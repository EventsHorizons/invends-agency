# LÍNEA BASE DE INDICADORES EMPRESARIALES (BASELINE)
## Estado Real y Métricas Iniciales del Negocio

**Fecha de Medición:** 25 de Noviembre de 2026  
**Responsable:** Agente 10 (Finance & Business Analytics) y Agente 12 (Auditor)  
**Criterio:** Solo métricas verificadas en el repositorio y en la infraestructura en vivo.

---

### 1. Métricas Técnicas y de Plataforma (Comprobadas)
- **Framework:** Nuxt 4.6.3 / Vue 3.5.44 / Nitro 2.13.5 / Vite 8.3.5.
- **Módulos compilados:** 294 módulos sin errores de tipado TypeScript.
- **Rutas públicas prerenderizadas:** 25 rutas estáticas (incluyendo `/diagnostico` y 11 servicios).
- **Esquemas Schema.org activos:** Organization, ProfessionalService, BreadcrumbList, CreativeWork, Service y BlogPosting.
- **Estado de entrega de formularios:** 503 (Bloqueado por falta de `RESEND_API_KEY` en hosting).

### 2. Métricas de Posicionamiento y Tráfico (Línea Base)
- **Indexación:** Sitemap actualizado enviado; pendiente validación de cobertura en Google Search Console.
- **Páginas indexables registradas en sitemap:** 25 rutas canónicas en español y pares en inglés.
- **Keywords transaccionales mapeadas:** 20 consultas clave para Bogotá y Colombia.

### 3. Métricas Comerciales (Por Instrumentar)
- **Tasa de conversión histórica:** Desconocida (requiere conexión con `NUXT_PUBLIC_GA_ID`).
- **Número de cotizaciones enviadas al mes:** Requiere registro centralizado con el propietario.
- **Volumen de prospectos por WhatsApp:** A partir de hoy, medido mediante el evento `whatsapp_click`.
