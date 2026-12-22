<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/easyCareOrg/.github/main/profile/assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/easyCareOrg/.github/main/profile/assets/hero-light.svg" />
    <img alt="easyCare — El cuidado en casa, coordinado con calma — sin conexión." src="https://raw.githubusercontent.com/easyCareOrg/.github/main/profile/assets/hero-light.svg" width="100%" />
  </picture>
</div>


<p align="center">
  <a href="https://easycare-web.vercel.app/"><strong>Web oficial del proyecto</strong></a>
  &nbsp;·&nbsp;
  <a href="https://easycare-web.vercel.app/design-system"><strong>Explorador vivo del Design System</strong></a>
  &nbsp;·&nbsp;
  <a href="https://youtu.be/BFPipB4TUiY"><strong>Vídeo demo en YouTube</strong></a>
</p>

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

## Vídeo demo en YouTube

<div align="center">
  <a href="https://youtu.be/BFPipB4TUiY" title="Ver vídeo demo de easyCare en YouTube">
    <img src="https://img.youtube.com/vi/BFPipB4TUiY/maxresdefault.jpg" alt="Vídeo demo de easyCare en YouTube" width="820" />
  </a>
  <p><sub>Haz clic en la miniatura para ver el <strong><a href="https://youtu.be/BFPipB4TUiY">vídeo demo en YouTube</a></strong> (formato 16:9).</sub></p>
</div>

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
| [**`easycare-web`**](https://github.com/easyCareOrg/easycare-web) | [Landing editorial](https://easycare-web.vercel.app/) del proyecto y explorador interactivo del **Design System** en [`/design-system`](https://easycare-web.vercel.app/design-system). | `Next.js 16` · `React 19` · `Tailwind CSS v4.3` · `TypeScript` | Desarrollada íntegramente por [@JBDev23](https://github.com/JBDev23) |

---

## Funcionalidades destacadas

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/easyCareOrg/.github/main/profile/assets/features-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/easyCareOrg/.github/main/profile/assets/features-light.svg" />
    <img alt="Funcionalidades destacadas de easyCare: medicación eMAR, escáner de recetas con IA, relevos por voz con IA, offline-first y ficha de emergencia, bitácora clínica con PDF médico y turnos con QR e idiomas" src="https://raw.githubusercontent.com/easyCareOrg/.github/main/profile/assets/features-light.svg" width="100%" />
  </picture>
</div>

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
