# Guion cronometrado — Exposición del Avance 01

**Caso:** Institución de Educación Superior (IES) anonimizada, Sede Quito · **Duración objetivo:** 6 min 15 s (rango permitido: 5 a 7 min) · **Ritmo:** unas 130 palabras por minuto · **Texto hablado:** unas 810 palabras.
**Apoyo visual:** [`../presentacion/DIAPOSITIVAS_AVANCE_01.pdf`](../presentacion/DIAPOSITIVAS_AVANCE_01.pdf) (11 diapositivas).
**Contenido obligatorio del video:** el caso (láminas 2–4), un riesgo prioritario (lámina 9) y su tratamiento (láminas 9–10).

> Consejo de grabación: grabe en Teams o con PowerPoint (Grabar presentación) con la cámara encendida. Si un bloque le queda largo, recorte frases del texto, no del tiempo de las láminas 8, 9 y 10.

| # | Tiempo | Lámina | En pantalla |
| :-: | :-: | :--- | :--- |
| 1 | 0:00 – 0:20 | Portada | Título, caso y datos del estudiante |
| 2 | 0:20 – 0:55 | El caso | ~9 300 · ~24 000 · ~1 900 · 1 credencial |
| 3 | 0:55 – 1:30 | Activos CID | 8 críticos, 8 altos, 2 medios |
| 4 | 1:30 – 2:05 | Diagrama | Tres hallazgos |
| 5 | 2:05 – 2:35 | Fundamentos | Ocho tarjetas |
| 6 | 2:35 – 3:05 | Estándares | ISO 27001, ISO 27002, NIST, CIS |
| 7 | 3:05 – 3:45 | Amenazas y ataques | 15 amenazas; Estonia, Stuxnet, DDoS 2016 |
| 8 | 3:45 – 4:15 | Matriz | Mapa de calor: 3 críticos, 7 altos |
| 9 | 4:15 – 5:15 | Riesgo prioritario | R-02 ransomware y sus cuatro acciones |
| 10 | 5:15 – 5:55 | Priorización y respuesta | Tres horizontes y seis fases |
| 11 | 5:55 – 6:15 | Conclusiones | Cuatro conclusiones |

---

### Lámina 1 · Portada · 0:00 – 0:20

> Buenos días. Soy Edilson Guillin, del paralelo B de Seguridad Informática. Presento el primer avance de la guía de prácticas: fundamentos, entorno organizacional y gestión de riesgos, aplicado a una institución de educación superior real, que mantengo anonimizada, en su sede Quito.

### Lámina 2 · El caso · 0:20 – 0:55

> Elegí una universidad real que publica bastante información, y la anonimicé: no uso su nombre, sus enlaces ni los nombres de sus sistemas, y redondeo las cifras. Según su rendición de cuentas de 2024, tiene unos 24 000 estudiantes de grado; cerca de 9 300 están en la sede Quito y cerca de 1 900 estudian en línea.
> Algo importante: solo usé documentos públicos. No escaneé ni probé ningún sistema. La red interna, los servidores y las debilidades que voy a mostrar son un modelo que yo generé; no son la red real de la universidad.

### Lámina 3 · Activos y clasificación CID · 0:55 – 1:30

> Inventarié 18 activos de las nueve categorías de la guía y los valoré de uno a tres en confidencialidad, integridad y disponibilidad. Ocho son críticos, ocho altos y dos medios.
> El más sensible es el directorio de identidades, con tres en todo. La información pública de la institución indica que una sola credencial sirve para el portal, el correo, una plataforma académica y el Wi-Fi. Eso es cómodo para el usuario, pero si alguien roba esa clave, entra a todo a la vez.

### Lámina 4 · Diagrama inicial · 1:30 – 2:05

> Este es el diagrama del entorno. Cada elemento indica si es público, mixto o generado. Destaco tres hallazgos. Primero, la credencial única. Segundo, el instructivo público para conectarse al Wi-Fi desde Linux indica no usar el certificado de la autoridad certificadora, lo que en general facilita los puntos de acceso falsos. Y tercero, en mi modelo supongo que los respaldos están en la misma red y sin copia inmutable.

### Lámina 5 · Fundamentos aplicados · 2:05 – 2:35

> Apliqué los ocho fundamentos al caso. Por ejemplo, confidencialidad significa que un docente vea solo las notas de su curso; integridad, que una nota cerrada solo cambie con aprobación y quede registrada; y no repudio, que las actas se firmen con una cuenta nominal y firma electrónica, para que nadie pueda negar lo que registró.

### Lámina 6 · Estándares · 2:35 – 3:05

> Para ordenar los controles usé ISO 27001 como marco de gestión del riesgo, ISO 27002 como catálogo, NIST CSF 2.0 para ubicar cada control en una función, y CIS Controls. Los controles clave son el 8.5, autenticación segura; el 8.13, respaldo; y el 8.22, segregación de redes. Además separé las medidas físicas, como el acceso al centro de datos, de las lógicas, como el MFA o el cifrado.

### Lámina 7 · Amenazas y ataques · 3:05 – 3:45

> Identifiqué quince amenazas, once lógicas y cuatro físicas, y las clasifiqué por su efecto: intercepción, modificación, interrupción o generación. También relacioné tres ataques reales con el caso. Estonia en 2007 muestra que un portal sin protección contra denegación de servicio puede caer en plena matrícula. Stuxnet muestra que una memoria USB puede ser la puerta de entrada. Y los ataques de 2016 muestran que dispositivos mal protegidos, como los del campus, pueden terminar en una botnet.

### Lámina 8 · Matriz de riesgos · 3:45 – 4:15

> Con eso armé una matriz de 18 riesgos. Cada uno tiene activo, amenaza, vulnerabilidad, probabilidad e impacto de uno a cinco, y el nivel es probabilidad por impacto. Resultaron tres críticos, siete altos, siete moderados y uno bajo. Los críticos son el phishing contra la credencial institucional, el ransomware y el ataque al portal.

### Lámina 9 · Riesgo prioritario R-02 · 4:15 – 5:15

> El riesgo prioritario es el R-02, ransomware, con nivel 20: probabilidad 4 e impacto 5. Empata con el phishing, pero lo pongo primero porque su impacto es catastrófico: dejaría a la sede sin portal, sin la base académica y, si los respaldos están en la misma red, sin forma de recuperarse.
> El tratamiento es mitigar en los próximos treinta días con cuatro acciones. Uno: respaldo 3-2-1 con una copia inmutable en la nube, que el ransomware no pueda borrar; es el control 8.13 de ISO 27002. Dos: una VLAN que aísle servidores y respaldos del resto de la red. Tres: EDR en servidores y equipos administrativos. Y cuatro: una prueba de restauración cada trimestre, porque un respaldo que nunca se ha restaurado no es un respaldo confiable.

### Lámina 10 · Priorización y respuesta · 5:15 – 5:55

> Para priorizar usé tres criterios: el nivel del riesgo, si el impacto es cinco y el costo de la solución. Por eso en los primeros treinta días también va el MFA, que protege la credencial única, y la doble aprobación para cambiar notas, que no cuesta nada.
> Y si el ransomware igual ocurre, propongo seis pasos: detectar y reportar, desconectar el equipo sin reiniciarlo, conservar evidencias, eliminar la causa, restaurar desde la copia inmutable sin pagar el rescate, y comunicar lo ocurrido, como exige la ley de protección de datos.

### Lámina 11 · Conclusiones · 5:55 – 6:15

> En conclusión, la credencial única concentra el riesgo, el MFA reduce varios riesgos a la vez y muchos controles son cambios de configuración, no compras. En las próximas entregas analizaré el portal, la base académica y la red Wi-Fi. Muchas gracias.

---

## Lista de verificación antes de subir el video

- [ ] Duración entre 5:00 y 7:00.
- [ ] Se ven las diapositivas y se escucha con claridad.
- [ ] Se explica el caso, el riesgo R-02 y su tratamiento.
- [ ] Se aclara que el caso está anonimizado, que la configuración interna es un modelo generado y que no se probaron sistemas de la institución.
- [ ] Video subido a OneDrive o Teams con permiso de visualización para el docente.
- [ ] Enlace probado en una ventana de incógnito y pegado en el `README.md` de la entrega.
