# Evidencia 03 — Diagrama general del entorno tecnológico inicial (Guía, sección 1.5)

> **Caso:** Institución de Educación Superior (IES) — Sede Quito y servicios institucionales compartidos. Caso real anonimizado: se omiten el nombre de la institución, sus enlaces y los nombres de sus sistemas, y las cifras públicas se redondean. Toda la configuración interna (red, servidores, controles y vulnerabilidades) es un **modelo generado** con fines académicos: no describe la infraestructura real de la institución ni afirma que tenga esas debilidades. No se realizaron escaneos, pruebas ni accesos a sus sistemas, y no se usaron datos personales. Etiquetas de procedencia: 🟢 **público verificado** (fuentes F1–F7, cifras redondeadas) · 🟣 **generado** (ficticio verosímil) · 🟢🟣 **mixto** (existe públicamente; la configuración interna es generada) · ⚪ **juicio del analista** (valoraciones CID, P e I). Ver [`05_registro_procedencia_datos.md`](./05_registro_procedencia_datos.md).

> **Modelo académico.** Los servicios marcados [P] (🟢) o [M] (🟢🟣) existen públicamente; la topología, los servidores y las debilidades marcadas como supuesto son **generados** y no representan la red real de la institución.

![Diagrama del entorno inicial](./diagrama_entorno_inicial_ies.png)

Archivos: [`diagrama_entorno_inicial_ies.png`](./diagrama_entorno_inicial_ies.png) · [`diagrama_entorno_inicial_ies.svg`](./diagrama_entorno_inicial_ies.svg) · editable en Draw.io: [`diagrama_entorno_inicial_ies.drawio`](./diagrama_entorno_inicial_ies.drawio).

> GitHub muestra el `.drawio` como código XML porque no dibuja ese formato; la imagen de arriba es el mismo diagrama. El `.png` y el `.svg` llevan el diagrama incrustado, así que también se abren editables en draw.io. Para abrir el `.drawio`: **[abrir el diagrama en draw.io](https://app.diagrams.net/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FEdi-fran%2F2627-SI-Guillin-Edilson%2Fmain%2Fentregas%2Fentrega-01-fundamentos-y-riesgos%2Fevidencias%2Fdiagrama_entorno_inicial_ies.drawio)**, o descargarlo y abrirlo en https://app.diagrams.net (*Archivo → Abrir desde → Dispositivo*).

## Diagrama por capas (Mermaid)

Recorrido del tráfico: Internet → perímetro → núcleo LAN → centro de datos y campus. En rojo, los puntos débiles; en verde, los controles existentes.

```mermaid
flowchart TB
  USR([Estudiantes y docentes - ~9 300 grado Quito]):::ext
  ONL([Modalidad en línea - ~1 900]):::ext
  INET((Internet))
  LMS[LMS en la nube ACT-04]:::ok
  MAIL[Correo en la nube ACT-05<br/>MFA no obligatorio - supuesto]:::bad
  CRM[CRM y bolsa de empleo ACT-15]
  USR --> INET
  ONL --> INET
  INET <--> LMS
  INET <--> MAIL
  INET <--> CRM
  INET --> ISP[2 proveedores de Internet ACT-16] --> FW[Firewall + filtrado web]:::ok --> CORE[Núcleo LAN campus ACT-10<br/>segmentación insuficiente - supuesto]:::bad
  CORE --> WAN[Enlace WAN único a la matriz ACT-16]:::bad --> MAT[Matriz - otra ciudad]
  subgraph DC[Centro de datos de la sede ACT-18]
    POR[Portal institucional ACT-01]
    BDA[BD académica ACT-02]
    BDF[BD financiera ACT-03]
    IDP[Directorio de identidades ACT-06<br/>credencial única]
    SRV[Servidores virtualizados ACT-07]
    BKP[Respaldos ACT-17<br/>sin copia inmutable - supuesto]:::bad
    DSP[Repositorio institucional ACT-14]
  end
  subgraph CAMPUS[Campus Quito]
    LAB[Laboratorios ACT-08]
    ADM[Equipos docentes y administrativos ACT-09]
    WIFI[Wi-Fi de estudiantes 802.1X ACT-11<br/>Linux sin validar certificado - F3]:::bad
    BYOD[BYOD ACT-12]
  end
  CORE --> POR & BDA & BDF & IDP & SRV & BKP & DSP & LAB & ADM & WIFI
  BYOD --> WIFI
  SRV -.->|copia diaria| BKP
  classDef bad fill:#FBE3E1,stroke:#C0392B
  classDef ok fill:#E3F1E5,stroke:#2E8B57
  classDef ext fill:#FFF7E0,stroke:#B7950B
```

## Guía de lectura

**Controles existentes:**
- Autenticación 802.1X con credencial institucional en el Wi-Fi (público, F3)
- Mesa de ayuda y restablecimiento de contraseña desde el portal (público, F2 y F4)
- Firewall perimetral y filtrado web (supuesto)
- Antivirus institucional en equipos administrativos (supuesto)
- Respaldos diarios en el centro de datos (supuesto)

**Controles ausentes o débiles:**
- MFA obligatorio para estudiantes y docentes (supuesto)
- Validación del certificado del servidor en clientes Wi-Fi (según instructivo Linux, F3)
- Segmentación estricta entre laboratorios y red administrativa (supuesto)
- Copia de respaldo inmutable o desconectada (supuesto)
- SIEM o correlación centralizada de eventos (supuesto)
- Protección anti-DDoS para el portal en matrículas (supuesto)

**Hallazgo principal:** la credencial única concentra el riesgo. Si se roba por phishing, por un punto de acceso falso o por engaño a la mesa de ayuda, el atacante entra a la vez al portal, al correo y al Wi-Fi.
