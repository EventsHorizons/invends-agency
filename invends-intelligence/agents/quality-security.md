# AGENTE 05 — QUALITY ASSURANCE & SECURITY
## Aseguramiento de Calidad, Pruebas y Seguridad

**Iniciativa:** Protocolos de Prueba Pre-Despliegue y Protección de Datos  
**Agente Responsable:** Agente 05 (QA & Security)  
**Objetivo:** Garantizar que ninguna funcionalidad defectuosa llegue a producción y blindar la seguridad del código y los datos de usuarios.

---

### 1. Situación Encontrada
- Ausencia previa de tests automatizados de envío para endpoints de API (`/api/contact`).
- Manejo limpio de dependencias (cero librerías vulnerables o sin mantenimiento).
- Cumplimiento de privacidad: cláusula expresa de Habeas Data bajo la Ley 1581 de 2012 de Colombia en formularios nuevos.

### 2. Evidencias
- Prueba directa contra el endpoint `/api/contact` reveló la dependencia crítica de `RESEND_API_KEY`.
- Verificación de cabeceras HTTP y compresión de activos en Nitro (`compressPublicAssets: true`).

### 3. Propuesta de Solución
- Protocolo de pase a producción de 5 pasos obligatorios:
  1. `npm run build` sin advertencias críticas.
  2. Test sintáctico de schemas Schema.org con el validador oficial.
  3. Prueba de carga y responsividad móvil en Chrome DevTools.
  4. Prueba de envío de formularios con datos de prueba (honeypot + datos reales).
  5. Aprobación del Agente 12 (Auditor).

**Estado:** Aprobado e incorporado a las directrices de ingeniería.  
**Siguiente Acción:** Configurar script de smoke-testing para validar el estado del endpoint de contacto tras cada despliegue.
