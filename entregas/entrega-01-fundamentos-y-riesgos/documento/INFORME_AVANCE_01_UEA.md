# UNIVERSIDAD ESTATAL AMAZÓNICA (UEA)
## CARRERA DE INGENIERÍA EN TECNOLOGÍAS DE LA INFORMACIÓN
### COMPONENTE DE APLICACIÓN Y EXPERIMENTACIÓN — GUÍA DE PRÁCTICAS #01

> Versión Markdown del informe. La versión oficial, en hoja membretada UEA y formato APA 7, es [`INFORME_AVANCE_01_UEA.pdf`](./INFORME_AVANCE_01_UEA.pdf) (editable en [`INFORME_AVANCE_01_UEA.docx`](./INFORME_AVANCE_01_UEA.docx)).

---

**Fundamentos, entorno organizacional y gestión de riesgos en una institución de educación superior: informe de avance 01**

Edilson Francisco Guillin Carrion

Carrera de Ingeniería en Tecnologías de la Información, Universidad Estatal Amazónica

UEA-L-UFPTI-015: Seguridad Informática, paralelo B

Docente: Gustavo Fernández

20 de diciembre de 2026

**Nota del autor**

Guía de Prácticas \#01, componente de aplicación y experimentación, entrega 01 (secciones 1, 2 y 3). Caso real anonimizado: se omiten el nombre de la institución, sus enlaces y los nombres de sus sistemas, y las cifras públicas se redondean. Toda la configuración interna (red, servidores, controles y vulnerabilidades) es un modelo generado con fines académicos: no describe la infraestructura real de la institución ni afirma que tenga esas debilidades. No se realizaron escaneos, pruebas ni accesos a sus sistemas, y no se usaron datos personales.

# Introducción

La información se ha convertido en uno de los activos más valiosos de cualquier organización, y protegerla exige algo más que instalar un antivirus. La seguridad informática busca preservar la confidencialidad, la integridad y la disponibilidad de los datos y de los sistemas que los procesan. A esos pilares se suman la autenticación, la autorización, la trazabilidad y la continuidad del servicio, tanto en el plano físico como en el lógico (Giménez Albacete, 2023). Para hacerlo de forma ordenada, las organizaciones se apoyan en marcos reconocidos. La norma ISO/IEC 27001:2022 define los requisitos de un sistema de gestión de seguridad de la información (SGSI) basado en la valoración y el tratamiento de riesgos (International Organization for Standardization \[ISO\] & International Electrotechnical Commission \[IEC\], 2022a). Por su parte, ISO/IEC 27002:2022 reúne 93 controles agrupados en cuatro temas: organizacionales, de personas, físicos y tecnológicos (Borghello, 2022; ISO & IEC, 2022b).

El Marco de Ciberseguridad del NIST, versión 2.0, organiza la gestión en seis funciones: gobernar, identificar, proteger, detectar, responder y recuperar (National Institute of Standards and Technology \[NIST\], 2024). El Center for Internet Security (CIS, 2024) prioriza sus controles en grupos de implementación según el tamaño y la madurez de cada organización. Para valorar el riesgo como combinación de probabilidad e impacto se sigue ISO/IEC 27005:2022 (ISO & IEC, 2022c) y, de manera excepcional, las escalas de NIST SP 800-30 (Joint Task Force Transformation Initiative, 2012).

Las instituciones de educación superior son un blanco atractivo: concentran datos personales de miles de estudiantes, abren sus redes a una comunidad muy grande y dependen de plataformas en línea para la docencia. Los informes recientes de amenazas señalan que el *ransomware*, el *phishing* y el uso de credenciales robadas siguen entre las principales causas de incidentes (European Union Agency for Cybersecurity \[ENISA\], 2024; Verizon, 2024). En Ecuador, además, la Ley Orgánica de Protección de Datos Personales obliga a quien trata datos personales a aplicar medidas de seguridad proporcionales al riesgo (Asamblea Nacional del Ecuador, 2021).

Este avance aplica esos fundamentos a una institución de educación superior real, anonimizada en este documento como IES, con foco en su sede Quito. Según su informe público de rendición de cuentas, la institución tiene unos 24 000 estudiantes de grado, de los cuales cerca de 9 300 estudian en Quito y cerca de 1 900 en modalidad en línea (Institución de Educación Superior \[IES\], 2025). Su información pública de tecnologías de la información indica que una misma credencial institucional da acceso al portal, al correo y a la red inalámbrica (IES, s.f.-a, s.f.-b), lo que la convierte en un punto de concentración del riesgo. La auditoría de seguridad parte de conocer los activos y sus amenazas antes de proponer controles (Chicano Tejada, 2023). El informe cubre las secciones 1, 2 y 3 de la Guía de Prácticas \#01, incorpora los contenidos de las semanas 1 a 4 de la asignatura (Universidad Estatal Amazónica \[UEA\], 2026) y servirá de base para las entregas de seguridad web, bases de datos y redes.

# Objetivos

## Objetivo general

Caracterizar el entorno tecnológico de una institución de educación superior en su sede Quito a partir de información pública, relacionarlo con los fundamentos y estándares de seguridad informática y elaborar una matriz de riesgos priorizada que oriente el tratamiento de los riesgos más relevantes.

## Objetivos específicos

1. Describir la institución, identificar sus activos de información y clasificarlos según confidencialidad, integridad y disponibilidad, representando el entorno en un diagrama general.
2. Aplicar los conceptos básicos de seguridad al caso y relacionarlo con ISO/IEC 27001, ISO/IEC 27002, NIST CSF 2.0 y CIS Controls, proponiendo medidas físicas y lógicas justificadas.
3. Identificar amenazas físicas y lógicas, ataques actuales y perfiles de atacantes, valorar los riesgos con una escala de probabilidad e impacto y priorizar su tratamiento.

# Desarrollo

## Escenario y delimitación ética

La práctica es de escritorio. Se eligió una institución real como caso de referencia y se la **anonimizó**, como permite la guía: se omiten su nombre, sus enlaces y los nombres propios de sus sistemas, y las cifras públicas se redondean. El análisis se centra en la sede Quito, que es la que tiene más estudiantes y está en la ciudad donde vive el autor. La información se obtuvo solo por lectura pasiva de documentos públicos: el informe de rendición de cuentas 2024, la página de servicios de TI, los instructivos de conexión inalámbrica y de soporte, y noticias institucionales.

No se realizaron escaneos, pruebas ni accesos a sistemas de la institución, ni se consultó a personas de ella. Toda la configuración interna (red, servidores, controles y vulnerabilidades) es un **modelo generado**: no describe la infraestructura real ni afirma que la institución tenga esas debilidades. Cada dato lleva una etiqueta: *público verificado* (con su fuente anonimizada), *mixto* (el servicio existe públicamente, pero su configuración es generada), *generado* (supuesto verosímil) o *juicio del analista* (valoraciones de confidencialidad, integridad, disponibilidad, probabilidad e impacto).

## Procedimiento

1. **Levantamiento documental:** revisión de siete fuentes públicas de la institución (F1–F7) y registro de los datos verificables, con cifras redondeadas.
2. **Caracterización (sección 1):** contexto con los ocho aspectos del punto 1.2, inventario de 18 activos que cubre las nueve categorías del punto 1.3, valoración de 1 a 3 en confidencialidad, integridad y disponibilidad, y diagrama en Graphviz y Draw.io.
3. **Fundamentos y estándares (sección 2):** aplicación de los ocho conceptos al caso, relación con ISO/IEC 27001/27002, NIST CSF 2.0 y CIS v8.1, diez medidas físicas y lógicas, y la tabla relacional del punto 2.4.
4. **Gestión del riesgo (sección 3):** 15 amenazas físicas y lógicas clasificadas por su efecto, análisis de ataques a gran escala, 8 perfiles de atacantes, escalas de 1 a 5, cálculo del nivel de riesgo (NR = P × I), mapa de calor, priorización y un plan básico de respuesta ante incidentes.
5. **Herramientas:** Python (tablas, hoja de cálculo y mapa de calor), Graphviz y Draw.io (diagrama), Microsoft Word (informe) y PowerPoint (diapositivas). Todo se versiona en GitHub.

# Resultados

## Sección 1: caracterización del entorno y activos

### Datos públicos y contexto general (1.1 y 1.2)

La Tabla 1 resume los datos públicos usados y la Tabla 2 el contexto de la institución según los ocho aspectos de la guía.

**Tabla 1**

*Datos públicos de la institución usados en el caso*

| **Dato**                               | **Valor**                                                                                                                                                          | **Fuente** |
|----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|
| Tipo de institución                    | Universidad particular cofinanciada, con matriz en otra ciudad y sedes en varias provincias, entre ellas Quito                                                     | F1         |
| Estudiantes de grado (2024)            | Unos 24 000 en total; cerca de 9 300 en la sede Quito y cerca de 1 900 en modalidad en línea                                                                       | F1         |
| Estudiantes de posgrado (2024)         | Unos 1 700 (presencial, híbrida y en línea)                                                                                                                        | F1         |
| Docentes (2024)                        | Unos 1 100, la mayoría a tiempo completo                                                                                                                           | F1         |
| Oferta académica                       | Más de 40 carreras de grado y cerca de 40 programas de posgrado                                                                                                    | F1         |
| Inversión en equipos de cómputo (2024) | Alrededor de USD 2 millones                                                                                                                                        | F1         |
| Transformación digital                 | Una docena de iniciativas en curso, entre ellas un CRM institucional y una plataforma de empleabilidad                                                             | F1         |
| Credencial institucional               | El mismo usuario y contraseña sirven para el portal, el correo institucional, una plataforma académica y la red Wi-Fi; el restablecimiento se hace desde el portal | F2, F3, F4 |
| Red inalámbrica                        | Red de estudiantes con autenticación por correo institucional; el instructivo para Linux indica conectarse sin certificado de CA                                   | F3         |
| Entorno virtual de aprendizaje         | Plataforma institucional con repositorio ampliado en un proveedor de nube pública                                                                                  | F5         |
| Portal institucional                   | Área privada con gestión de solicitudes estudiantiles                                                                                                              | F6         |
| Soporte de TI                          | Mesa de ayuda por teléfono, correo, presencial y soporte remoto                                                                                                    | F2, F4     |

*Nota.* F1 = IES (2025); F2 = IES (s.f.-a); F3 = IES (s.f.-b); F4 = IES (s.f.-c); F5 = IES (2016); F6 = IES (s.f.-d); F7 = repositorio institucional. Cifras redondeadas para no identificar a la institución.

**Tabla 2**

*Contexto general de la institución*

| **Aspecto**               | **Descripción y procedencia**                                                                                                                                                                                                       |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Nombre                    | Institución de Educación Superior (IES). Nombre omitido: caso real anonimizado. \[Juicio del analista\]                                                                                                                             |
| Alcance del análisis      | Sede Quito y servicios institucionales compartidos. Se elige Quito por ser la sede con más estudiantes y la ciudad donde reside el autor. \[Juicio del analista\]                                                                   |
| Actividad principal       | Docencia de grado y posgrado (presencial, híbrida y en línea), investigación y vinculación con la sociedad. \[Público, F1\]                                                                                                         |
| Usuarios                  | Sede Quito: cerca de 9 300 estudiantes de grado; en toda la institución, unos 24 000 de grado, 1 700 de posgrado y 1 100 docentes, además del personal administrativo. \[Público, F1; cifras redondeadas\]                          |
| Áreas                     | Autoridades; vicerrectorado de sede; carreras y posgrados; Secretaría y Admisiones; Financiero; Bienestar Universitario; Biblioteca; Tecnologías de la Información. \[Mixto\]                                                       |
| Servicios tecnológicos    | Portal con área privada, correo institucional, entorno virtual de aprendizaje (LMS) en la nube, Wi-Fi de estudiantes, laboratorios de cómputo, repositorio institucional, mesa de ayuda, CRM y bolsa de empleo. \[Público, F1–F7\]  |
| Sistemas principales      | Sistema de gestión académica (matrícula, notas, expedientes), sistema financiero (aranceles y becas), LMS y directorio de identidades. Su arquitectura interna es generada. \[Mixto\]                                               |
| Conectividad              | Supuesto del modelo: LAN de campus con núcleo y distribución por edificio, Wi-Fi con autenticación 802.1X, enlace WAN hacia la matriz, dos proveedores de Internet y servicios en la nube (LMS y correo). \[Mixto\]                 |
| Necesidades de protección | Confidencialidad de datos personales de estudiantes y personal (LOPDP); integridad de calificaciones y títulos; disponibilidad del portal y del LMS, sobre todo en matrículas y para la modalidad en línea. \[Juicio del analista\] |

*Nota.* Elaboración propia a partir de IES (2025, s.f.-a, s.f.-b, s.f.-c).

### Inventario y clasificación de activos (1.3 y 1.4)

Cada activo se valoró de 1 a 3 en confidencialidad (C), integridad (I) y disponibilidad (D). La suma define la criticidad: crítico de 8 a 9, alto de 6 a 7, medio de 4 a 5 y bajo 3.

**Tabla 3**

*Inventario y clasificación CID de 18 activos*

| **ID** | **Categoría**                          | **Activo**                                                                                    | **C** | **I** | **D** | **Total** | **Criticidad** | **Origen**         |
|--------|----------------------------------------|-----------------------------------------------------------------------------------------------|-------|-------|-------|-----------|----------------|--------------------|
| ACT-01 | Aplicaciones web                       | Portal institucional y área privada (matrícula, solicitudes, consultas)                       | 3     | 3     | 3     | 9         | Crítico        | 🟢🟣 Mixto              |
| ACT-02 | Bases de datos                         | BD de gestión académica (expedientes, calificaciones, títulos)                                | 3     | 3     | 2     | 8         | Crítico        | 🟣 Generado           |
| ACT-03 | Bases de datos                         | BD financiera (aranceles, pagos, becas y ayudas)                                              | 3     | 3     | 2     | 8         | Crítico        | 🟣 Generado           |
| ACT-04 | Servicios en la nube                   | Entorno virtual de aprendizaje (LMS) en la nube                                               | 2     | 3     | 3     | 8         | Crítico        | 🟢🟣 Mixto              |
| ACT-05 | Servicios en la nube                   | Correo institucional y suite colaborativa en la nube                                          | 3     | 2     | 2     | 7         | Alto           | 🟢🟣 Mixto              |
| ACT-06 | Sistemas de autenticación              | Directorio de identidades: credencial única para portal, correo, plataforma académica y Wi-Fi | 3     | 3     | 3     | 9         | Crítico        | 🟢🟣 Mixto              |
| ACT-07 | Servidores                             | Servidores virtualizados del centro de datos de la sede                                       | 2     | 3     | 3     | 8         | Crítico        | 🟣 Generado           |
| ACT-08 | Equipos informáticos                   | Laboratorios de cómputo de la sede                                                            | 1     | 2     | 2     | 5         | Medio          | 🟢🟣 Mixto              |
| ACT-09 | Equipos informáticos                   | Equipos de docentes y personal administrativo                                                 | 2     | 2     | 2     | 6         | Alto           | 🟣 Generado           |
| ACT-10 | Redes LAN e inalámbricas               | Red LAN del campus (núcleo, distribución y cableado entre edificios)                          | 2     | 3     | 3     | 8         | Crítico        | 🟣 Generado           |
| ACT-11 | Redes LAN e inalámbricas               | Red Wi-Fi de estudiantes y red de personal (802.1X)                                           | 2     | 2     | 3     | 7         | Alto           | 🟢🟣 Mixto              |
| ACT-12 | Dispositivos móviles                   | Celulares y laptops personales (BYOD) de estudiantes y docentes                               | 2     | 1     | 1     | 4         | Medio          | 🟣 Generado           |
| ACT-13 | Información sensible                   | Datos personales de estudiantes y personal (identificación, becas, bienestar)                 | 3     | 3     | 1     | 7         | Alto           | 🟣 Generado           |
| ACT-14 | Aplicaciones web                       | Repositorio institucional (tesis y publicaciones)                                             | 1     | 3     | 2     | 6         | Alto           | 🟢 Público verificado |
| ACT-15 | Servicios en la nube                   | CRM institucional y plataforma de empleabilidad de graduados                                  | 3     | 2     | 1     | 6         | Alto           | 🟢🟣 Mixto              |
| ACT-16 | Redes LAN e inalámbricas               | Enlaces a Internet y enlace WAN hacia la matriz                                               | 1     | 2     | 3     | 6         | Alto           | 🟣 Generado           |
| ACT-17 | Servidores                             | Sistema de respaldos (copias locales y en la nube)                                            | 3     | 3     | 2     | 8         | Crítico        | 🟣 Generado           |
| ACT-18 | Infraestructura de soporte (adicional) | Centro de datos de la sede: energía ininterrumpida, climatización y control de acceso         | 1     | 2     | 3     | 6         | Alto           | 🟣 Generado           |

*Nota.* Valoración CID: juicio del analista. La justificación de cada valor está en el Anexo 2.

Resultaron **8 activos críticos, 8 altos y 2 medios**. Los críticos sostienen la vida académica: portal, bases académica y financiera, entorno virtual de aprendizaje, directorio de identidades, servidores, red LAN y respaldos. El directorio de identidades obtiene la valoración máxima porque una misma credencial abre portal, correo, plataforma académica y red inalámbrica (IES, s.f.-a, s.f.-c).

### Diagrama general del entorno (1.5)

La Figura 1 muestra usuarios, áreas, red LAN, red inalámbrica, servidores, bases de datos, portal, conexión a Internet y los controles existentes (verde) y ausentes o débiles (rojo). Cada elemento indica si es público \[P\], mixto \[M\] o generado \[G\].

**Figura 1**

*Diagrama general del entorno tecnológico inicial de la sede Quito*

![Figura 1. Diagrama general del entorno tecnológico inicial](../evidencias/diagrama_entorno_inicial_ies.png)

*Nota.* Modelo académico: la configuración interna es generada y no representa la red real de la institución. Archivo editable en el Anexo 3.

## Sección 2: fundamentos, estándares y controles

### Conceptos básicos aplicados (2.1)

**Tabla 4**

*Conceptos de seguridad aplicados al caso*

| **Concepto**             | **Aplicación en la IES**                                                                                                                       | **Brecha en el modelo**                                                   |
|--------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| Confidencialidad         | Solo Secretaría y el propio estudiante ven su expediente; el docente ve únicamente las notas de su curso (necesidad de conocer).               | Una credencial única robada expone portal, correo y Wi-Fi a la vez.       |
| Integridad               | Una calificación cerrada solo cambia con una solicitud aprobada, y el cambio queda en la bitácora; ningún título se emite con notas alteradas. | Supuesto: cuentas docentes sin MFA pueden modificar notas si son robadas. |
| Disponibilidad           | Portal y LMS deben estar disponibles en matrículas y en evaluaciones en línea (cerca de 1 900 estudiantes en línea).                           | Supuesto: un solo enlace WAN hacia la matriz y sin anti-DDoS.             |
| Autenticación            | Algo que el usuario sabe (contraseña) más algo que tiene (app autenticadora) para portal y correo.                                             | Supuesto: MFA opcional; hoy basta la contraseña.                          |
| Autorización             | Roles: estudiante, docente, secretaría, financiero y administrador, cada uno con mínimo privilegio.                                            | Supuesto: permisos heredados de cargos anteriores sin revisión periódica. |
| Trazabilidad             | Debe quedar registro de quién cambió una nota, quién exportó datos y desde dónde.                                                              | Supuesto: logs dispersos por sistema, sin correlación central.            |
| No repudio               | El docente no puede negar haber registrado una nota: firma con su cuenta nominal y hora del servidor; las actas se firman electrónicamente.    | Supuesto: actas aún impresas en algunas carreras.                         |
| Continuidad de servicios | Si cae el centro de datos de la sede, los servicios críticos deben levantarse desde la matriz o la nube (BCP y DRP).                           | Supuesto: DRP sin pruebas periódicas.                                     |

*Nota.* Elaboración propia a partir de Giménez Albacete (2023) y de las guías de estudio de las semanas 1 y 2 (UEA, 2026).

### Relación con modelos y estándares (2.2)

**Tabla 5**

*Estándares y su uso en el caso*

| **Estándar o modelo**    | **Qué aporta**                                                                                                                                          | **Uso en este caso**                                                                                                           |
|--------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| ISO/IEC 27001:2022       | Requisitos del SGSI: contexto (cl. 4), liderazgo (cl. 5), valoración y tratamiento de riesgos (cl. 6.1.2 y 6.1.3), operación (cl. 8) y mejora (cl. 10). | Marco de gestión. Este avance cubre contexto, inventario y valoración de riesgos de la sede.                                   |
| ISO/IEC 27002:2022       | 93 controles en 4 temas: organizacionales (5.x), de personas (6.x), físicos (7.x) y tecnológicos (8.x).                                                 | Catálogo de donde salen los controles: 8.5 autenticación segura, 8.13 respaldo, 8.22 segregación de redes, 6.3 concienciación. |
| ISO/IEC 27005:2022       | Guía para gestionar riesgos de seguridad de la información.                                                                                             | Método de la matriz: identificar, analizar (P × I), evaluar y tratar.                                                          |
| NIST CSF 2.0             | Funciones Gobernar, Identificar, Proteger, Detectar, Responder y Recuperar.                                                                             | Ubica cada control en una función y subcategoría.                                                                              |
| CIS Controls v8.1        | Controles priorizados; IG2 para organizaciones con área de TI dedicada y datos sensibles.                                                               | Una institución grande con área de TI propia encaja en IG2.                                                                    |
| LOPDP y buenas prácticas | La LOPDP exige medidas proporcionales al riesgo sobre datos personales; NIST SP 800-30 aporta escalas de valoración.                                    | Justifica tratar como prioritarios los riesgos sobre datos de estudiantes.                                                     |
| Políticas internas       | Política de seguridad de enfoque prohibitivo y políticas de uso aceptable, contraseñas, respaldo y acceso remoto.                                       | Se proponen como base de gobierno; el estado real de las políticas de la institución no se conoce.                             |

*Nota.* Fuentes: ISO & IEC (2022a, 2022b, 2022c), NIST (2024), CIS (2024) y Asamblea Nacional del Ecuador (2021).

Se propone una política de seguridad de enfoque prohibitivo, en la que todo lo no permitido queda denegado, y se separa la política de los mecanismos que la hacen cumplir: autenticación multifactor (MFA), listas de control de acceso, certificados y cifrado. Por su tamaño y por tener un área de TI propia, la institución encaja en el grupo de implementación IG2 de CIS.

### Medidas de seguridad física y lógica (2.3)

**Tabla 6**

*Medidas de seguridad propuestas*

| **Medida**                | **Tipo** | **Propuesta para el caso**                                                                                            | **ISO 27002**   |
|---------------------------|----------|-----------------------------------------------------------------------------------------------------------------------|-----------------|
| Control de acceso físico  | Física   | Tarjeta y registro de ingreso al centro de datos y cuartos de telecomunicaciones; cámaras en accesos.                 | 7.2, 7.4        |
| Protección de equipos     | Física   | Energía ininterrumpida, generador probado mensualmente, climatización redundante y anclaje de equipos de laboratorio. | 7.8, 7.11       |
| Copias de seguridad       | Lógica   | Esquema 3-2-1 con una copia inmutable en la nube; prueba de restauración trimestral.                                  | 8.13            |
| Antivirus o EDR           | Lógica   | EDR en servidores y equipos administrativos; congelamiento de imagen en laboratorios.                                 | 8.7             |
| Actualización de sistemas | Lógica   | Ventanas de parcheo mensuales y gestión de vulnerabilidades en servicios expuestos.                                   | 8.8             |
| Gestión de contraseñas    | Lógica   | MFA obligatorio para docentes y personal, y progresivo para estudiantes; contraseñas de 12 o más caracteres.          | 5.17, 8.5       |
| Políticas de usuarios     | Lógica   | Roles por cargo, revisión semestral de permisos y baja automática al terminar la relación.                            | 5.15, 5.18, 8.2 |
| Registro de eventos       | Lógica   | Centralizar logs de portal, directorio y BD en un SIEM y guardarlos 12 meses.                                         | 8.15, 8.16      |
| Segmentación de red       | Lógica   | VLAN separadas para laboratorios, Wi-Fi estudiantes, personal, servidores y gestión.                                  | 8.22            |
| Cifrado de información    | Lógica   | TLS en todos los servicios, cifrado de BD con datos personales y de respaldos.                                        | 8.24            |

*Nota.* Elaboración propia con base en ISO & IEC (2022b).

### Tabla relacional de activos, amenazas y controles (2.4)

**Tabla 7**

*Relación entre activos, amenazas, vulnerabilidades, impactos y controles*

| **Activo**      | **Amenaza**                                           | **Vulnerabilidad**                                                          | **Impacto**                                      | **Control ISO / CIS**                | **NIST CSF 2.0**   |
|-----------------|-------------------------------------------------------|-----------------------------------------------------------------------------|--------------------------------------------------|--------------------------------------|--------------------|
| ACT-06 / ACT-05 | Phishing y robo de credenciales                       | Credencial única para todos los servicios; MFA no obligatorio (supuesto)    | Acceso a correo, portal y Wi-Fi de la víctima    | ISO 8.5, 6.3 / CIS 6.3–6.5, 14       | PR.AA-03, PR.AT-01 |
| ACT-07 / ACT-17 | Ransomware                                            | Respaldos en la misma red; sin copia inmutable (supuesto)                   | Servicios de la sede detenidos; pérdida de datos | ISO 8.13, 8.22, 8.7 / CIS 11, 12, 10 | PR.DS-11, RC.RP-01 |
| ACT-01          | Ataque al portal (relleno de credenciales, inyección) | Sin limitación de intentos ni WAF (supuesto)                                | Exposición de datos y trámites fraudulentos      | ISO 8.26, 8.28 / CIS 16              | ID.RA-01, PR.PS-02 |
| ACT-02          | Alteración de calificaciones                          | Cuentas docentes sin MFA; cambios sin doble aprobación (supuesto)           | Títulos con notas falsas; daño a la fe pública   | ISO 5.15, 8.5, 8.15 / CIS 6, 8       | PR.AA-05, DE.CM-03 |
| ACT-13          | Fuga por usuario interno                              | Exportación masiva sin registro (supuesto)                                  | Sanciones LOPDP y daño a estudiantes             | ISO 5.34, 8.12, 8.15 / CIS 3         | PR.DS-01, DE.CM-03 |
| ACT-11          | Punto de acceso falso (evil twin)                     | Clientes que no validan el certificado del servidor (instructivo Linux, F3) | Captura de la credencial única                   | ISO 8.20, 8.24 / CIS 12              | PR.IR-01, PR.DS-02 |
| ACT-08 / ACT-10 | Movimiento lateral desde laboratorios                 | Segmentación insuficiente (supuesto)                                        | Acceso a servidores administrativos              | ISO 8.22 / CIS 12                    | PR.IR-01           |
| ACT-16          | Caída del enlace WAN                                  | Un solo enlace hacia la matriz (supuesto)                                   | Sede sin sistemas centralizados                  | ISO 8.14, 5.30 / CIS 12              | PR.IR-03           |
| ACT-04          | Mala configuración en la nube                         | Permisos de almacenamiento sin revisión (supuesto)                          | Exposición de material y entregas de estudiantes | ISO 5.23, 8.9 / CIS 4, 3             | GV.SC-07, PR.PS-01 |
| ACT-15          | Terceros que tratan datos                             | Contratos sin cláusulas de protección de datos (supuesto)                   | Fuga de datos de aspirantes y graduados          | ISO 5.19–5.21 / CIS 15               | GV.SC-05           |

*Nota.* Controles verificados en ISO & IEC (2022b), CIS (2024) y NIST (2024).

El MFA (ISO 8.5) va primero porque la credencial única multiplica el daño de cada robo, y un segundo factor corta la mayoría de accesos con credenciales robadas. La copia inmutable 3-2-1 (ISO 8.13) es lo único que garantiza recuperar la sede ante *ransomware*: otros controles reducen la probabilidad, pero no aseguran la recuperación. La doble aprobación de cambios de nota protege los títulos con un ajuste de procedimiento, sin costo tecnológico. Exigir la validación del certificado en la red inalámbrica corrige una práctica que aparece en el instructivo público para Linux (IES, s.f.-b) y que expone la credencial a puntos de acceso falsos.

## Sección 3: gestión del riesgo, amenazas y vulnerabilidades

### Amenazas físicas y lógicas, internas y externas (3.1)

Además de su origen, cada amenaza se clasifica por su efecto en el sistema: intercepción (acceso no autorizado), modificación (cambio de datos), interrupción (detiene un servicio) o generación (añade información falsa).

**Tabla 8**

*Amenazas identificadas*

| **Amenaza**                              | **Naturaleza** | **Origen**      | **Efecto**                  | **Cómo se presenta en el caso**                                                                                |
|------------------------------------------|----------------|-----------------|-----------------------------|----------------------------------------------------------------------------------------------------------------|
| Malware / ransomware                     | Lógica         | Externa         | Interrupción y modificación | Ingresa por correo, laboratorios o equipos BYOD y cifra servidores de la sede.                                 |
| Phishing                                 | Lógica         | Externa         | Intercepción                | Correos masivos a unas 25 000 cuentas que imitan avisos de matrícula, becas o del propio correo institucional. |
| Robo de credenciales                     | Lógica         | Externa         | Intercepción                | Una sola contraseña abre portal, correo, plataforma académica y Wi-Fi.                                         |
| Ingeniería social                        | Lógica         | Externa         | Intercepción                | Llamada a la mesa de ayuda haciéndose pasar por un docente para restablecer su clave.                          |
| Accesos no autorizados                   | Lógica         | Interna/Externa | Intercepción y modificación | Cuentas docentes o administrativas usadas por terceros para ver o cambiar datos.                               |
| Ataques a servicios web y DDoS           | Lógica         | Externa         | Interrupción y generación   | Relleno de credenciales o inyección contra el portal; botnets que lo saturan en matrículas.                    |
| Ataques a bases de datos                 | Lógica         | Interna/Externa | Intercepción y modificación | Consulta, exportación o alteración masiva de la BD académica.                                                  |
| Interceptación inalámbrica               | Lógica         | Externa         | Intercepción                | Punto de acceso falso con el mismo nombre que la red de estudiantes para capturar credenciales.                |
| Fake news y deepfakes                    | Lógica         | Externa         | Generación                  | Comunicados falsos de becas o matrícula y audios o videos que suplantan a autoridades.                         |
| Fallas de configuración                  | Lógica         | Interna         | Intercepción                | Permisos abiertos en el almacenamiento en la nube del LMS.                                                     |
| Errores humanos y pérdida de información | Lógica         | Interna         | Modificación e interrupción | Registro equivocado de notas, borrado accidental o respaldos que no restauran.                                 |
| Acceso físico no autorizado              | Física         | Interna/Externa | Intercepción                | Ingreso al centro de datos o a un cuarto de telecomunicaciones; equipo desbloqueado en una oficina.            |
| Interceptación física de la red          | Física         | Interna         | Intercepción                | Equipo en modo bridge conectado entre un switch y un servidor en un punto de red expuesto.                     |
| Incendio y falla de servicios auxiliares | Física         | Externa         | Interrupción                | Fuego, corte eléctrico prolongado o falla de climatización en el centro de datos.                              |
| Robo o daño de equipos                   | Física         | Interna/Externa | Interrupción                | Robo de equipos de laboratorio o daño por golpes y líquidos.                                                   |

*Nota.* Clasificación por efecto tomada de la guía de estudio de la semana 3 (UEA, 2026).

### Ataques a gran escala y su relación con el caso

**Tabla 9**

*Casos de ataques y lección para la IES*

| **Caso**                                  | **Qué ocurrió**                                                                                  | **Lección para la IES**                                                                     |
|-------------------------------------------|--------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| Estonia, 2007                             | Ataques DDoS dejaron fuera de servicio portales del gobierno y la banca.                         | Un portal de matrículas sin protección anti-DDoS puede caer en el peor momento (R-05).      |
| Stuxnet, 2010                             | Malware introducido por USB dañó equipos industriales aprovechando vulnerabilidades de día cero. | Los medios extraíbles en laboratorios y oficinas son una vía real de ingreso (R-02, R-08).  |
| DDoS de 2016 (botnet de dispositivos IoT) | Una botnet de cámaras y routers inseguros afectó grandes servicios en Norteamérica y Europa.     | Los dispositivos BYOD e IoT del campus pueden terminar formando parte de una botnet (R-14). |

*Nota.* Casos tomados de la guía de estudio de la semana 4 (UEA, 2026).

### Perfil de posibles atacantes (3.2)

**Tabla 10**

*Perfiles de atacantes*

| **Perfil**                      | **Motivación o comportamiento**                                                   | **Probabilidad** | **Riesgos**      |
|---------------------------------|-----------------------------------------------------------------------------------|------------------|------------------|
| Usuario interno negligente      | Personal o docente que cae en phishing o envía datos por error.                   | Alta             | R-01, R-14       |
| Usuario interno malintencionado | Funcionario que vende datos o altera notas a cambio de dinero.                    | Media            | R-03, R-06       |
| Atacante externo                | Busca servicios expuestos como el portal o el LMS.                                | Media            | R-04, R-09       |
| Ciberdelincuente                | Grupo de ransomware que ataca universidades por su volumen de datos.              | Alta             | R-02             |
| Bot automatizado                | Relleno de credenciales y saturación del portal.                                  | Muy alta         | R-04, R-05       |
| Competidor desleal              | Interés en la base de aspirantes del CRM.                                         | Baja             | R-13             |
| Actor oportunista               | Estudiante curioso que prueba la red desde un laboratorio o monta un Wi-Fi falso. | Media            | R-07, R-08, R-16 |
| Estafador / desinformador       | Difunde avisos falsos o deepfakes para cobrar pagos o dañar la reputación.        | Media            | R-17             |

### Escalas de valoración

La probabilidad (P) y el impacto (I) se valoraron de 1 a 5. El nivel de riesgo es NR = P × I: crítico de 16 a 25, alto de 10 a 15, moderado de 5 a 9 y bajo de 1 a 4.

**Tabla 11**

*Escalas de probabilidad e impacto*

| **Valor** | **Probabilidad** | **Criterio**               | **Impacto**    | **Criterio**                                                                          |
|-----------|------------------|----------------------------|----------------|---------------------------------------------------------------------------------------|
| 1         | Raro             | Menos de una vez en 5 años | Insignificante | Molestia interna sin efecto en estudiantes                                            |
| 2         | Improbable       | Una vez en 2 a 5 años      | Menor          | Retraso de horas en un servicio no crítico                                            |
| 3         | Posible          | Una vez al año             | Moderado       | Afecta a un grupo de estudiantes o a un área por un día                               |
| 4         | Probable         | Varias veces al año        | Mayor          | Servicio crítico caído en la sede o datos de muchas personas expuestos                |
| 5         | Casi seguro      | Mensual o más              | Catastrófico   | Pérdida de datos académicos, sedes sin servicio varios días o fuga masiva con sanción |

*Nota.* Adaptado de Joint Task Force Transformation Initiative (2012) e ISO & IEC (2022c).

### Matriz básica de riesgos (3.3)

La Tabla 12 presenta los 18 escenarios con su valoración, la Tabla 13 el tratamiento de cada uno y la Tabla 14 la justificación de la probabilidad y el impacto.

**Tabla 12**

*Matriz de riesgos: valoración de 18 escenarios*

| **ID** | **Activo**      | **Amenaza**                                                          | **Vulnerabilidad**                                                               | **P** | **I** | **NR** | **Nivel** |
|--------|-----------------|----------------------------------------------------------------------|----------------------------------------------------------------------------------|-------|-------|--------|-----------|
| R-01   | ACT-06 / ACT-05 | Phishing y robo de la credencial institucional                       | Credencial única para todos los servicios (F2–F4); MFA no obligatorio (supuesto) | 5     | 4     | 20     | Crítico   |
| R-02   | ACT-07 / ACT-17 | Ransomware que cifra servidores y respaldos de la sede               | Respaldos en la misma red y sin copia inmutable (supuesto)                       | 4     | 5     | 20     | Crítico   |
| R-03   | ACT-02          | Alteración de calificaciones con una cuenta docente comprometida     | Sin MFA para docentes; cambios de nota sin doble aprobación (supuesto)           | 3     | 5     | 15     | Alto      |
| R-04   | ACT-01          | Ataque al portal institucional (relleno de credenciales o inyección) | Sin limitación de intentos ni WAF (supuesto)                                     | 4     | 4     | 16     | Crítico   |
| R-05   | ACT-01          | Saturación o denegación de servicio del portal en matrículas         | Capacidad dimensionada para carga normal; sin anti-DDoS (supuesto)               | 3     | 4     | 12     | Alto      |
| R-06   | ACT-13          | Fuga de datos personales por un usuario interno                      | Exportación masiva sin registro ni alerta (supuesto)                             | 3     | 5     | 15     | Alto      |
| R-07   | ACT-11          | Punto de acceso falso que captura la credencial institucional        | Clientes que no validan el certificado del servidor (instructivo Linux, F3)      | 3     | 4     | 12     | Alto      |
| R-08   | ACT-08 / ACT-10 | Movimiento lateral desde los laboratorios a la red administrativa    | Segmentación insuficiente entre laboratorios y servidores (supuesto)             | 3     | 4     | 12     | Alto      |
| R-09   | ACT-04          | Exposición de archivos del LMS por mala configuración en la nube     | Permisos del almacenamiento en la nube sin revisión periódica (supuesto)         | 2     | 4     | 8      | Moderado  |
| R-10   | ACT-16          | Caída del enlace WAN hacia la matriz                                 | Un solo enlace sin redundancia (supuesto)                                        | 3     | 4     | 12     | Alto      |
| R-11   | ACT-06          | Ingeniería social a la mesa de ayuda para restablecer una contraseña | Verificación de identidad débil por teléfono (supuesto)                          | 3     | 4     | 12     | Alto      |
| R-12   | ACT-18          | Corte eléctrico prolongado en la sede                                | Autonomía de energía no probada (supuesto)                                       | 2     | 4     | 8      | Moderado  |
| R-13   | ACT-15          | Tratamiento de datos por terceros sin garantías                      | Contratos sin cláusulas de protección de datos (supuesto)                        | 2     | 4     | 8      | Moderado  |
| R-14   | ACT-12          | Malware en dispositivos personales conectados a la red               | Equipos BYOD sin control (supuesto)                                              | 4     | 2     | 8      | Moderado  |
| R-15   | ACT-14          | Desfiguración o alteración del repositorio institucional             | Versión del software sin actualizar (supuesto)                                   | 2     | 3     | 6      | Moderado  |
| R-16   | ACT-08          | Robo de un equipo de laboratorio                                     | Equipos sin anclaje en algunas aulas (supuesto)                                  | 2     | 2     | 4      | Bajo      |
| R-17   | ACT-05 / ACT-01 | Comunicados falsos o deepfakes que suplantan a autoridades           | Sin canal oficial verificable para avisos de becas y pagos (supuesto)            | 3     | 3     | 9      | Moderado  |
| R-18   | ACT-18 / ACT-07 | Incendio en el centro de datos de la sede                            | Detección y extinción no verificadas (supuesto)                                  | 1     | 5     | 5      | Moderado  |

*Nota.* Escenarios generados o mixtos; P e I: juicio del analista.

**Tabla 13**

*Matriz de riesgos: tratamiento recomendado*

| **ID** | **Estrategia**          | **Medida de tratamiento**                                                                                                                                             | **Plazo** | **Tipo de control**       |
|--------|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------|---------------------------|
| R-01   | Mitigar                 | MFA obligatorio para personal y docentes y progresivo para estudiantes; campañas de concienciación; DMARC.                                                            | 0–30 días | Preventivo                |
| R-02   | Mitigar                 | Copia 3-2-1 con una copia inmutable; VLAN de servidores; EDR; prueba de restauración trimestral.                                                                      | 0–30 días | Preventivo y correctivo   |
| R-03   | Mitigar                 | MFA para docentes (incluido en R-01), cambio de nota cerrada solo con aprobación de Secretaría y registro de auditoría.                                               | 0–30 días | Preventivo y de monitoreo |
| R-04   | Mitigar                 | Limitar intentos, WAF, revisión OWASP (Entrega 02) y parcheo de componentes.                                                                                          | 0–30 días | Preventivo                |
| R-05   | Mitigar                 | Servicio anti-DDoS o CDN, pruebas de carga antes de matrículas y escalonar horarios por carrera.                                                                      | 1–3 meses | Preventivo                |
| R-06   | Mitigar                 | Mínimo privilegio, bloquear exportaciones masivas, DLP básico en correo y acuerdos de confidencialidad.                                                               | 1–3 meses | Preventivo y de monitoreo |
| R-07   | Mitigar                 | Publicar el certificado de CA y exigir su validación en todos los perfiles; detección de AP no autorizados.                                                           | 1–3 meses | Preventivo y de detección |
| R-08   | Mitigar                 | VLAN de laboratorios con reglas que solo permitan Internet y servicios docentes.                                                                                      | 1–3 meses | Preventivo                |
| R-09   | Evitar                  | Eliminar el acceso público o por enlace anónimo al almacenamiento del LMS: los archivos se comparten solo con usuarios autenticados; revisión trimestral de permisos. | 3–6 meses | Preventivo y de monitoreo |
| R-10   | Mitigar y transferir    | Segundo enlace por otro proveedor y SLA con penalidad.                                                                                                                | 1–3 meses | Preventivo                |
| R-11   | Mitigar                 | Protocolo de verificación (devolver la llamada, código al correo alterno) y capacitar a la mesa de ayuda.                                                             | 1–3 meses | Preventivo                |
| R-12   | Mitigar                 | Prueba mensual del generador y apagado ordenado automático.                                                                                                           | 3–6 meses | Preventivo                |
| R-13   | Transferir y mitigar    | Acuerdos de encargo de tratamiento según LOPDP y revisión anual de proveedores.                                                                                       | 3–6 meses | Preventivo                |
| R-14   | Mitigar                 | Aislamiento entre clientes en el Wi-Fi de estudiantes y filtrado DNS.                                                                                                 | 3–6 meses | Preventivo                |
| R-15   | Mitigar                 | Actualizar el software y monitorear la integridad de los archivos.                                                                                                    | 3–6 meses | Correctivo y de monitoreo |
| R-16   | Aceptar (con monitoreo) | Aceptar el riesgo residual; inventario y cámaras en accesos.                                                                                                          | 3–6 meses | De monitoreo              |
| R-17   | Mitigar                 | Canal oficial único y verificable, aviso permanente de que la institución no pide claves ni pagos por mensajes, y respuesta rápida en redes.                          | 1–3 meses | Preventivo y de monitoreo |
| R-18   | Mitigar y transferir    | Detección temprana, extinción por agente limpio, copia fuera del sitio y póliza de seguro.                                                                            | 3–6 meses | Preventivo y correctivo   |

**Tabla 14**

*Justificación de probabilidad e impacto*

| **ID** | **Justificación**                                                                                                                                                            |
|--------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| R-01   | P5: las universidades reciben campañas de phishing todos los meses y hay unas 25 000 cuentas. I4: una cuenta robada abre correo, portal y Wi-Fi y sirve para nuevos fraudes. |
| R-02   | P4: el sector educativo es uno de los más atacados por ransomware. I5: la sede quedaría sin sistemas y sin forma de recuperarlos.                                            |
| R-03   | P3: se combina con R-01 y con el incentivo de estudiantes por aprobar. I5: compromete títulos y la fe pública de la universidad.                                             |
| R-04   | P4: todo portal público recibe ataques automáticos diarios. I4: expone datos y permite trámites a nombre de otros.                                                           |
| R-05   | P3: en cada periodo de matrícula hay picos de miles de accesos simultáneos. I4: estudiantes sin poder matricularse en plazo.                                                 |
| R-06   | P3: muchos funcionarios con acceso a datos personales. I5: sanción LOPDP y daño a miles de estudiantes.                                                                      |
| R-07   | P3: montar un AP falso con el mismo nombre es sencillo en un campus. I4: la credencial capturada abre todos los servicios.                                                   |
| R-08   | P3: los estudiantes de carreras técnicas practican con herramientas de red. I4: podrían alcanzar servidores administrativos.                                                 |
| R-09   | P2: los proveedores bloquean el acceso público por defecto, pero los errores ocurren. I4: entregas y datos de estudiantes expuestos.                                         |
| R-10   | P3: cortes de fibra o del proveedor son habituales en el año. I4: la sede pierde los sistemas centralizados.                                                                 |
| R-11   | P3: técnica frecuente en ataques recientes. I4: el atacante obtiene la credencial única de un docente o funcionario.                                                         |
| R-12   | P2: hubo racionamientos eléctricos en Ecuador en 2024, aunque la sede cuenta con respaldo. I4: apagado del centro de datos.                                                  |
| R-13   | P2: pocos proveedores tratan datos masivos. I4: fuga de datos de aspirantes y graduados con responsabilidad de la institución.                                               |
| R-14   | P4: muchos dispositivos sin actualizar entran cada día. I2: con segmentación, el daño queda en la red de estudiantes.                                                        |
| R-15   | P2: objetivo de poco interés económico. I3: daño reputacional, recuperable desde respaldo.                                                                                   |
| R-16   | P2: hecho ocasional. I2: equipo sin datos sensibles y reemplazable.                                                                                                          |
| R-17   | P3: campañas de estafa con avisos falsos de becas y pagos son frecuentes. I3: estudiantes engañados y daño reputacional acotado.                                             |
| R-18   | P1: evento raro. I5: destrucción de servidores y respaldos locales.                                                                                                          |

Resultaron **3 riesgos críticos, 7 altos, 7 moderados y 1 bajo**. La Figura 2 ubica cada riesgo en el mapa de calor.

**Figura 2**

*Mapa de calor 5 × 5 de los riesgos identificados*

![Figura 2. Mapa de calor 5 × 5](../evidencias/mapa_calor_riesgos.png)

*Nota.* Elaboración propia a partir de la Tabla 12.

### Priorización justificada (3.4)

Se aplicaron tres criterios en orden: (a) el nivel de riesgo P × I; (b) a igual nivel, el que tenga impacto 5; y (c) el costo y el esfuerzo, adelantando los controles baratos y rápidos aunque el riesgo sea alto y no crítico.

**Tabla 15**

*Hoja de ruta de tratamiento*

| **Horizonte**             | **Riesgos**                              | **Acciones**                                                                                                                                                                                 |
|---------------------------|------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 0–30 días (inmediato)     | R-01, R-02, R-03, R-04                   | MFA para personal y docentes, copia inmutable de respaldos, doble aprobación de cambios de nota y protección del portal.                                                                     |
| 1–3 meses (corto plazo)   | R-05, R-06, R-07, R-08, R-10, R-11, R-17 | Anti-DDoS para matrículas, control de exportaciones, validación de certificado Wi-Fi, VLAN de laboratorios, segundo enlace, protocolo de mesa de ayuda y canal oficial contra avisos falsos. |
| 3–6 meses (mediano plazo) | R-09, R-12, R-13, R-14, R-15, R-16, R-18 | Revisión de nube y proveedores, energía e incendio, aislamiento BYOD y actualización del repositorio.                                                                                        |

El riesgo prioritario es **R-02, ransomware (NR 20)**. Empata con R-01 en nivel, pero su impacto es 5: dejaría la sede sin portal, sin base académica y sin respaldos para recuperarse. El tratamiento es mitigar en 30 días con cuatro acciones: copia 3-2-1 con una copia inmutable en la nube, una VLAN que aísle los servidores, EDR en servidores y equipos administrativos, y una prueba de restauración trimestral que mida cuánto tarda en volver el portal. R-01 (*phishing*) va en el mismo horizonte porque su control, el MFA, es rápido y barato.

R-03 es alto (NR 15), pero se adelanta a 0–30 días porque su impacto es 5 y se cubre con el mismo MFA más un cambio de procedimiento. Los demás riesgos altos y R-12 se gestionan con controles preventivos programados; R-09 se evita y queda bajo monitoreo, y R-15 se trata con controles correctivos y de monitoreo. En la matriz se usan las cuatro estrategias de tratamiento: se **mitiga** la mayoría de los riesgos; se **evita** R-09 eliminando el acceso público al almacenamiento del entorno virtual; se **transfiere** parte del impacto de R-10, R-13 y R-18 mediante acuerdos de nivel de servicio, contratos de encargo de tratamiento o una póliza de seguro; y se **acepta** R-16 con monitoreo.

### Plan básico de respuesta ante incidentes

Para el riesgo prioritario se propone la secuencia de la Tabla 16, basada en las recomendaciones de la guía de la semana 4 (UEA, 2026).

**Tabla 16**

*Respuesta ante un incidente de ransomware*

| **Fase**             | **Acción**                                                                                               |
|----------------------|----------------------------------------------------------------------------------------------------------|
| Detectar y reportar  | El usuario o el EDR reporta a la mesa de ayuda; TI confirma y abre un registro del incidente.            |
| Contener             | Desconectar de la red el equipo o servidor afectado, sin reiniciarlo; bloquear cuentas comprometidas.    |
| Conservar evidencias | Guardar registros, capturas y la nota de rescate para el análisis y una posible denuncia.                |
| Erradicar            | Identificar la vía de entrada, eliminar el malware y corregir la vulnerabilidad.                         |
| Recuperar            | Restaurar desde la copia inmutable verificada, empezando por portal y BD académica; no pagar el rescate. |
| Comunicar y aprender | Informar a autoridades y, si hubo datos personales, aplicar lo que exige la LOPDP; actualizar la matriz. |

# Conclusiones parciales

1. La información pública de la institución permitió caracterizar la sede Quito con datos verificables: cerca de 9 300 estudiantes de grado, servicios en la nube y una credencial única para portal, correo y red inalámbrica. Con esa base, 8 de los 18 activos resultaron críticos, todos ligados a la vida académica y a la identidad de los usuarios.
2. Relacionar el caso con ISO/IEC 27001/27002, NIST CSF 2.0 y CIS permitió elegir controles concretos y proporcionales. Varios de los más efectivos son cambios de configuración o de procedimiento: MFA, validar el certificado de la red inalámbrica o exigir doble aprobación para cambiar una nota.
3. La matriz identificó 3 riesgos críticos y 7 altos. La credencial única aparece detrás de varios de ellos (R-01, R-03, R-07 y R-11), por lo que protegerla con MFA reduce muchos riesgos a la vez. El *ransomware* (R-02) es el prioritario por su impacto catastrófico y se acompaña de un plan básico de respuesta.
4. Este avance deja definidos los activos, el diagrama y la matriz para las próximas entregas: el portal (R-04 y R-05) se analizará con OWASP en la entrega 02, la base académica (R-03 y R-06) en la entrega 03 y la red LAN e inalámbrica (R-07 y R-08) en la entrega 04.

# Referencias

Asamblea Nacional del Ecuador. (2021). *Ley Orgánica de Protección de Datos Personales*. Registro Oficial Suplemento 459, 26 de mayo de 2021.

Borghello, C. (2022). *Cambios en la nueva ISO/IEC 27002:2022*. Segu-Info.

Center for Internet Security. (2024). *CIS Critical Security Controls* (Versión 8.1). https://www.cisecurity.org/controls/v8-1

Chicano Tejada, E. (2023). *Auditoría de seguridad informática* (1.ª ed.). IC Editorial.

European Union Agency for Cybersecurity. (2024). *ENISA threat landscape 2024*. ENISA. https://www.enisa.europa.eu/publications/enisa-threat-landscape-2024

Giménez Albacete, J. F. (2023). *Seguridad en equipos informáticos* (1.ª ed.). IC Editorial.

Institución de Educación Superior \[IES\]. (2016). *Ampliación del entorno virtual de aprendizaje con un repositorio en la nube* \[Noticia institucional; datos de identificación omitidos para anonimizar el caso\].

Institución de Educación Superior \[IES\]. (2025). *Informe de rendición de cuentas 2024* \[Documento institucional; datos de identificación omitidos para anonimizar el caso\].

Institución de Educación Superior \[IES\]. (s.f.-a). *Servicios del área de Tecnologías de la Información* \[Página web institucional; datos de identificación omitidos\]. Consultado el 18 de diciembre de 2026.

Institución de Educación Superior \[IES\]. (s.f.-b). *Instructivo de conexión a la red inalámbrica de estudiantes* \[Documento institucional; datos de identificación omitidos\]. Consultado el 18 de diciembre de 2026.

Institución de Educación Superior \[IES\]. (s.f.-c). *Proceso de soporte técnico para estudiantes* \[Documento institucional; datos de identificación omitidos\]. Consultado el 18 de diciembre de 2026.

Institución de Educación Superior \[IES\]. (s.f.-d). *Manual de usuario: gestión de solicitudes de estudiantes* \[Documento institucional; datos de identificación omitidos\]. Consultado el 18 de diciembre de 2026.

International Organization for Standardization & International Electrotechnical Commission. (2022a). *ISO/IEC 27001:2022. Information security, cybersecurity and privacy protection — Information security management systems — Requirements*. ISO.

International Organization for Standardization & International Electrotechnical Commission. (2022b). *ISO/IEC 27002:2022. Information security, cybersecurity and privacy protection — Information security controls*. ISO.

International Organization for Standardization & International Electrotechnical Commission. (2022c). *ISO/IEC 27005:2022. Information security, cybersecurity and privacy protection — Guidance on managing information security risks*. ISO.

Joint Task Force Transformation Initiative. (2012). *Guide for conducting risk assessments* (NIST Special Publication 800-30 Rev. 1). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.SP.800-30r1

National Institute of Standards and Technology. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29). https://doi.org/10.6028/NIST.CSWP.29

Universidad Estatal Amazónica. (2026). *Seguridad Informática: guías de estudio de las semanas 1 a 4* \[Material de clase\]. Carrera de Ingeniería en Tecnologías de la Información.

Verizon. (2024). *2024 Data breach investigations report*. https://www.verizon.com/business/resources/reports/dbir/

*Nota.* La LOPDP (2021), NIST SP 800-30 (2012) y la noticia institucional de 2016 superan los cinco años de antigüedad; se usan de forma excepcional por ser, respectivamente, la ley vigente, la guía de referencia aún en uso y la única fuente pública sobre la infraestructura del entorno virtual. Las referencias de la institución se presentan anonimizadas.

# Anexos

Todos los anexos están en la carpeta *evidencias/* del repositorio de la entrega 01.

1. **Anexo 1.** 01_fuentes_primarias_web_y_rendicion_cuentas_dic2026.md: fuentes F1–F7 anonimizadas, datos públicos y contexto (1.1 y 1.2).
2. **Anexo 2.** 02_inventario_y_clasificacion_activos_cid.md: inventario y valoración CID de 18 activos con su justificación.
3. **Anexo 3.** 03_diagrama_general_entorno_inicial.md, diagrama_entorno_inicial_ies.png y .svg, y diagrama_entorno_inicial_ies.drawio.png (editable en draw.io).
4. **Anexo 4.** 04_tablas_controles_y_matriz_riesgos.md: secciones 2 y 3 completas, ataques, mapa de calor, priorización y respuesta a incidentes.
5. **Anexo 5.** 05_registro_procedencia_datos.md: datos públicos frente a generados.
6. **Anexo 6.** inventario_y_matriz_riesgos.xlsx: inventario, matriz, tabla relacional y amenazas en hoja de cálculo con fórmulas.
