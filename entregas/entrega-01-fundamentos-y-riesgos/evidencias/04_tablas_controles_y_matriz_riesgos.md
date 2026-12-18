# Evidencia 04 — Fundamentos, controles, ataques, matriz de riesgos y priorización (Guía, secciones 2 y 3)

> **Caso:** Institución de Educación Superior (IES) — Sede Quito y servicios institucionales compartidos (caso real anonimizado). Caso real anonimizado: se omiten el nombre de la institución, sus enlaces y los nombres de sus sistemas, y las cifras públicas se redondean. Toda la configuración interna (red, servidores, controles y vulnerabilidades) es un **modelo generado** con fines académicos: no describe la infraestructura real de la institución ni afirma que tenga esas debilidades. No se realizaron escaneos, pruebas ni accesos a sus sistemas, y no se usaron datos personales. Etiquetas: **Público verificado** (con fuente F1–F7), **Mixto** (existe públicamente; la configuración es generada), **Generado** (supuesto verosímil) y **Juicio del analista** (valoraciones CID, P e I). Ver [`05_registro_procedencia_datos.md`](./05_registro_procedencia_datos.md).

## 1. Conceptos básicos aplicados al caso (2.1)

| Concepto | Cómo se aplica en la IES | Brecha en el modelo |
| :--- | :--- | :--- |
| Confidencialidad | Solo Secretaría y el propio estudiante ven su expediente; el docente ve únicamente las notas de su curso (necesidad de conocer). | Una credencial única robada expone portal, correo y Wi-Fi a la vez. |
| Integridad | Una calificación registrada solo cambia con solicitud aprobada y queda registrada; un título no puede emitirse con notas alteradas. | Supuesto: cuentas docentes sin MFA pueden modificar notas si son robadas. |
| Disponibilidad | Portal y LMS deben estar arriba en matrículas y en evaluaciones en línea (cerca de 1 900 estudiantes en línea). | Supuesto: un solo enlace WAN hacia la matriz y sin anti-DDoS. |
| Autenticación | Algo que el usuario sabe (contraseña) más algo que tiene (app autenticadora) para portal y correo. | Supuesto: MFA opcional; hoy basta la contraseña. |
| Autorización | Roles: estudiante, docente, secretaría, financiero y administrador, cada uno con mínimo privilegio. | Supuesto: permisos heredados de cargos anteriores sin revisión periódica. |
| Trazabilidad | Debe quedar registro de quién cambió una nota, quién exportó datos y desde dónde. | Supuesto: logs dispersos por sistema, sin correlación central. |
| No repudio | El docente no puede negar haber registrado una nota: firma con su cuenta nominal y hora del servidor; las actas se firman electrónicamente. | Supuesto: actas aún impresas en algunas carreras. |
| Continuidad de servicios | Si cae el centro de datos de la sede, los servicios críticos deben levantarse desde la matriz o la nube (BCP y DRP). | Supuesto: DRP sin pruebas periódicas. |

## 2. Relación con estándares y modelos (2.2)

| Estándar o modelo | Qué aporta | Uso en este caso |
| :--- | :--- | :--- |
| ISO/IEC 27001:2022 | Requisitos del SGSI: contexto (cl. 4), liderazgo (cl. 5), valoración y tratamiento de riesgos (cl. 6.1.2 y 6.1.3), operación (cl. 8) y mejora (cl. 10). | Marco de gestión. Este avance cubre contexto, inventario y valoración de riesgos de la sede. |
| ISO/IEC 27002:2022 | 93 controles en 4 temas: organizacionales (5.x), de personas (6.x), físicos (7.x) y tecnológicos (8.x). | Catálogo de donde salen los controles: 8.5 autenticación segura, 8.13 respaldo, 8.22 segregación de redes, 6.3 concienciación. |
| ISO/IEC 27005:2022 | Guía para gestionar riesgos de seguridad de la información. | Método de la matriz: identificar, analizar (P × I), evaluar y tratar. |
| NIST CSF 2.0 | Funciones Gobernar, Identificar, Proteger, Detectar, Responder y Recuperar. | Ubica cada control en una función y subcategoría. |
| CIS Controls v8.1 | Controles priorizados; IG2 para organizaciones con área de TI dedicada y datos sensibles. | Una institución grande con área de TI propia encaja en IG2. |
| LOPDP y buenas prácticas | La LOPDP exige medidas proporcionales al riesgo sobre datos personales; NIST SP 800-30 aporta escalas de valoración. | Justifica tratar como prioritarios los riesgos sobre datos de estudiantes. |
| Políticas internas | Política de seguridad de enfoque prohibitivo y políticas de uso aceptable, contraseñas, respaldo y acceso remoto. | Se proponen como base de gobierno; el estado real de las políticas de la institución no se conoce. |

## 3. Medidas de seguridad física y lógica (2.3)

| Medida | Tipo | Propuesta para el caso | ISO/IEC 27002:2022 |
| :--- | :--- | :--- | :--- |
| Control de acceso físico | Física | Tarjeta y registro de ingreso al centro de datos y cuartos de telecomunicaciones; cámaras en accesos. | 7.2, 7.4 |
| Protección de equipos | Física | Energía ininterrumpida, generador probado mensualmente, climatización redundante y anclaje de equipos de laboratorio. | 7.8, 7.11 |
| Copias de seguridad | Lógica | Esquema 3-2-1 con una copia inmutable en la nube; prueba de restauración trimestral. | 8.13 |
| Antivirus o EDR | Lógica | EDR en servidores y equipos administrativos; congelamiento de imagen en laboratorios. | 8.7 |
| Actualización de sistemas | Lógica | Ventanas de parcheo mensuales y gestión de vulnerabilidades en servicios expuestos. | 8.8 |
| Gestión de contraseñas | Lógica | MFA obligatorio para docentes y personal, y progresivo para estudiantes; contraseñas de 12 o más caracteres. | 5.17, 8.5 |
| Políticas de usuarios | Lógica | Roles por cargo, revisión semestral de permisos y baja automática al terminar la relación. | 5.15, 5.18, 8.2 |
| Registro de eventos | Lógica | Centralizar logs de portal, directorio y BD en un SIEM y guardarlos 12 meses. | 8.15, 8.16 |
| Segmentación de red | Lógica | VLAN separadas para laboratorios, Wi-Fi estudiantes, personal, servidores y gestión. | 8.22 |
| Cifrado de información | Lógica | TLS en todos los servicios, cifrado de BD con datos personales y de respaldos. | 8.24 |

Se separa la **política** (qué está permitido) de los **mecanismos** que la hacen cumplir (MFA, ACL, cifrado, certificados).

## 4. Tabla relacional activo – amenaza – vulnerabilidad – impacto – control (2.4)

| Activo | Amenaza | Vulnerabilidad | Impacto | Control ISO 27002 / CIS v8.1 | NIST CSF 2.0 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ACT-06 / ACT-05 | Phishing y robo de credenciales | Credencial única para todos los servicios; MFA no obligatorio (supuesto) | Acceso a correo, portal y Wi-Fi de la víctima | ISO 8.5, 6.3 / CIS 6.3–6.5, 14 | PR.AA-03, PR.AT-01 |
| ACT-07 / ACT-17 | Ransomware | Respaldos en la misma red; sin copia inmutable (supuesto) | Servicios de la sede detenidos; pérdida de datos | ISO 8.13, 8.22, 8.7 / CIS 11, 12, 10 | PR.DS-11, RC.RP-01 |
| ACT-01 | Ataque al portal (relleno de credenciales, inyección) | Sin limitación de intentos ni WAF (supuesto) | Exposición de datos y trámites fraudulentos | ISO 8.26, 8.28 / CIS 16 | ID.RA-01, PR.PS-02 |
| ACT-02 | Alteración de calificaciones | Cuentas docentes sin MFA; cambios sin doble aprobación (supuesto) | Títulos con notas falsas; daño a la fe pública | ISO 5.15, 8.5, 8.15 / CIS 6, 8 | PR.AA-05, DE.CM-03 |
| ACT-13 | Fuga por usuario interno | Exportación masiva sin registro (supuesto) | Sanciones LOPDP y daño a estudiantes | ISO 5.34, 8.12, 8.15 / CIS 3 | PR.DS-01, DE.CM-03 |
| ACT-11 | Punto de acceso falso (evil twin) | Clientes que no validan el certificado del servidor (instructivo Linux, F3) | Captura de la credencial única | ISO 8.20, 8.24 / CIS 12 | PR.IR-01, PR.DS-02 |
| ACT-08 / ACT-10 | Movimiento lateral desde laboratorios | Segmentación insuficiente (supuesto) | Acceso a servidores administrativos | ISO 8.22 / CIS 12 | PR.IR-01 |
| ACT-16 | Caída del enlace WAN | Un solo enlace hacia la matriz (supuesto) | Sede sin sistemas centralizados | ISO 8.14, 5.30 / CIS 12 | PR.IR-03 |
| ACT-04 | Mala configuración en la nube | Permisos de almacenamiento sin revisión (supuesto) | Exposición de material y entregas de estudiantes | ISO 5.23, 8.9 / CIS 4, 3 | GV.SC-07, PR.PS-01 |
| ACT-15 | Terceros que tratan datos | Contratos sin cláusulas de protección de datos (supuesto) | Fuga de datos de aspirantes y graduados | ISO 5.19–5.21 / CIS 15 | GV.SC-05 |

### 4.1 Justificación de los controles prioritarios

- **MFA (ISO 8.5, CIS 6.3–6.5, PR.AA-03):** la credencial única multiplica el daño de cada robo; el segundo factor corta la mayoría de accesos con credenciales robadas por phishing, AP falsos o mesa de ayuda.
- **Copia inmutable 3-2-1 (ISO 8.13, CIS 11, PR.DS-11):** es lo único que permite recuperar la sede ante ransomware; los otros controles reducen la probabilidad pero no garantizan la recuperación.
- **Doble aprobación de cambios de nota (ISO 5.15, 8.15):** protege la integridad de títulos con un cambio de procedimiento, sin costo tecnológico.
- **Validar el certificado del servidor en el Wi-Fi (ISO 8.20, 8.24):** el instructivo público para Linux indica conectarse sin certificado de CA; exigir su validación impide que un AP falso capture credenciales.
- **Segmentar laboratorios (ISO 8.22, CIS 12):** aísla el espacio donde más se experimenta con herramientas de red.

## 5. Amenazas físicas y lógicas, internas y externas (3.1)

Clasificadas también por su efecto en el sistema: intercepción, modificación, interrupción o generación.

| Amenaza | Naturaleza | Origen | Efecto | Cómo se presenta en el caso |
| :--- | :--- | :--- | :--- | :--- |
| Malware / ransomware | Lógica | Externa | Interrupción y modificación | Ingresa por correo, laboratorios o equipos BYOD y cifra servidores de la sede. |
| Phishing | Lógica | Externa | Intercepción | Correos masivos a unas 25 000 cuentas que imitan avisos de matrícula, becas o del propio correo institucional. |
| Robo de credenciales | Lógica | Externa | Intercepción | Una sola contraseña abre portal, correo, plataforma académica y Wi-Fi. |
| Ingeniería social | Lógica | Externa | Intercepción | Llamada a la mesa de ayuda haciéndose pasar por un docente para restablecer su clave. |
| Accesos no autorizados | Lógica | Interna/Externa | Intercepción y modificación | Cuentas docentes o administrativas usadas por terceros para ver o cambiar datos. |
| Ataques a servicios web y DDoS | Lógica | Externa | Interrupción y generación | Relleno de credenciales o inyección contra el portal; botnets que lo saturan en matrículas. |
| Ataques a bases de datos | Lógica | Interna/Externa | Intercepción y modificación | Consulta, exportación o alteración masiva de la BD académica. |
| Interceptación inalámbrica | Lógica | Externa | Intercepción | Punto de acceso falso con el mismo nombre que la red de estudiantes para capturar credenciales. |
| Fake news y deepfakes | Lógica | Externa | Generación | Comunicados falsos de becas o matrícula y audios o videos que suplantan a autoridades. |
| Fallas de configuración | Lógica | Interna | Intercepción | Permisos abiertos en el almacenamiento en la nube del LMS. |
| Errores humanos y pérdida de información | Lógica | Interna | Modificación e interrupción | Registro equivocado de notas, borrado accidental o respaldos que no restauran. |
| Acceso físico no autorizado | Física | Interna/Externa | Intercepción | Ingreso al centro de datos o a un cuarto de telecomunicaciones; equipo desbloqueado en una oficina. |
| Interceptación física de la red | Física | Interna | Intercepción | Equipo en modo bridge conectado entre un switch y un servidor en un punto de red expuesto. |
| Incendio y falla de servicios auxiliares | Física | Externa | Interrupción | Fuego, corte eléctrico prolongado o falla de climatización en el centro de datos. |
| Robo o daño de equipos | Física | Interna/Externa | Interrupción | Robo de equipos de laboratorio o daño por golpes y líquidos. |

## 6. Ataques a gran escala y lección para el caso

| Caso | Qué ocurrió | Lección para la IES |
| :--- | :--- | :--- |
| Estonia, 2007 | Ataques DDoS dejaron fuera de servicio portales del gobierno y la banca. | Un portal de matrículas sin protección anti-DDoS puede caer en el peor momento (R-05). |
| Stuxnet, 2010 | Malware introducido por USB dañó equipos industriales aprovechando vulnerabilidades de día cero. | Los medios extraíbles en laboratorios y oficinas son una vía real de ingreso (R-02, R-08). |
| DDoS de 2016 (botnet de dispositivos IoT) | Una botnet de cámaras y routers inseguros afectó grandes servicios en Norteamérica y Europa. | Los dispositivos BYOD e IoT del campus pueden terminar formando parte de una botnet (R-14). |

## 7. Perfiles de atacantes (3.2)

| Perfil | Motivación o comportamiento | Probabilidad de actuar | Riesgos asociados |
| :--- | :--- | :--- | :--- |
| Usuario interno negligente | Personal o docente que cae en phishing o envía datos por error. | Alta | R-01, R-14 |
| Usuario interno malintencionado | Funcionario que vende datos o altera notas a cambio de dinero. | Media | R-03, R-06 |
| Atacante externo | Busca servicios expuestos como el portal o el LMS. | Media | R-04, R-09 |
| Ciberdelincuente | Grupo de ransomware que ataca universidades por su volumen de datos. | Alta | R-02 |
| Bot automatizado | Relleno de credenciales y saturación del portal. | Muy alta | R-04, R-05 |
| Competidor desleal | Interés en la base de aspirantes del CRM. | Baja | R-13 |
| Actor oportunista | Estudiante curioso que prueba la red desde un laboratorio o monta un Wi-Fi falso. | Media | R-07, R-08, R-16 |
| Estafador / desinformador | Difunde avisos falsos o deepfakes para cobrar pagos o dañar la reputación. | Media | R-17 |

## 8. Escalas de valoración (adaptadas de NIST SP 800-30 e ISO/IEC 27005)

**Probabilidad (P):**

| Valor | Nivel | Criterio |
| :--- | :--- | :--- |
| 1 | Raro | Menos de una vez en 5 años |
| 2 | Improbable | Una vez en 2 a 5 años |
| 3 | Posible | Una vez al año |
| 4 | Probable | Varias veces al año |
| 5 | Casi seguro | Mensual o más |

**Impacto (I):**

| Valor | Nivel | Criterio |
| :--- | :--- | :--- |
| 1 | Insignificante | Molestia interna sin efecto en estudiantes |
| 2 | Menor | Retraso de horas en un servicio no crítico |
| 3 | Moderado | Afecta a un grupo de estudiantes o a un área por un día |
| 4 | Mayor | Servicio crítico caído en la sede o datos de muchas personas expuestos |
| 5 | Catastrófico | Pérdida de datos académicos, sedes sin servicio varios días o fuga masiva con sanción |

**Nivel de riesgo (NR = P × I):** Crítico 16–25 · Alto 10–15 · Moderado 5–9 · Bajo 1–4.

## 9. Matriz básica de riesgos (3.3)

| ID | Activo | Amenaza | Vulnerabilidad | P | I | NR | Nivel | Tratamiento y medida | Plazo | Tipo de control | Origen |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| R-01 | ACT-06 / ACT-05 | Phishing y robo de la credencial institucional | Credencial única para todos los servicios (F2–F4); MFA no obligatorio (supuesto) | 5 | 4 | 20 | Crítico | Mitigar: MFA obligatorio para personal y docentes y progresivo para estudiantes; campañas de concienciación; DMARC. | 0–30 días | Preventivo | Mixto / P e I: juicio del analista |
| R-02 | ACT-07 / ACT-17 | Ransomware que cifra servidores y respaldos de la sede | Respaldos en la misma red y sin copia inmutable (supuesto) | 4 | 5 | 20 | Crítico | Mitigar: Copia 3-2-1 con una copia inmutable; VLAN de servidores; EDR; prueba de restauración trimestral. | 0–30 días | Preventivo y correctivo | Generado / P e I: juicio del analista |
| R-03 | ACT-02 | Alteración de calificaciones con una cuenta docente comprometida | Sin MFA para docentes; cambios de nota sin doble aprobación (supuesto) | 3 | 5 | 15 | Alto | Mitigar: MFA para docentes (incluido en R-01), cambio de nota cerrada solo con aprobación de Secretaría y registro de auditoría. | 0–30 días | Preventivo y de monitoreo | Generado / P e I: juicio del analista |
| R-04 | ACT-01 | Ataque al portal institucional (relleno de credenciales o inyección) | Sin limitación de intentos ni WAF (supuesto) | 4 | 4 | 16 | Crítico | Mitigar: Limitar intentos, WAF, revisión OWASP (Entrega 02) y parcheo de componentes. | 0–30 días | Preventivo | Generado / P e I: juicio del analista |
| R-05 | ACT-01 | Saturación o denegación de servicio del portal en matrículas | Capacidad dimensionada para carga normal; sin anti-DDoS (supuesto) | 3 | 4 | 12 | Alto | Mitigar: Servicio anti-DDoS o CDN, pruebas de carga antes de matrículas y escalonar horarios por carrera. | 1–3 meses | Preventivo | Generado / P e I: juicio del analista |
| R-06 | ACT-13 | Fuga de datos personales por un usuario interno | Exportación masiva sin registro ni alerta (supuesto) | 3 | 5 | 15 | Alto | Mitigar: Mínimo privilegio, bloquear exportaciones masivas, DLP básico en correo y acuerdos de confidencialidad. | 1–3 meses | Preventivo y de monitoreo | Generado / P e I: juicio del analista |
| R-07 | ACT-11 | Punto de acceso falso que captura la credencial institucional | Clientes que no validan el certificado del servidor (instructivo Linux, F3) | 3 | 4 | 12 | Alto | Mitigar: Publicar el certificado de CA y exigir su validación en todos los perfiles; detección de AP no autorizados. | 1–3 meses | Preventivo y de detección | Mixto / P e I: juicio del analista |
| R-08 | ACT-08 / ACT-10 | Movimiento lateral desde los laboratorios a la red administrativa | Segmentación insuficiente entre laboratorios y servidores (supuesto) | 3 | 4 | 12 | Alto | Mitigar: VLAN de laboratorios con reglas que solo permitan Internet y servicios docentes. | 1–3 meses | Preventivo | Generado / P e I: juicio del analista |
| R-09 | ACT-04 | Exposición de archivos del LMS por mala configuración en la nube | Permisos del almacenamiento en la nube sin revisión periódica (supuesto) | 2 | 4 | 8 | Moderado | Evitar: Eliminar el acceso público o por enlace anónimo al almacenamiento del LMS: los archivos se comparten solo con usuarios autenticados; revisión trimestral de permisos. | 3–6 meses | Preventivo y de monitoreo | Mixto / P e I: juicio del analista |
| R-10 | ACT-16 | Caída del enlace WAN hacia la matriz | Un solo enlace sin redundancia (supuesto) | 3 | 4 | 12 | Alto | Mitigar y transferir: Segundo enlace por otro proveedor y SLA con penalidad. | 1–3 meses | Preventivo | Generado / P e I: juicio del analista |
| R-11 | ACT-06 | Ingeniería social a la mesa de ayuda para restablecer una contraseña | Verificación de identidad débil por teléfono (supuesto) | 3 | 4 | 12 | Alto | Mitigar: Protocolo de verificación (devolver la llamada, código al correo alterno) y capacitar a la mesa de ayuda. | 1–3 meses | Preventivo | Generado / P e I: juicio del analista |
| R-12 | ACT-18 | Corte eléctrico prolongado en la sede | Autonomía de energía no probada (supuesto) | 2 | 4 | 8 | Moderado | Mitigar: Prueba mensual del generador y apagado ordenado automático. | 3–6 meses | Preventivo | Generado / P e I: juicio del analista |
| R-13 | ACT-15 | Tratamiento de datos por terceros sin garantías | Contratos sin cláusulas de protección de datos (supuesto) | 2 | 4 | 8 | Moderado | Transferir y mitigar: Acuerdos de encargo de tratamiento según LOPDP y revisión anual de proveedores. | 3–6 meses | Preventivo | Generado / P e I: juicio del analista |
| R-14 | ACT-12 | Malware en dispositivos personales conectados a la red | Equipos BYOD sin control (supuesto) | 4 | 2 | 8 | Moderado | Mitigar: Aislamiento entre clientes en el Wi-Fi de estudiantes y filtrado DNS. | 3–6 meses | Preventivo | Generado / P e I: juicio del analista |
| R-15 | ACT-14 | Desfiguración o alteración del repositorio institucional | Versión del software sin actualizar (supuesto) | 2 | 3 | 6 | Moderado | Mitigar: Actualizar el software y monitorear la integridad de los archivos. | 3–6 meses | Correctivo y de monitoreo | Generado / P e I: juicio del analista |
| R-16 | ACT-08 | Robo de un equipo de laboratorio | Equipos sin anclaje en algunas aulas (supuesto) | 2 | 2 | 4 | Bajo | Aceptar (con monitoreo): Aceptar el riesgo residual; inventario y cámaras en accesos. | 3–6 meses | De monitoreo | Generado / P e I: juicio del analista |
| R-17 | ACT-05 / ACT-01 | Comunicados falsos o deepfakes que suplantan a autoridades | Sin canal oficial verificable para avisos de becas y pagos (supuesto) | 3 | 3 | 9 | Moderado | Mitigar: Canal oficial único y verificable, aviso permanente de que la institución no pide claves ni pagos por mensajes, y respuesta rápida en redes. | 1–3 meses | Preventivo y de monitoreo | Generado / P e I: juicio del analista |
| R-18 | ACT-18 / ACT-07 | Incendio en el centro de datos de la sede | Detección y extinción no verificadas (supuesto) | 1 | 5 | 5 | Moderado | Mitigar y transferir: Detección temprana, extinción por agente limpio, copia fuera del sitio y póliza de seguro. | 3–6 meses | Preventivo y correctivo | Generado / P e I: juicio del analista |

**Resumen:** 3 críticos (R-01, R-02, R-04) · 7 altos · 7 moderados · 1 bajo (18 escenarios).

### 9.1 Justificación de probabilidad e impacto

| ID | Justificación de P e I |
| :--- | :--- |
| R-01 | P5: las universidades reciben campañas de phishing todos los meses y hay unas 25 000 cuentas. I4: una cuenta robada abre correo, portal y Wi-Fi y sirve para nuevos fraudes. |
| R-02 | P4: el sector educativo es uno de los más atacados por ransomware. I5: la sede quedaría sin sistemas y sin forma de recuperarlos. |
| R-03 | P3: se combina con R-01 y con el incentivo de estudiantes por aprobar. I5: compromete títulos y la fe pública de la universidad. |
| R-04 | P4: todo portal público recibe ataques automáticos diarios. I4: expone datos y permite trámites a nombre de otros. |
| R-05 | P3: en cada periodo de matrícula hay picos de miles de accesos simultáneos. I4: estudiantes sin poder matricularse en plazo. |
| R-06 | P3: muchos funcionarios con acceso a datos personales. I5: sanción LOPDP y daño a miles de estudiantes. |
| R-07 | P3: montar un AP falso con el mismo nombre es sencillo en un campus. I4: la credencial capturada abre todos los servicios. |
| R-08 | P3: los estudiantes de carreras técnicas practican con herramientas de red. I4: podrían alcanzar servidores administrativos. |
| R-09 | P2: los proveedores bloquean el acceso público por defecto, pero los errores ocurren. I4: entregas y datos de estudiantes expuestos. |
| R-10 | P3: cortes de fibra o del proveedor son habituales en el año. I4: la sede pierde los sistemas centralizados. |
| R-11 | P3: técnica frecuente en ataques recientes. I4: el atacante obtiene la credencial única de un docente o funcionario. |
| R-12 | P2: hubo racionamientos eléctricos en Ecuador en 2024, aunque la sede cuenta con respaldo. I4: apagado del centro de datos. |
| R-13 | P2: pocos proveedores tratan datos masivos. I4: fuga de datos de aspirantes y graduados con responsabilidad de la institución. |
| R-14 | P4: muchos dispositivos sin actualizar entran cada día. I2: con segmentación, el daño queda en la red de estudiantes. |
| R-15 | P2: objetivo de poco interés económico. I3: daño reputacional, recuperable desde respaldo. |
| R-16 | P2: hecho ocasional. I2: equipo sin datos sensibles y reemplazable. |
| R-17 | P3: campañas de estafa con avisos falsos de becas y pagos son frecuentes. I3: estudiantes engañados y daño reputacional acotado. |
| R-18 | P1: evento raro. I5: destrucción de servidores y respaldos locales. |

## 10. Mapa de calor

![Mapa de calor](./mapa_calor_riesgos.png)

## 11. Priorización justificada (3.4)

**Criterios, en este orden:** (1) nivel de riesgo P × I; (2) a igual nivel, el que tenga impacto 5; (3) costo y esfuerzo: si el control es barato y rápido, se adelanta aunque el riesgo sea Alto.

| Horizonte | Riesgos | Acciones |
| :--- | :--- | :--- |
| 0–30 días (inmediato) | R-01, R-02, R-03, R-04 | MFA para personal y docentes, copia inmutable de respaldos, doble aprobación de cambios de nota y protección del portal. |
| 1–3 meses (corto plazo) | R-05, R-06, R-07, R-08, R-10, R-11, R-17 | Anti-DDoS para matrículas, control de exportaciones, validación de certificado Wi-Fi, VLAN de laboratorios, segundo enlace, protocolo de mesa de ayuda y canal oficial contra avisos falsos. |
| 3–6 meses (mediano plazo) | R-09, R-12, R-13, R-14, R-15, R-16, R-18 | Revisión de nube y proveedores, energía e incendio, aislamiento BYOD y actualización del repositorio. |

**Riesgo prioritario: R-02 (ransomware, NR 20).** Empata con R-01 en nivel, pero su impacto es 5: dejaría a la sede sin portal, sin BD académica y sin respaldos para recuperarse. R-01 (phishing) va en el mismo horizonte porque su control, el MFA, es rápido y barato.

**R-03 se adelanta a 0–30 días** aunque es Alto (NR 15): su impacto es 5 y se cubre con el mismo MFA de R-01 más un cambio de procedimiento.

**Tipo de control por grupo:**
- **Atención inmediata:** R-01, R-02, R-03, R-04.
- **Controles preventivos programados:** R-05, R-06, R-07, R-08, R-10, R-11, R-12, R-13, R-14, R-17, R-18.
- **Correctivos y de monitoreo:** R-09 (además de evitarse el acceso público), R-15.
- **Riesgo aceptado con monitoreo:** R-16.

**Las cuatro estrategias de tratamiento se usan en la matriz:** *mitigar* (la mayoría), *evitar* (R-09: se elimina el acceso público al almacenamiento del LMS), *transferir* parcialmente (R-10, R-13 y R-18, mediante SLA, contratos de encargo de tratamiento o seguro) y *aceptar* con monitoreo (R-16).

## 12. Plan básico de respuesta ante incidentes (ransomware)

| Fase | Acción |
| :--- | :--- |
| Detectar y reportar | El usuario o el EDR reporta a la mesa de ayuda; TI confirma y abre un registro del incidente. |
| Contener | Desconectar de la red el equipo o servidor afectado, sin reiniciarlo; bloquear cuentas comprometidas. |
| Conservar evidencias | Guardar registros, capturas y la nota de rescate para el análisis y una posible denuncia. |
| Erradicar | Identificar la vía de entrada, eliminar el malware y corregir la vulnerabilidad. |
| Recuperar | Restaurar desde la copia inmutable verificada, empezando por portal y BD académica; no pagar el rescate. |
| Comunicar y aprender | Informar a autoridades y, si hubo datos personales, aplicar lo que exige la LOPDP; actualizar la matriz. |
