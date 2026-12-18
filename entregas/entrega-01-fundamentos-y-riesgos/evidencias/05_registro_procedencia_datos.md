# Evidencia 05 — Registro de procedencia de datos

> **Caso:** Institución de Educación Superior (IES) — Sede Quito y servicios institucionales compartidos (caso real anonimizado). Caso real anonimizado: se omiten el nombre de la institución, sus enlaces y los nombres de sus sistemas, y las cifras públicas se redondean. Toda la configuración interna (red, servidores, controles y vulnerabilidades) es un **modelo generado** con fines académicos: no describe la infraestructura real de la institución ni afirma que tenga esas debilidades. No se realizaron escaneos, pruebas ni accesos a sus sistemas, y no se usaron datos personales. Etiquetas de procedencia: 🟢 **público verificado** (fuentes F1–F7, cifras redondeadas) · 🟣 **generado** (ficticio verosímil) · 🟢🟣 **mixto** (existe públicamente; la configuración interna es generada) · ⚪ **juicio del analista** (valoraciones CID, P e I). Ver [`05_registro_procedencia_datos.md`](./05_registro_procedencia_datos.md).

## Convención de etiquetas

| Etiqueta | Significado |
| :---: | :--- |
| 🟢 | **Público verificado**: tomado de una fuente abierta (F1–F7 anonimizadas, normas y leyes); cifras redondeadas |
| 🟣 | **Generado**: ficticio verosímil creado para el caso; no describe la infraestructura real |
| 🟢🟣 | **Mixto**: el servicio existe públicamente; su configuración interna es generada |
| ⚪ | **Juicio del analista**: valoración CID, probabilidad e impacto |

## Datos públicos verificados

| Dato | Fuente | Origen |
| :--- | :--- | :--- |
| Tipo de institución | F1 | 🟢 |
| Estudiantes de grado (2024) | F1 | 🟢 |
| Estudiantes de posgrado (2024) | F1 | 🟢 |
| Docentes (2024) | F1 | 🟢 |
| Oferta académica | F1 | 🟢 |
| Inversión en equipos de cómputo (2024) | F1 | 🟢 |
| Transformación digital | F1 | 🟢 |
| Credencial institucional | F2, F3, F4 | 🟢 |
| Red inalámbrica | F3 | 🟢 |
| Entorno virtual de aprendizaje | F5 | 🟢 |
| Portal institucional | F6 | 🟢 |
| Soporte de TI | F2, F4 | 🟢 |
| Controles y cláusulas de ISO/IEC 27001 y 27002:2022 | Normas ISO/IEC 2022 | 🟢 |
| Funciones y subcategorías NIST CSF 2.0 | NIST CSWP 29 (2024) | 🟢 |
| Controles CIS v8.1 | Center for Internet Security (2024) | 🟢 |
| Obligaciones sobre datos personales | LOPDP (2021) | 🟢 |

## Datos generados y su razón de verosimilitud

| Dato generado | Por qué es verosímil | Origen |
| :--- | :--- | :--- |
| Topología de la LAN, núcleo y distribución | Diseño típico de un campus universitario de varios edificios | 🟣 |
| Enlace WAN único hacia la matriz | Arquitectura común en universidades con matriz y sedes | 🟣 |
| Servidores virtualizados en la sede | Práctica habitual para servicios locales | 🟣 |
| MFA no obligatorio para estudiantes | Situación frecuente en universidades grandes por la cantidad de usuarios | 🟣 |
| Respaldos sin copia inmutable | Causa común de pérdida total ante ransomware | 🟣 |
| Portal sin WAF ni límite de intentos | Supuesto para analizar el riesgo; se revisará en la Entrega 02 | 🟣 |
| Todas las vulnerabilidades marcadas «supuesto» | Escenarios plausibles para fines académicos; no se afirma que existan en la institución | 🟣 |

## Reglas aplicadas

1. Se usó solo información publicada por la institución; no se consultaron fuentes internas ni personas de la institución.
2. Se generó únicamente lo que no es público (configuración interna) y se mantuvo coherente con lo público.
3. No se incluyen nombres de personas, contraseñas, direcciones IP ni diagramas internos reales.
4. No se ejecutaron escaneos, pruebas ni accesos sobre sistemas de la institución: la entrega es documental.
