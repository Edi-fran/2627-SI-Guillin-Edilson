---
marp: true
theme: default
paginate: true
size: 16:9
header: "UEA · Seguridad Informática (UEA-L-UFPTI-015) · Entregable No. 1"
footer: "Caso de estudio: Institución de Educación Superior (IES), Sede Quito — caso real anonimizado · Edilson Francisco Guillin Carrion"
style: |
  section { font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif; font-size: 24px; padding: 48px 60px; }
  h1 { color: #14213D; font-size: 40px; }
  h2 { color: #14213D; font-size: 32px; }
  table { font-size: 19px; width: 100%; }
  blockquote { background: #EEF1F6; border-left: 5px solid #C0392B; padding: 10px 18px; font-size: 21px; }
---

<!-- _paginate: false -->
<!-- _header: "" -->

# Fundamentos, entorno organizacional y gestión de riesgos
## Entregable No. 1 — Guía de Prácticas #01

**Caso:** Institución de Educación Superior (IES), Sede Quito — caso real anonimizado
**Universidad Estatal Amazónica** · Seguridad Informática (`UEA-L-UFPTI-015`)
**Estudiante:** Edilson Francisco Guillin Carrion · **Paralelo:** B · **Docente:** Gustavo Fernández · Diciembre de 2026

> Fuente editable del PDF. La versión para proyectar es [`DIAPOSITIVAS_AVANCE_01.pdf`](./DIAPOSITIVAS_AVANCE_01.pdf) (y [`.pptx`](./DIAPOSITIVAS_AVANCE_01.pptx)).

---

## 1. El caso: una IES en Quito

| ~9 300 | ~24 000 | ~1 900 | 1 |
| :-: | :-: | :-: | :-: |
| estudiantes de grado en Quito 🟢 | estudiantes de grado en total 🟢 | en modalidad en línea 🟢 | credencial para portal, correo y Wi-Fi 🟢 |

- Universidad real **anonimizada**: sin nombre, enlaces ni nombres de sistemas; cifras redondeadas.
- Datos de su rendición de cuentas 2024 e instructivos públicos de TI; análisis de la Sede Quito.
- La red interna, los servidores y las debilidades son un **modelo generado** 🟣, no la red real.

> Solo lectura pasiva de documentos públicos: sin escaneos, pruebas ni accesos a sistemas de la institución.

---

## 2. 18 activos clasificados por C, I y D

**8 críticos (8–9) · 8 altos (6–7) · 2 medios (4–5)**

| ID | Activo crítico | C-I-D |
| :-: | :--- | :-: |
| ACT-01 | Portal institucional y área privada | 3-3-3 |
| ACT-02 | BD de gestión académica | 3-3-2 |
| ACT-03 | BD financiera | 3-3-2 |
| ACT-04 | Entorno virtual de aprendizaje | 2-3-3 |
| ACT-06 | Directorio de identidades | 3-3-3 |
| ACT-07 | Servidores virtualizados del centro de datos de la sede | 2-3-3 |
| ACT-10 | Red LAN del campus | 2-3-3 |
| ACT-17 | Sistema de respaldos | 3-3-2 |

> El directorio de identidades (ACT-06) tiene 3-3-3: una sola credencial abre todos los servicios.

---

## 3. Diagrama inicial del entorno

![w:820](../evidencias/diagrama_entorno_inicial_ies.png)

- ⚠️ **Credencial única:** portal, correo, plataforma académica y Wi-Fi con la misma clave 🟢.
- ⚠️ **Wi-Fi sin validar certificado:** el instructivo para Linux indica conectar sin CA 🟢.
- ⚠️ **Respaldos expuestos:** sin copia inmutable 🟣.

---

## 4. Ocho fundamentos aplicados a la IES

| Concepto | Aplicación |
| :--- | :--- |
| Confidencialidad | El docente ve solo las notas de su curso; Secretaría, el expediente. |
| Integridad | Una nota cerrada cambia solo con aprobación y queda registrada. |
| Disponibilidad | Portal y LMS disponibles en matrículas y evaluaciones en línea. |
| Autenticación | Contraseña + app autenticadora (MFA). |
| Autorización | Roles con mínimo privilegio: estudiante, docente, secretaría. |
| Trazabilidad | Saber quién cambió una nota o exportó datos. |
| No repudio | Actas firmadas con cuenta nominal y firma electrónica. |
| Continuidad | BCP y DRP para levantar servicios desde la matriz o la nube. |

---

## 5. Estándares y controles prioritarios

1. **ISO/IEC 27001:2022** — marco del SGSI: contexto, valoración y tratamiento del riesgo (cl. 6.1.2 y 6.1.3).
2. **ISO/IEC 27002:2022** — 8.5 autenticación segura (MFA), 8.13 respaldo, 8.22 segregación de redes, 6.3 concienciación.
3. **NIST CSF 2.0** — PR.AA-03 autenticación, PR.DS-11 respaldos, RC.RP-01 recuperación.
4. **CIS v8.1 · IG2** — institución grande con área de TI propia y datos sensibles.

> Física: acceso al centro de datos, energía y climatización. Lógica: MFA, VLAN, EDR, cifrado y logs. Política prohibitiva.

---

## 6. Amenazas físicas, lógicas y ataques reales

**15 amenazas: 11 lógicas y 4 físicas**, clasificadas por efecto:
- **Intercepción:** phishing, AP falso, *bridge* en la red · **Modificación:** cambio de notas, alteración de BD
- **Interrupción:** ransomware, DDoS, incendio, corte eléctrico · **Generación:** *fake news* y *deepfakes*

- **Estonia, 2007:** Un portal de matrículas sin protección anti-DDoS puede caer en el peor momento (R-05).
- **Stuxnet, 2010:** Los medios extraíbles en laboratorios y oficinas son una vía real de ingreso (R-02, R-08).
- **DDoS de 2016 (botnet de dispositivos IoT):** Los dispositivos BYOD e IoT del campus pueden terminar formando parte de una botnet (R-14).

---

## 7. 18 riesgos valorados con P × I

![w:520](../evidencias/mapa_calor_riesgos.png)

**3 críticos · 7 altos · 7 moderados · 1 bajo** — escalas 1–5 (NIST SP 800-30, ISO 27005).
Críticos: R-01 phishing, R-02 ransomware, R-04 ataque al portal.

---

## 8. Riesgo prioritario R-02: ransomware (NR 20)

> **P 4 × I 5 = 20 · Crítico.** Empata con R-01, pero su impacto es 5: dejaría la sede sin portal, sin BD académica y sin respaldos para recuperarse.

**Vulnerabilidades (supuestos del modelo 🟣):** respaldos en la misma red y sin copia inmutable; segmentación insuficiente; entrada por phishing a la credencial única (R-01).

**Tratamiento: mitigar en 0–30 días**
1. Copia 3-2-1 con una copia inmutable en la nube (ISO 8.13)
2. VLAN que aísle servidores y respaldos (ISO 8.22)
3. EDR en servidores y equipos administrativos (ISO 8.7)
4. Prueba de restauración trimestral (RC.RP-01)

---

## 9. Priorización y respuesta a incidentes

| Horizonte | Riesgos | Acciones |
| :--- | :--- | :--- |
| 0–30 días (inmediato) | R-01, R-02, R-03, R-04 | MFA para personal y docentes, copia inmutable de respaldos, doble aprobación de cambios de nota y protección del portal. |
| 1–3 meses (corto plazo) | R-05, R-06, R-07, R-08, R-10, R-11, R-17 | Anti-DDoS para matrículas, control de exportaciones, validación de certificado Wi-Fi, VLAN de laboratorios, segundo enlace, protocolo de mesa de ayuda y canal oficial contra avisos falsos. |
| 3–6 meses (mediano plazo) | R-09, R-12, R-13, R-14, R-15, R-16, R-18 | Revisión de nube y proveedores, energía e incendio, aislamiento BYOD y actualización del repositorio. |

**Si ocurre un ransomware:** 1. Detectar y reportar → 2. Contener → 3. Conservar evidencias → 4. Erradicar → 5. Recuperar → 6. Comunicar y aprender

> Criterios: (1) nivel P × I; (2) impacto 5; (3) costo y esfuerzo. Estrategias usadas: mitigar, evitar (R-09), transferir (R-10, R-13, R-18) y aceptar (R-16).

---

## 10. Conclusiones parciales

- 8 de 18 activos son críticos; el directorio de identidades concentra el riesgo.
- La credencial única está detrás de R-01, R-03, R-07 y R-11: el MFA reduce varios riesgos a la vez.
- Muchos controles son cambios de configuración o de procedimiento, no compras.
- Próximas entregas: portal con OWASP (R-04), base académica (R-03, R-06) y LAN/Wi-Fi (R-07, R-08).

**Gracias** · Repositorio: `entregas/entrega-01-fundamentos-y-riesgos`
