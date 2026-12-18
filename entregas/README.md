# Plan de Entregas Parciales e Incrementales

El desarrollo de la **Guía de Prácticas #01** se divide en **4 entregas parciales y acumulativas**, alineadas con las 4 áreas temáticas de la asignatura *Seguridad Informática*. El caso de estudio es el mismo en todas: **Institución de Educación Superior (IES), Sede Quito — caso real anonimizado**.

## Metodología Incremental

Cada nueva entrega toma como base lo construido en la etapa anterior (corrigiendo observaciones si las hubiera) y suma el nuevo bloque técnico, de modo que al llegar a la **Entrega 4** el informe final, las diapositivas y el guion del video de cierre ya estén completamente articulados.

En **cada una de las 4 entregas** se generan cuatro componentes estandarizados:

| Subcarpeta | Propósito en cada entrega |
| :--- | :--- |
| `documento/` | **Documento de avance incremental** siguiendo la estructura oficial UEA (Introducción con APA 7ma ed. ≤ 5 años, Desarrollo, Resultados parciales, Conclusiones parciales, Bibliografía y Anexos). |
| `presentacion/` | **Diapositivas de apoyo** (PDF/PPTX/Marp) para acompañar la exposición oral del avance. |
| `guion-video/` | **Guion estructurado minuto a minuto** con la narrativa y los momentos para mostrar diagramas o evidencias. |
| `evidencias/` | **Insumos técnicos de la etapa**: diagramas, matrices de riesgos, tablas de controles, scripts SQL y capturas de laboratorios. |

---

## Mapa de las 4 Entregas

| Entrega | Carpeta | Secciones de la Guía | Enfoque Principal |
| :---: | :--- | :---: | :--- |
| **01** | [entrega-01-fundamentos-y-riesgos](./entrega-01-fundamentos-y-riesgos/README.md) | **1, 2 y 3** | Caracterización de la organización, inventario/clasificación de activos (CID), estándares (ISO 27001/27002, NIST) y matriz de riesgos. |
| **02** | [entrega-02-seguridad-web](./entrega-02-seguridad-web/README.md) | *Acumulado* + **4** | Arquitectura web segura, superficie de ataque, vulnerabilidades OWASP, revisión en laboratorio controlado (ZAP/Burp/Juice Shop/DVWA) y desarrollo seguro. |
| **03** | [entrega-03-seguridad-bases-datos](./entrega-03-seguridad-bases-datos/README.md) | *Acumulado* + **5** | Modelo de base de datos, activos sensibles, control de acceso y mínimo privilegio en SGBD, análisis preventivo de SQLi, respaldos y hardening. |
| **04** | [entrega-04-redes-y-propuesta-final](./entrega-04-redes-y-propuesta-final/README.md) | *Acumulado* + **6, 7, 8 y 9** | Diseño/simulación LAN y Wi-Fi segura, captura de tráfico (Wireshark/logs), propuesta integral consolidada, diagrama final e informe + video final. |
