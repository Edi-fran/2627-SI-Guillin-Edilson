# Seguridad Informática — Guía de Prácticas #01

> **Estado actual del proyecto:** ✅ **Entrega 01 ajustada a la consigna del EVA** (`Secciones 1, 2 y 3`) · ⏳ pendiente pegar el enlace del video y entregar el **20/12/2026 a las 23:59** · ⏭️ *Siguiente etapa: Entrega 02 (Seguridad Web)*.
> **Organización caso de estudio:** **Institución de Educación Superior (IES), Sede Quito** — caso real **anonimizado**. Datos 🟢 públicos (cifras redondeadas) y datos internos 🟣 **generados** (ficticios verosímiles), siempre etiquetados.
> **Acceso rápido Entrega 01:** [README y rúbrica](entregas/entrega-01-fundamentos-y-riesgos/README.md) · [Informe UEA](entregas/entrega-01-fundamentos-y-riesgos/documento/INFORME_AVANCE_01_UEA.pdf) · [Diapositivas](entregas/entrega-01-fundamentos-y-riesgos/presentacion/DIAPOSITIVAS_AVANCE_01.pdf) · [Guion de video](entregas/entrega-01-fundamentos-y-riesgos/guion-video/GUION_EXPOSICION_AVANCE_01.md) · [Evidencias](entregas/entrega-01-fundamentos-y-riesgos/evidencias/)

---

## 1. Información General

| Campo | Detalle |
| :--- | :--- |
| **Institución** | Universidad Estatal Amazónica (UEA) |
| **Carrera** | Ingeniería en Tecnologías de la Información |
| **Asignatura** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **Componente** | Práctico - Experimental (Guía de Prácticas #01) |
| **Título de la práctica** | Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado |
| **Tipo de práctica** | Prácticas experimentales de escritorio |
| **Estudiante** | Edilson Francisco Guillin Carrion (trabajo individual) · Paralelo B |
| **Docente** | Gustavo Fernández |
| **Periodo** | 2026-2027 |
| **Documento base** | [Guia_Practicas_01_Seguridad_Informatica.pdf](guia/Guia_Practicas_01_Seguridad_Informatica.pdf) |

---

## 2. Objetivo y Alcance Ético

### Objetivo General
Desarrollar un esquema integral de seguridad informática aplicado a un entorno organizacional seleccionado, abarcando:
1. Fundamentos, modelos, estándares y componentes de seguridad de la información.
2. Principios de diseño seguro y evaluación de vulnerabilidades en **sistemas web**.
3. Análisis de riesgos, control de accesos y protección en **bases de datos**.
4. Diseño, segmentación y aseguramiento de **redes LAN e inalámbricas**.

### Restricción Ética y Legal Obligatoria
Todo análisis técnico, escaneo, captura de tráfico o prueba de seguridad se ejecuta **exclusivamente en entornos controlados, simulados, locales o con autorización expresa**. No se escanea ni interviene ningún sistema real de terceros. El caso de estudio está **anonimizado**: no se publican el nombre de la institución, sus enlaces, los nombres de sus sistemas ni datos personales.

---

## 3. Entregas

| Entrega | Semana | Secciones de la guía | Estado |
| :--- | :-: | :--- | :--- |
| [Entrega 01 — Fundamentos y riesgos](./entregas/entrega-01-fundamentos-y-riesgos/) | 4 | 1, 2 y 3 | ✅ Lista (falta enlace del video) |
| [Entrega 02 — Seguridad web](./entregas/entrega-02-seguridad-web/) | 8 | 4 | ⏭️ Pendiente |
| [Entrega 03 — Seguridad en bases de datos](./entregas/entrega-03-seguridad-bases-datos/) | 13 | 5 | ⏭️ Pendiente |
| [Entrega 04 — Redes LAN/Wi-Fi y propuesta final](./entregas/entrega-04-redes-y-propuesta-final/) | 17 | 6 a 9 | ⏭️ Pendiente |

Metodología incremental: [entregas/README.md](entregas/README.md).

---

## 4. Estructura del Repositorio

```text
2627-SI-Guillin-Edilson/
├── README.md
├── guia/
│   └── Guia_Practicas_01_Seguridad_Informatica.pdf
└── entregas/
    ├── README.md
    ├── entrega-01-fundamentos-y-riesgos/      # Secciones 1, 2 y 3
    │   ├── README.md
    │   ├── PROPUESTA_ENTREGABLE_01.md
    │   ├── documento/      # INFORME_AVANCE_01_UEA.pdf · .md · .docx
    │   ├── presentacion/   # DIAPOSITIVAS_AVANCE_01.pdf · .md · .pptx
    │   ├── guion-video/    # GUION_EXPOSICION_AVANCE_01.md
    │   └── evidencias/     # 01 a 05 .md, diagrama .drawio.png/.png/.svg, mapa de calor, .xlsx
    ├── entrega-02-seguridad-web/
    ├── entrega-03-seguridad-bases-datos/
    └── entrega-04-redes-y-propuesta-final/
```
