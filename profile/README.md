<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/easyCareOrg/.github/main/profile/assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/easyCareOrg/.github/main/profile/assets/hero-light.svg" />
    <img alt="easyCare — El cuidado en casa, coordinado con calma — sin conexión." src="https://raw.githubusercontent.com/easyCareOrg/.github/main/profile/assets/hero-light.svg" width="100%" />
  </picture>
</div>

<p align="center">
  <a href="https://github.com/easyCareOrg/easycare-mobile">
    <img src="https://img.shields.io/badge/easycare--mobile-React%20Native%20%C2%B7%20Expo-3968D0?style=for-the-badge&logo=expo&logoColor=FFFFFF" alt="easycare-mobile" />
  </a>
  <a href="https://github.com/easyCareOrg/easycare-backend">
    <img src="https://img.shields.io/badge/easycare--backend-Spring%20Boot%204%20%C2%B7%20Java%2021-64288F?style=for-the-badge&logo=springboot&logoColor=FFFFFF" alt="easycare-backend" />
  </a>
  <a href="https://github.com/easyCareOrg/easycare-web">
    <img src="https://img.shields.io/badge/easycare--web-Next.js%20%C2%B7%20Design%20System-0C1730?style=for-the-badge&logo=nextdotjs&logoColor=F7DD90" alt="easycare-web" />
  </a>
  <a href="#licencia">
    <img src="https://img.shields.io/badge/Licencia-MIT-F7DD90?style=for-the-badge&labelColor=112244" alt="Licencia MIT" />
  </a>
</p>

<!-- Cuando despleguemos la landing pública, descomenta este bloque:
<p align="center">
  <a href="https://TU-DOMINIO.vercel.app"><strong>🌐 Web oficial del proyecto</strong></a>
  &nbsp;·&nbsp;
  <a href="https://TU-DOMINIO.vercel.app/design-system"><strong>🎨 Explorador vivo del Design System</strong></a>
</p>
-->

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/easyCareOrg/.github/main/profile/assets/metrics-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/easyCareOrg/.github/main/profile/assets/metrics-light.svg" />
    <img alt="Métricas del proyecto easyCare: 3 meses, 5+2 estudiantes UPV, 3 modos de rol y arquitectura offline-first" src="https://raw.githubusercontent.com/easyCareOrg/.github/main/profile/assets/metrics-light.svg" width="100%" />
  </picture>
</div>

<br />

## El punto de partida

> *«Cuidar en familia no puede depender de un "creo que sí".»*

Cuando varios hermanos y cuidadores atienden a una persona mayor en casa, la información vital acaba repartida entre grupos de WhatsApp interminables, audios de cinco minutos sin escuchar, post-its en la nevera y recetas borrosas en papel —a menudo justo en pisos interiores o consultas médicas sin cobertura.

**easyCare** sustituye esa fragmentación por un **círculo de cuidado compartido, trazable y offline-first**, con interfaces adaptadas a cada perfil e inteligencia artificial en segundo plano para reducir la carga operativa de cada cambio de turno.

---

## Tres experiencias adaptativas

Una misma aplicación que transforma su color, su navegación y sus permisos según quién sostiene el teléfono:

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/easyCareOrg/.github/main/profile/assets/roles-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/easyCareOrg/.github/main/profile/assets/roles-light.svg" />
    <img alt="Tres experiencias adaptativas en easyCare: Coordinador familiar, Cuidador/a y Modo Adulto Mayor" src="https://raw.githubusercontent.com/easyCareOrg/.github/main/profile/assets/roles-light.svg" width="100%" />
  </picture>
</div>

---

## Ecosistema de repositorios

| Repositorio | Rol en la plataforma | Stack principal | Destacado |
| :--- | :--- | :--- | :--- |
| [**`easycare-mobile`**](https://github.com/easyCareOrg/easycare-mobile) | Aplicación móvil multiplataforma **offline-first** para Coordinador, Cuidador/a y Adulto Mayor (`ES · CA · EN`). | `React Native` · `Expo` · `TypeScript` · `NativeWind` · `WatermelonDB (SQLite)` | +30 bloques de pruebas automáticas y generación de informes médicos en PDF |
| [**`easycare-backend`**](https://github.com/easyCareOrg/easycare-backend) | API REST, motor transaccional de sincronización incremental (`pull/push`), auth JWT y pipelines de IA en streaming (SSE). | `Java 21` · `Spring Boot 4` · `Spring Security` · `PostgreSQL 17` · `Docker` | Control estricto por círculo (RBAC), Groq AI, Cloudinary firmado y FCM |
| [**`easycare-web`**](https://github.com/easyCareOrg/easycare-web) | Landing editorial del proyecto y explorador interactivo del **Design System** en `/design-system`. | `Next.js 16` · `React 19` · `Tailwind CSS v4.3` · `TypeScript` | Desarrollada íntegramente por [@JBDev23](https://github.com/JBDev23) |

---

## Funcionalidades destacadas

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>💊 Medicación diaria (eMAR)</strong><br />
      Control de pautas con dosis, frecuencia e indicaciones claras. Registro inmutable de tomas (administrada, omitida o rechazada) con contadores en tiempo real y detección de conflictos.
    </td>
    <td width="50%" valign="top">
      <strong>📷 Escáner de recetas con IA</strong><br />
      Fotografía recetas médicas en papel y deja que <strong>Groq Vision</strong> extraiga medicamento, dosis y horarios en borrador revisable con progreso en directo vía <code>SSE</code>.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>🎙️ Relevos de turno por voz con IA</strong><br />
      Graba una nota natural al terminar el turno; <strong>Groq Whisper + LLM</strong> genera en segundos el resumen estructurado y borradores confirmables de constantes, incidencias y tareas.
    </td>
    <td width="50%" valign="top">
      <strong>📶 Offline-First y ficha de emergencia</strong><br />
      Lectura y escritura local en <code>SQLite</code> (WatermelonDB) con sincronización incremental, <em>backoff</em> exponencial, resolución de conflictos (<code>409</code>) y tarjeta crítica de emergencia siempre accesible sin red.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>📋 Bitácora clínica, chat y PDF médico</strong><br />
      Constantes vitales estándar y personalizadas, incidencias con adjuntos firmados en Cloudinary, rutinas, despensa, chat familiar offline e informes semanales en PDF listos para geriatría.
    </td>
    <td width="50%" valign="top">
      <strong>🗓️ Turnos, QR y multi-idioma</strong><br />
      Fichaje de entrada/salida con resumen de horas, calendario de visitas médicas con detección de solapes, invitaciones por código QR e interfaz completa en <strong>español</strong>, <strong>valenciano/catalán</strong> e <strong>inglés</strong>.
    </td>
  </tr>
</table>

---

## Arquitectura del sistema

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/easyCareOrg/.github/main/profile/assets/architecture-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/easyCareOrg/.github/main/profile/assets/architecture-light.svg" />
    <img alt="Arquitectura de easyCare: easycare-mobile con WatermelonDB SQLite, easycare-backend con Spring Boot 4 y PostgreSQL 17, y servicios Groq AI, Cloudinary y Firebase Cloud Messaging" src="https://raw.githubusercontent.com/easyCareOrg/.github/main/profile/assets/architecture-light.svg" width="100%" />
  </picture>
</div>

<details>
  <summary><sub>Ver diagrama fuente en Mermaid</sub></summary>

```mermaid
flowchart LR
    M["easycare-mobile<br/>React Native + Expo"] <--> DB[("WatermelonDB<br/>SQLite local")]
    M <-- "HTTPS REST + SSE<br/>JWT / Refresh Token" --> API["easycare-backend<br/>Spring Boot 4"]
    API <--> PG[("PostgreSQL 17")]
    API --> CLD["Cloudinary<br/>Adjuntos firmados"]
    API --> AI["Groq AI<br/>Whisper · LLM · Vision"]
    API --> FCM["Firebase Cloud Messaging<br/>Notificaciones Push"]
```

</details>

---

## Design System · Co-diseño con Bellas Artes (UPV)

Dos colaboradoras de la **Facultad de Bellas Artes (UPV)** trabajaron junto al equipo de Ingeniería para diseñar desde cero un sistema visual completo en **12 láminas de Figma**: logotipo de dos manos entrelazadas formando un círculo continuo, paleta dual-role de **14 tonos** con contraste WCAG, tipografía editorial (**Source Serif 4** + **Inter**), iconografía propia y curvaturas orgánicas compartidas entre `easycare-mobile` y `easycare-web`.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/easyCareOrg/.github/main/profile/assets/design-system-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/easyCareOrg/.github/main/profile/assets/design-system-light.svg" />
    <img alt="easyCare Design System: 3 modos de icono oficial, tipografía Source Serif 4 e Inter, curvaturas y paleta dual-role de 14 tonos" src="https://raw.githubusercontent.com/easyCareOrg/.github/main/profile/assets/design-system-light.svg" width="100%" />
  </picture>
</div>

---

## Cómo construimos easyCare en 3 sprints

| Sprint | Fase | Hitos entregados |
| :--- | :--- | :--- |
| **Sprint 1** | Núcleo del cuidado diario | Arquitectura offline-first con sync automática · Medicación eMAR, rutinas, constantes e incidencias por rol · Primer relevo de turno por voz con IA |
| **Sprint 2** | Familia, mayores y co-diseño | Co-diseño del sistema visual y pantallas en Figma con Bellas Artes · Modo Adulto Mayor y ficha de emergencia · Calendarios de turnos/visitas, avisos e informe PDF |
| **Sprint 3** | Design System, recetas e idiomas | Implementación íntegra del Design System en toda la app · Chat familiar con fotos offline y despensa · Escáner de recetas IA, fichaje horario e i18n (`ES · CA · EN`) |

---

## Equipo interdisciplinar · UPV

Proyecto universitario desarrollado durante 3 meses en la **Universitat Politècnica de València (UPV)** por **5 estudiantes de Ingeniería Informática** junto a **2 colaboradoras de Bellas Artes**:

| Integrante | Disciplina | GitHub |
| :--- | :--- | :--- |
| **Jordi Barrachina Méndez** | Ingeniería Informática · Full-Stack & Web (`easycare-web`) | [@JBDev23](https://github.com/JBDev23) |
| **Sergio Camacho Roig** | Ingeniería Informática · Full-Stack | [@SergioCamRoig18](https://github.com/SergioCamRoig18) |
| **Brad Owen Valladares Quispe** | Ingeniería Informática · Full-Stack | [@DaaAarb](https://github.com/DaaAarb) |
| **Jorge Clérigues Malet** | Ingeniería Informática · Full-Stack | [@joorgecm](https://github.com/joorgecm) |
| **Nahuel Chosco Flores** | Ingeniería Informática · Full-Stack | [@Roldann89](https://github.com/Roldann89) |
| **Equipo de Diseño (2 colaboradoras)** | Bellas Artes · Identidad visual, Design System e iconografía | UPV · Bellas Artes |

---

## Licencia

Todos los repositorios de **easyCareOrg** se publican como archivo y portfolio del proyecto universitario bajo licencia **MIT**.

<br />

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/easyCareOrg/.github/main/profile/assets/footer-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/easyCareOrg/.github/main/profile/assets/footer-light.svg" />
    <img alt="Cuidar mejor empieza hoy — easyCareOrg · Universitat Politècnica de València · MIT" src="https://raw.githubusercontent.com/easyCareOrg/.github/main/profile/assets/footer-light.svg" width="100%" />
  </picture>
</div>
