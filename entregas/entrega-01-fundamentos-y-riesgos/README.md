# Entrega 01 — Fundamentos, entorno organizacional y gestión de riesgos

**Universidad Estatal Amazónica · Seguridad Informática (UEA-L-UFPTI-015) · Guía de Prácticas #01, secciones 1, 2 y 3**

| Dato | Detalle |
| :--- | :--- |
| Estudiante | Edilson Francisco Guillin Carrion (trabajo individual) |
| Paralelo | B |
| Docente | Gustavo Fernández |
| Caso de estudio | **Institución de Educación Superior (IES), Sede Quito** — caso real anonimizado, con información pública y un modelo interno generado |
| Cierre | Domingo 20 de diciembre de 2026, 23:59 |

> **Nota ética.** Caso real anonimizado: se omiten el nombre de la institución, sus enlaces y los nombres de sus sistemas, y las cifras públicas se redondean. Las fuentes públicas se identifican como F1–F7 y el autor conserva sus enlaces para el docente. Toda la configuración interna (red, servidores, controles y vulnerabilidades) es un **modelo generado** con fines académicos: no describe la infraestructura real ni afirma que la institución tenga esas debilidades. No se realizaron escaneos, pruebas ni accesos a sus sistemas, y no se usaron datos personales.

## 🎥 Video de la exposición (5 a 7 minutos)

**[PEGAR AQUÍ EL ENLACE DE ONEDRIVE O TEAMS]**

Permiso de visualización concedido al docente. Explica el caso, el riesgo prioritario R-02 (ransomware, NR 20) y su tratamiento.

## Índice de materiales

| Carpeta | Archivo | Contenido |
| :--- | :--- | :--- |
| `documento/` | [INFORME_AVANCE_01.pdf](./documento/INFORME_AVANCE_01.pdf) · [.docx](./documento/INFORME_AVANCE_01.docx) | Informe en hoja membretada UEA y formato APA 7: introducción, objetivos, desarrollo, resultados, conclusiones parciales, referencias y anexos |
| `presentacion/` | [DIAPOSITIVAS_AVANCE_01.pdf](./presentacion/DIAPOSITIVAS_AVANCE_01.pdf) · [.pptx](./presentacion/DIAPOSITIVAS_AVANCE_01.pptx) | 11 diapositivas del avance |
| `guion-video/` | [GUION_EXPOSICION_AVANCE_01.md](./guion-video/GUION_EXPOSICION_AVANCE_01.md) | Guion cronometrado lámina por lámina (6 min 15 s) |
| `evidencias/` | [01_fuentes_publicas_y_contexto.md](./evidencias/01_fuentes_publicas_y_contexto.md) | Fuentes públicas F1–F7 (anonimizadas), datos verificados y contexto (1.1, 1.2) |
| | [02_inventario_y_clasificacion_activos_cid.md](./evidencias/02_inventario_y_clasificacion_activos_cid.md) | 18 activos clasificados por C, I y D (1.3, 1.4) |
| | [03_diagrama_general_entorno_inicial.md](./evidencias/03_diagrama_general_entorno_inicial.md) · [PNG](./evidencias/diagrama_entorno_inicial.png) · [SVG](./evidencias/diagrama_entorno_inicial.svg) · [Draw.io](./evidencias/diagrama_entorno_inicial.drawio) | Diagrama general del entorno (1.5) |
| | [04_tablas_controles_y_matriz_riesgos.md](./evidencias/04_tablas_controles_y_matriz_riesgos.md) | Fundamentos, estándares, controles, tabla relacional, amenazas, ataques, atacantes, matriz 5×5, priorización y respuesta a incidentes (2.1–3.4) |
| | [05_registro_procedencia_datos.md](./evidencias/05_registro_procedencia_datos.md) | Qué datos son públicos y cuáles generados |
| | [mapa_calor_riesgos.png](./evidencias/mapa_calor_riesgos.png) | Mapa de calor de los 18 riesgos |
| | [inventario_y_matriz_riesgos.xlsx](./evidencias/inventario_y_matriz_riesgos.xlsx) | Inventario, matriz, tabla relacional y amenazas en hoja de cálculo |

## Resumen de resultados

- **Activos:** 18 → 8 críticos, 8 altos, 2 medios.
- **Amenazas:** 15 (11 lógicas y 4 físicas), clasificadas por efecto: intercepción, modificación, interrupción y generación.
- **Riesgos:** 18 → 3 críticos (R-01 phishing, R-02 ransomware, R-04 ataque al portal), 7 altos, 7 moderados, 1 bajo.
- **Riesgo prioritario:** R-02 ransomware (P 4 × I 5 = 20). Tratamiento: mitigar en 0–30 días con copia 3-2-1 inmutable, VLAN, EDR y prueba de restauración trimestral; con plan básico de respuesta a incidentes.

## Cumplimiento de la rúbrica

| Criterio | Pts | Dónde se cumple |
| :--- | :-: | :--- |
| Organización, activos y diagrama inicial | 2 | Informe §4.1 · evidencias 01, 02 y 03 |
| Fundamentos, estándares y controles | 1 | Informe §4.2 · evidencia 04 (§1–4.1) |
| Matriz y priorización de riesgos | 3 | Informe §4.3 · evidencia 04 (§5–12) · xlsx |
| Informe y evidencias | 1 | `documento/` y `evidencias/` |
| Diapositivas y guion | 1 | `presentacion/` y `guion-video/` |
| Video grabado | 1 | Enlace al inicio de este README |
| Repositorio y organización | 1 | Repositorio público y este índice |

## Convención de datos

**Público verificado** (fuente anonimizada, cifras redondeadas) · **Mixto** (existe públicamente; configuración generada) · **Generado** (supuesto verosímil) · **Juicio del analista** (valoraciones CID, P e I).
