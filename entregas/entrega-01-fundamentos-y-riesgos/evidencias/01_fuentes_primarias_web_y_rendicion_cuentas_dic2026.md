# Evidencia 01 — Levantamiento documental público: portal web y rendición de cuentas (Guía, secciones 1.1 y 1.2)

> **Caso:** Institución de Educación Superior (IES) — Sede Quito y servicios institucionales compartidos (caso real anonimizado). Caso real anonimizado: se omiten el nombre de la institución, sus enlaces y los nombres de sus sistemas, y las cifras públicas se redondean. Toda la configuración interna (red, servidores, controles y vulnerabilidades) es un **modelo generado** con fines académicos: no describe la infraestructura real de la institución ni afirma que tenga esas debilidades. No se realizaron escaneos, pruebas ni accesos a sus sistemas, y no se usaron datos personales. Etiquetas de procedencia: 🟢 **público verificado** (fuentes F1–F7, cifras redondeadas) · 🟣 **generado** (ficticio verosímil) · 🟢🟣 **mixto** (existe públicamente; la configuración interna es generada) · ⚪ **juicio del analista** (valoraciones CID, P e I). Ver [`05_registro_procedencia_datos.md`](./05_registro_procedencia_datos.md).

## Selección del entorno (1.1)

Se eligió una **institución de educación superior real**, anonimizada como **IES**, con el análisis centrado en su **Sede Quito**. La guía admite un caso real anonimizado: se omiten el nombre de la institución, sus enlaces y los nombres de sus sistemas, y las cifras públicas se redondean. Solo se usó **lectura pasiva de documentos públicos**: no se escaneó, probó ni accedió a ningún sistema de la institución. Las URL de las fuentes se omiten en el repositorio; el autor las conserva y puede presentarlas al docente si las solicita.

## Fuentes primarias públicas consultadas (diciembre de 2026)

| ID | Fuente | Enlace |
| :--- | :--- | :--- |
| F1 | Informe público de rendición de cuentas 2024 de la institución (IES, 2025) | Omitido para anonimizar |
| F2 | Página web de servicios del área de Tecnologías de la Información (IES, s.f.-a) | Omitido para anonimizar |
| F3 | Instructivo público de conexión a la red inalámbrica de estudiantes (IES, s.f.-b) | Omitido para anonimizar |
| F4 | Documento público sobre el proceso de soporte técnico a estudiantes (IES, s.f.-c) | Omitido para anonimizar |
| F5 | Noticia institucional sobre la ampliación del entorno virtual de aprendizaje en la nube (IES, 2016) | Omitido para anonimizar |
| F6 | Manual público de gestión de solicitudes estudiantiles en el portal (IES, s.f.-d) | Omitido para anonimizar |
| F7 | Repositorio institucional de tesis y publicaciones | Omitido para anonimizar |

> Las cifras se redondean y se omiten nombres propios de sistemas para impedir la identificación de la institución.

## Datos públicos verificados

| Dato | Valor | Fuente | Origen |
| :--- | :--- | :--- | :--- |
| Tipo de institución | Universidad particular cofinanciada, con matriz en otra ciudad y sedes en varias provincias, entre ellas Quito | F1 | 🟢 |
| Estudiantes de grado (2024) | Unos 24 000 en total; cerca de 9 300 en la sede Quito y cerca de 1 900 en modalidad en línea | F1 | 🟢 |
| Estudiantes de posgrado (2024) | Unos 1 700 (presencial, híbrida y en línea) | F1 | 🟢 |
| Docentes (2024) | Unos 1 100, la mayoría a tiempo completo | F1 | 🟢 |
| Oferta académica | Más de 40 carreras de grado y cerca de 40 programas de posgrado | F1 | 🟢 |
| Inversión en equipos de cómputo (2024) | Alrededor de USD 2 millones | F1 | 🟢 |
| Transformación digital | Una docena de iniciativas en curso, entre ellas un CRM institucional y una plataforma de empleabilidad | F1 | 🟢 |
| Credencial institucional | El mismo usuario y contraseña sirven para el portal, el correo institucional, una plataforma académica y la red Wi-Fi; el restablecimiento se hace desde el portal | F2, F3, F4 | 🟢 |
| Red inalámbrica | Red de estudiantes con autenticación por correo institucional; el instructivo para Linux indica conectarse sin certificado de CA | F3 | 🟢 |
| Entorno virtual de aprendizaje | Plataforma institucional con repositorio ampliado en un proveedor de nube pública | F5 | 🟢 |
| Portal institucional | Área privada con gestión de solicitudes estudiantiles | F6 | 🟢 |
| Soporte de TI | Mesa de ayuda por teléfono, correo, presencial y soporte remoto | F2, F4 | 🟢 |

## Contexto general (1.2)

| Aspecto | Descripción y procedencia |
| :--- | :--- |
| Nombre | Institución de Educación Superior (IES). Nombre omitido: caso real anonimizado. [⚪] |
| Alcance del análisis | Sede Quito y servicios institucionales compartidos. Se elige Quito por ser la sede con más estudiantes y la ciudad donde reside el autor. [⚪] |
| Actividad principal | Docencia de grado y posgrado (presencial, híbrida y en línea), investigación y vinculación con la sociedad. [🟢, F1] |
| Usuarios | Sede Quito: cerca de 9 300 estudiantes de grado; en toda la institución, unos 24 000 de grado, 1 700 de posgrado y 1 100 docentes, además del personal administrativo. [🟢, F1; cifras redondeadas] |
| Áreas | Autoridades; vicerrectorado de sede; carreras y posgrados; Secretaría y Admisiones; Financiero; Bienestar Universitario; Biblioteca; Tecnologías de la Información. [🟢🟣] |
| Servicios tecnológicos | Portal con área privada, correo institucional, entorno virtual de aprendizaje (LMS) en la nube, Wi-Fi de estudiantes, laboratorios de cómputo, repositorio institucional, mesa de ayuda, CRM y bolsa de empleo. [🟢, F1–F7] |
| Sistemas principales | Sistema de gestión académica (matrícula, notas, expedientes), sistema financiero (aranceles y becas), LMS y directorio de identidades. Su arquitectura interna es generada. [🟢🟣] |
| Conectividad | Supuesto del modelo: LAN de campus con núcleo y distribución por edificio, Wi-Fi con autenticación 802.1X, enlace WAN hacia la matriz, dos proveedores de Internet y servicios en la nube (LMS y correo). [🟢🟣] |
| Necesidades de protección | Confidencialidad de datos personales de estudiantes y personal (LOPDP); integridad de calificaciones y títulos; disponibilidad del portal y del LMS, sobre todo en matrículas y para la modalidad en línea. [⚪] |
