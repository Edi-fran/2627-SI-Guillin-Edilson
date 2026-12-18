# Entrega 01 — Fundamentos, Entorno Organizacional y Gestión de Riesgos

> **Estado:** ✅ Alineada con la consigna del EVA · **Cierre:** domingo **20 de diciembre de 2026, 23:59** (Ecuador continental) · **Valor:** 10 puntos (PII–APE).
> **Caso de estudio:** **Institución de Educación Superior (IES), Sede Quito** — caso real **anonimizado**. Datos públicos 🟢 (cifras redondeadas, sin nombre ni enlaces de la institución) y datos internos 🟣 **generados** (ficticios verosímiles), siempre etiquetados.
> **Cubre:** Secciones **1, 2 y 3** de la Guía de Prácticas #01. **No incluye pruebas sobre sistemas**, como pide la consigna.
> **Estudiante:** Edilson Francisco Guillin Carrion · **Paralelo:** B · **Docente:** Gustavo Fernández · Trabajo individual.

---

## 🎥 Video del avance (5 a 7 minutos)

| Dato | Detalle |
| :--- | :--- |
| **Enlace al video** | 👉 **[PEGAR AQUÍ EL ENLACE DE TEAMS / ONEDRIVE]** *(con permiso de visualización para el docente)* |
| **Duración** | ≈ 6 min 15 s (guion de 11 láminas) |
| **Qué explica** | El caso (láminas 2–4), un riesgo prioritario (`R-02` ransomware, `NR = 20`, lámina 9) y su tratamiento (láminas 9–10) |
| **Copia local** | `guion-video/VIDEO_AVANCE_01.mp4` *(opcional; no es obligatorio subir el MP4 a GitHub)* |

> ⚠️ **Antes de enviar:** abre el enlace en una ventana de incógnito y confirma que se reproduce. Comparte el permiso con el correo del docente.

---

## 1. Índice de materiales

| Carpeta | Archivo | Descripción |
| :--- | :--- | :--- |
| 📄 `documento/` | [`INFORME_AVANCE_01_UEA.pdf`](./documento/INFORME_AVANCE_01_UEA.pdf) · [`.md`](./documento/INFORME_AVANCE_01_UEA.md) · [`.docx`](./documento/INFORME_AVANCE_01_UEA.docx) | Informe en hoja membretada UEA y formato APA 7: introducción, objetivos, desarrollo, resultados, conclusiones parciales, referencias y anexos. |
| 📊 `presentacion/` | [`DIAPOSITIVAS_AVANCE_01.pdf`](./presentacion/DIAPOSITIVAS_AVANCE_01.pdf) · [`.md`](./presentacion/DIAPOSITIVAS_AVANCE_01.md) · [`.pptx`](./presentacion/DIAPOSITIVAS_AVANCE_01.pptx) | 11 diapositivas del avance (PDF para proyectar, fuente Marp y PowerPoint editable). |
| 🎬 `guion-video/` | [`GUION_EXPOSICION_AVANCE_01.md`](./guion-video/GUION_EXPOSICION_AVANCE_01.md) | Guion cronometrado lámina por lámina (≈ 6 min 15 s). |
| 🔎 `evidencias/` | [`01_fuentes_primarias_web_y_rendicion_cuentas_dic2026.md`](./evidencias/01_fuentes_primarias_web_y_rendicion_cuentas_dic2026.md) | Levantamiento pasivo de fuentes públicas 🟢 y contexto (1.1, 1.2). |
| 🗂️ `evidencias/` | [`02_inventario_y_clasificacion_activos_cid.md`](./evidencias/02_inventario_y_clasificacion_activos_cid.md) | **18 activos** clasificados por Confidencialidad, Integridad y Disponibilidad. |
| 🗺️ `evidencias/` | [`03_diagrama_general_entorno_inicial.md`](./evidencias/03_diagrama_general_entorno_inicial.md) · [`.drawio.png`](./evidencias/diagrama_entorno_inicial_ies.drawio.png) · [`.png`](./evidencias/diagrama_entorno_inicial_ies.png) · [`.svg`](./evidencias/diagrama_entorno_inicial_ies.svg) | Diagrama inicial (Mermaid, imagen y Draw.io editable) con leyenda de procedencia. |
| 🛡️ `evidencias/` | [`04_tablas_controles_y_matriz_riesgos.md`](./evidencias/04_tablas_controles_y_matriz_riesgos.md) · [`mapa_calor_riesgos.png`](./evidencias/mapa_calor_riesgos.png) | Controles ISO/NIST/CIS, **matriz de riesgos 5×5 (18 escenarios)**, mapa de calor, priorización justificada y respuesta a incidentes. |
| 🏷️ `evidencias/` | [`05_registro_procedencia_datos.md`](./evidencias/05_registro_procedencia_datos.md) | **Qué es público y qué es generado**, con las reglas de generación. |
| 📈 `evidencias/` | [`inventario_y_matriz_riesgos.xlsx`](./evidencias/inventario_y_matriz_riesgos.xlsx) | Inventario, matriz, tabla relacional y amenazas en hoja de cálculo con fórmulas. |

Documentos de apoyo: [`PROPUESTA_ENTREGABLE_01.md`](./PROPUESTA_ENTREGABLE_01.md) (diseño del entregable).

### Diagrama general del entorno inicial

[![Diagrama general del entorno tecnológico inicial de la IES](./evidencias/diagrama_entorno_inicial_ies.png)](./evidencias/diagrama_entorno_inicial_ies.png)

Versión editable: [`diagrama_entorno_inicial_ies.drawio.png`](./evidencias/diagrama_entorno_inicial_ies.drawio.png) · [abrir en draw.io](https://app.diagrams.net/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FEdi-fran%2F2627-SI-Guillin-Edilson%2Fmain%2Fentregas%2Fentrega-01-fundamentos-y-riesgos%2Fevidencias%2Fdiagrama_entorno_inicial_ies.drawio.png).

---

## 2. Cumplimiento de la rúbrica (10 puntos)

| Criterio | Pts | Dónde se cumple | Estado |
| :--- | :-: | :--- | :---: |
| **Organización, activos y diagrama inicial** | 2 | Contexto en el informe (Resultados, sección 1); 18 activos con CID en [Evidencia 02](./evidencias/02_inventario_y_clasificacion_activos_cid.md); diagrama en [Evidencia 03](./evidencias/03_diagrama_general_entorno_inicial.md) y `.drawio.png` | ✅ |
| **Fundamentos, estándares y controles** | 1 | 8 fundamentos aplicados; ISO/IEC 27001/27002, NIST CSF 2.0 y CIS v8.1; **justificación de controles** en [Evidencia 04 §4.1](./evidencias/04_tablas_controles_y_matriz_riesgos.md) | ✅ |
| **Matriz y priorización de riesgos** | 3 | Activo, amenaza, vulnerabilidad, `P`, `I`, `NR`, nivel y **estrategia de tratamiento con plazo** ([Evidencia 04 §9](./evidencias/04_tablas_controles_y_matriz_riesgos.md)); justificación de P e I; **criterios de priorización** y hoja de ruta (§11) | ✅ |
| **Informe y evidencias** | 1 | PDF en hoja membretada UEA, APA 7, con referencias, resultados, conclusiones parciales y anexos | ✅ |
| **Diapositivas y guion** | 1 | PDF de 11 láminas y guion cronometrado coherente con la exposición | ✅ |
| **Video grabado (5–7 min)** | 1 | Explica el caso, un riesgo prioritario y su tratamiento | ⏳ *Falta pegar el enlace* |
| **Repositorio y organización** | 1 | Repositorio público; estructura `documento/`, `presentacion/`, `guion-video/`, `evidencias/` y este README | ✅ |

---

## 3. Convención de datos: público vs. generado

Este caso usa una institución real **anonimizada**. Para no presentar nada inventado como si fuera real, **cada dato lleva su procedencia**:

| Etiqueta | Significado |
| :---: | :--- |
| 🟢 | **Público verificado** (rendición de cuentas 2024 e instructivos públicos de TI; cifras redondeadas) |
| 🟣 | **Generado**: ficticio verosímil, creado para completar lo que no es público; **no describe la infraestructura real** |
| 🟢🟣 | **Mixto**: la existencia es pública, la configuración interna es generada |
| ⚪ | **Juicio del analista**: valoración CID, probabilidad e impacto |

Detalle completo en [`05_registro_procedencia_datos.md`](./evidencias/05_registro_procedencia_datos.md). **No se ejecutó ningún escaneo ni prueba** sobre sistemas reales, y se omitieron el nombre de la institución, sus enlaces, los nombres de sus sistemas y cualquier dato personal.

---

## 4. Checklist de cumplimiento con la Guía UEA

### Sección 1: Caracterización del entorno organizacional y activos
- [x] **1.1** Selección del entorno organizacional (*IES, Sede Quito, caso real anonimizado*).
- [x] **1.2** Contexto general (~9 300 estudiantes de grado en Quito, ~24 000 en total, servicios en la nube y credencial única).
- [x] **1.3** Inventario de 18 activos en las 9 categorías de la guía.
- [x] **1.4** Clasificación CID (8 críticos, 8 altos, 2 medios).
- [x] **1.5** Diagrama general inicial (Mermaid + PNG/SVG + Draw.io).

### Sección 2: Fundamentos, modelos y estándares de seguridad
- [x] **2.1** Conceptos fundamentales aplicados al caso.
- [x] **2.2** Alineación con ISO/IEC 27001/27002/27005, NIST CSF 2.0, CIS v8.1 y LOPDP.
- [x] **2.3** Diez medidas de seguridad física y lógica.
- [x] **2.4** Tabla `Activo → Amenaza → Vulnerabilidad → Impacto → Control` con subcategoría NIST.

### Sección 3: Gestión del riesgo, amenazas y vulnerabilidades
- [x] **3.1** 15 amenazas internas y externas (11 lógicas y 4 físicas) y ataques a gran escala.
- [x] **3.2** 8 perfiles de atacantes.
- [x] **3.3** Matriz `5 × 5` (3 críticos: R-01, R-02, R-04; 7 altos; 7 moderados; 1 bajo) con mapa de calor.
- [x] **3.4** Priorización justificada en tres horizontes (0–30 días, 1–3 meses, 3–6 meses), cuatro estrategias de tratamiento y respuesta a incidentes.

---

## 5. Lista final antes de entregar en el EVA

- [ ] Pegué el **enlace del video** en la sección superior de este README.
- [x] El repositorio **abre sin iniciar sesión** (probado sin sesión).
- [ ] El docente tiene **permiso de visualización** del video.
- [x] No hay contraseñas, datos personales ni información reservada en ningún archivo.
- [ ] Pegué en el EVA (campo **Texto en línea**) el enlace a esta carpeta: `https://github.com/Edi-fran/2627-SI-Guillin-Edilson/tree/main/entregas/entrega-01-fundamentos-y-riesgos`
- [ ] **Guardé y confirmé** la entrega en el EVA (sin adjuntar archivos).
