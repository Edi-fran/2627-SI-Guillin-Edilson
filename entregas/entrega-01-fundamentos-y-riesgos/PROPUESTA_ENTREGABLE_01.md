# Propuesta Consolidada de Trabajo — Entregable No. 1
## Caso de Estudio: Institución de Educación Superior (IES), Sede Quito — caso real anonimizado

> **Estado:** ✅ **Fuentes públicas (diciembre 2026) revisadas y propuesta ejecutada**.
> **Alcance de la Entrega 01:** Secciones **1, 2 y 3** de la *Guía de Prácticas #01* (`UEA-L-UFPTI-015`).
> **Formato de trabajo:** archivos Markdown (`.md`) en el repositorio, informe en hoja membretada UEA (APA 7) y diapositivas PDF/PPTX.
> **Evidencia documental base:** [01_fuentes_primarias_web_y_rendicion_cuentas_dic2026.md](./evidencias/01_fuentes_primarias_web_y_rendicion_cuentas_dic2026.md)

---

## 1. Diagnóstico con Información Pública + Escenario Interno Generado

### 1.1 Hechos verificados en fuentes públicas 🟢 (cifras redondeadas para anonimizar)
1. **Escala:** universidad particular cofinanciada con sedes en varias provincias; unos **24 000 estudiantes de grado**, cerca de **9 300 en la sede Quito**, cerca de **1 900 en modalidad en línea** y unos **1 100 docentes** (rendición de cuentas 2024).
2. **Credencial única:** el mismo usuario y contraseña dan acceso al portal, al correo institucional, a una plataforma académica y a la red Wi-Fi; el restablecimiento se hace desde el portal.
3. **Red inalámbrica de estudiantes con 802.1X**, pero el instructivo público para Linux indica conectarse **sin certificado de CA**.
4. **Entorno virtual de aprendizaje (LMS)** con repositorio ampliado en un proveedor de nube pública.
5. **Transformación digital en curso:** CRM institucional y plataforma de empleabilidad con terceros.

### 1.2 Escenario interno generado éticamente 🟣
Respetando el principio de **no escanear ni intervenir infraestructura real**, lo no público se modela como en un campus universitario típico:
- **Red:** núcleo LAN de campus con segmentación insuficiente entre laboratorios y administración; enlace WAN único hacia la matriz.
- **Centro de datos de sede:** servidores virtualizados, BD académica y financiera, directorio de identidades y respaldos sin copia inmutable.
- **Controles débiles supuestos:** MFA no obligatorio, sin SIEM centralizado, portal sin WAF ni límite de intentos, sin anti-DDoS en matrículas.

---

## 2. Propuesta de Contenido por Sección de la Guía UEA

### Sección 1 — Caracterización del entorno y activos
- **1.1–1.2:** contexto con los ocho aspectos de la guía.
- **1.3–1.4:** **18 activos** en las 9 categorías, valorados C-I-D (1–3): **8 críticos, 8 altos, 2 medios**.
- **1.5:** diagrama inicial en **Mermaid** (dentro del `.md`), **PNG/SVG** y **Draw.io** editable, con controles existentes y ausentes.

### Sección 2 — Fundamentos, modelos y estándares
- **2.1:** los 8 conceptos aplicados a la IES.
- **2.2:** ISO/IEC 27001:2022, ISO/IEC 27002:2022, ISO/IEC 27005:2022, NIST CSF 2.0, CIS Controls v8.1 (IG2) y LOPDP.
- **2.3:** diez medidas físicas y lógicas.
- **2.4:** tabla `Activo → Amenaza → Vulnerabilidad → Impacto → Control (ISO 27002 / CIS) → NIST CSF 2.0`.

### Sección 3 — Gestión del riesgo
- **3.1:** 15 amenazas (11 lógicas y 4 físicas) clasificadas por efecto (intercepción, modificación, interrupción, generación) y casos reales (Estonia 2007, Stuxnet 2010, DDoS 2016).
- **3.2:** 8 perfiles de atacantes.
- **3.3:** matriz **5 × 5** con **18 escenarios** (3 críticos, 7 altos, 7 moderados, 1 bajo) y mapa de calor.
- **3.4:** priorización en tres horizontes (0–30 días, 1–3 meses, 3–6 meses), las cuatro estrategias (mitigar, evitar, transferir, aceptar) y plan básico de respuesta a incidentes.

**Riesgo prioritario para el video:** `R-02` ransomware (`P 4 × I 5 = 20`).

---

## 3. Productos de la Entrega

| Producto | Archivo |
| :--- | :--- |
| Informe | [`documento/INFORME_AVANCE_01_UEA.pdf`](./documento/INFORME_AVANCE_01_UEA.pdf) · [`.md`](./documento/INFORME_AVANCE_01_UEA.md) · [`.docx`](./documento/INFORME_AVANCE_01_UEA.docx) |
| Diapositivas | [`presentacion/DIAPOSITIVAS_AVANCE_01.pdf`](./presentacion/DIAPOSITIVAS_AVANCE_01.pdf) · [`.md`](./presentacion/DIAPOSITIVAS_AVANCE_01.md) · [`.pptx`](./presentacion/DIAPOSITIVAS_AVANCE_01.pptx) |
| Guion | [`guion-video/GUION_EXPOSICION_AVANCE_01.md`](./guion-video/GUION_EXPOSICION_AVANCE_01.md) |
| Evidencias | [`evidencias/`](./evidencias/) (01 a 05, Draw.io, imágenes y hoja de cálculo) |
