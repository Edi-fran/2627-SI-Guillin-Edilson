# Evidencia 02 — Inventario y clasificación CID de activos (Guía, secciones 1.3 y 1.4)

> **Caso:** Institución de Educación Superior (IES) — Sede Quito y servicios institucionales compartidos. Caso real anonimizado: se omiten el nombre de la institución, sus enlaces y los nombres de sus sistemas, y las cifras públicas se redondean. Toda la configuración interna (red, servidores, controles y vulnerabilidades) es un **modelo generado** con fines académicos: no describe la infraestructura real de la institución ni afirma que tenga esas debilidades. No se realizaron escaneos, pruebas ni accesos a sus sistemas, y no se usaron datos personales. Etiquetas de procedencia: 🟢 **público verificado** (fuentes F1–F7, cifras redondeadas) · 🟣 **generado** (ficticio verosímil) · 🟢🟣 **mixto** (existe públicamente; la configuración interna es generada) · ⚪ **juicio del analista** (valoraciones CID, P e I). Ver [`05_registro_procedencia_datos.md`](./05_registro_procedencia_datos.md).

## Escala de valoración

| Valor | Confidencialidad (C) | Integridad (I) | Disponibilidad (D) |
| :-: | :--- | :--- | :--- |
| 1 | Información pública o de uso interno | Un error se corrige sin consecuencias | Puede detenerse más de un día |
| 2 | Su divulgación causa daño moderado | Un error afecta procesos internos | Tolera horas de interrupción |
| 3 | Datos personales, académicos o financieros | Un error compromete títulos, pagos o la fe pública | Debe estar disponible de forma continua |

**Criticidad:** Total = C + I + D → **Crítico 8–9** · **Alto 6–7** · **Medio 4–5** · **Bajo 3**. La valoración CID es **juicio del analista**.

## Inventario (18 activos, 9 categorías de la guía)

| ID | Categoría | Activo | Propietario | C | I | D | Total | Criticidad | Justificación | Origen |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| ACT-01 | Aplicaciones web | Portal institucional y área privada (matrícula, solicitudes, consultas) | Dirección de TI | 3 | 3 | 3 | 9 | Crítico | Puerta de entrada de casi todos los trámites; en matrículas debe estar siempre disponible. | 🟢🟣 / ⚪ CID |
| ACT-02 | Bases de datos | BD de gestión académica (expedientes, calificaciones, títulos) | Secretaría General | 3 | 3 | 2 | 8 | Crítico | Una nota alterada afecta títulos y la fe pública de la universidad. | 🟣 / ⚪ CID |
| ACT-03 | Bases de datos | BD financiera (aranceles, pagos, becas y ayudas) | Dirección Financiera | 3 | 3 | 2 | 8 | Crítico | Datos económicos de estudiantes y familias. | 🟣 / ⚪ CID |
| ACT-04 | Servicios en la nube | Entorno virtual de aprendizaje (LMS) en la nube | Dirección de TI | 2 | 3 | 3 | 8 | Crítico | Sin LMS no hay clases ni evaluaciones para la modalidad en línea. | 🟢🟣 / ⚪ CID |
| ACT-05 | Servicios en la nube | Correo institucional y suite colaborativa en la nube | Dirección de TI | 3 | 2 | 2 | 7 | Alto | Comunicaciones oficiales y archivos de toda la comunidad. | 🟢🟣 / ⚪ CID |
| ACT-06 | Sistemas de autenticación | Directorio de identidades: credencial única para portal, correo, plataforma académica y Wi-Fi | Dirección de TI | 3 | 3 | 3 | 9 | Crítico | Una credencial robada abre todos los servicios a la vez. | 🟢🟣 / ⚪ CID |
| ACT-07 | Servidores | Servidores virtualizados del centro de datos de la sede | Dirección de TI | 2 | 3 | 3 | 8 | Crítico | Alojan los servicios locales de la sede. | 🟣 / ⚪ CID |
| ACT-08 | Equipos informáticos | Laboratorios de cómputo de la sede | Carreras / TI | 1 | 2 | 2 | 5 | Medio | Uso docente; la falla de un laboratorio se reemplaza con otro. | 🟢🟣 / ⚪ CID |
| ACT-09 | Equipos informáticos | Equipos de docentes y personal administrativo | Dirección de TI | 2 | 2 | 2 | 6 | Alto | Acceden a sistemas académicos y financieros. | 🟣 / ⚪ CID |
| ACT-10 | Redes LAN e inalámbricas | Red LAN del campus (núcleo, distribución y cableado entre edificios) | Dirección de TI | 2 | 3 | 3 | 8 | Crítico | Conecta todos los servicios de la sede. | 🟣 / ⚪ CID |
| ACT-11 | Redes LAN e inalámbricas | Red Wi-Fi de estudiantes y red de personal (802.1X) | Dirección de TI | 2 | 2 | 3 | 7 | Alto | Miles de usuarios dependen de ella a diario. | 🟢🟣 / ⚪ CID |
| ACT-12 | Dispositivos móviles | Celulares y laptops personales (BYOD) de estudiantes y docentes | Usuarios | 2 | 1 | 1 | 4 | Medio | La institución no los administra, pero se conectan a su red. | 🟣 / ⚪ CID |
| ACT-13 | Información sensible | Datos personales de estudiantes y personal (identificación, becas, bienestar) | Secretaría / Bienestar | 3 | 3 | 1 | 7 | Alto | Protegidos por la LOPDP; su fuga causa sanciones y daño a personas. | 🟣 / ⚪ CID |
| ACT-14 | Aplicaciones web | Repositorio institucional (tesis y publicaciones) | Biblioteca | 1 | 3 | 2 | 6 | Alto | Contenido público, pero su integridad respalda la producción académica. | 🟢 / ⚪ CID |
| ACT-15 | Servicios en la nube | CRM institucional y plataforma de empleabilidad de graduados | Mercadeo / Vinculación | 3 | 2 | 1 | 6 | Alto | Datos de contacto de aspirantes y graduados en manos de terceros. | 🟢🟣 / ⚪ CID |
| ACT-16 | Redes LAN e inalámbricas | Enlaces a Internet y enlace WAN hacia la matriz | Dirección de TI | 1 | 2 | 3 | 6 | Alto | Los servicios centralizados dependen del enlace. | 🟣 / ⚪ CID |
| ACT-17 | Servidores | Sistema de respaldos (copias locales y en la nube) | Dirección de TI | 3 | 3 | 2 | 8 | Crítico | Única vía de recuperación ante ransomware. | 🟣 / ⚪ CID |
| ACT-18 | Infraestructura de soporte (adicional) | Centro de datos de la sede: energía ininterrumpida, climatización y control de acceso | Dirección de TI | 1 | 2 | 3 | 6 | Alto | Sin energía ni climatización se apagan los servidores. | 🟣 / ⚪ CID |

## Resumen

- **Críticos:** 8 · **Altos:** 8 · **Medios:** 2 · **Bajos:** 0.
- Los críticos son los que sostienen la vida académica: portal, bases académica y financiera, LMS, directorio de identidades, servidores, LAN y respaldos.
- El **directorio de identidades (ACT-06)** obtiene la máxima valoración porque, según la información pública de la institución, una misma credencial da acceso al portal, al correo, a una plataforma académica y al Wi-Fi.
- Se cubren las **9 categorías de la guía**: Aplicaciones web (2), Bases de datos (2), Servicios en la nube (3), Sistemas de autenticación (1), Servidores (2), Equipos informáticos (2), Redes LAN e inalámbricas (3), Dispositivos móviles (1), Información sensible (1). Además se incluye la infraestructura física del centro de datos (ACT-18) como categoría adicional, porque de ella dependen los servidores.
