# 💙 easyCare

**Plataforma offline-first para la coordinación de cuidados a domicilio de personas mayores**, diseñada para conectar a familiares coordinadores, cuidadores y adultos mayores en un único entorno seguro, trazable y accesible sin conexión.

---

## 🎯 Qué problema resuelve

El cuidado diario de una persona mayor suele repartirse entre varios familiares y cuidadores y depender de mensajes dispersos, notas en papel y poca trazabilidad. **easyCare** centraliza todo el seguimiento en un círculo de cuidado compartido con roles bien definidos, funcionamiento sin conexión y herramientas asistidas por IA para reducir la carga operativa de cada cambio de turno.

---

## 🧩 Repositorios

| Repositorio | Descripción | Stack principal |
| :--- | :--- | :--- |
| [**easycare-mobile**](https://github.com/easyCareOrg/easycare-mobile) | Aplicación móvil multiplataforma **offline-first** con experiencia adaptada a cada rol (Coordinador, Cuidador/a y Adulto mayor). | React Native · Expo · TypeScript · NativeWind · WatermelonDB (SQLite) |
| [**easycare-backend**](https://github.com/easyCareOrg/easycare-backend) | API REST, motor transaccional de sincronización incremental, autenticación JWT y pipelines de IA en tiempo real (SSE). | Java 21 · Spring Boot 4 · Spring Security · PostgreSQL 17 · Docker |

<!-- Cuando despleguemos la landing, descomenta esta línea:
> 🌐 **Web / Demo del proyecto:** [easycare-web](https://TU-DOMINIO.vercel.app)
-->

---

## ✨ Funcionalidades destacadas

- **Círculos de cuidado multi-rol:** soporte para **Coordinador familiar**, **Cuidador/a** (incluyendo rol combinado) y modo simplificado dedicado al **Adulto mayor**, con invitaciones mediante código y QR.
- **Arquitectura offline-first real:** lectura y escritura local en SQLite (WatermelonDB) con sincronización incremental (`pull` / `push`), reintentos con *backoff* exponencial, aislamiento entre cuentas y resolución de conflictos (`409`).
- **Medicación (eMAR) y escáner de recetas con IA:** control de pautas, registro inmutable de tomas, detección de conflictos y digitalización asistida de recetas médicas con visión artificial y progreso en tiempo real (SSE).
- **Relevos de turno por voz con IA:** grabación de notas de cambio de turno, transcripción automática (Groq Whisper) y extracción estructurada de incidencias y tareas.
- **Bitácora clínica y seguimiento diario:** constantes vitales estándar y personalizadas, incidencias con adjuntos firmados en Cloudinary, rutinas recurrentes, tareas, lista de despensa, visitas médicas con detección de solapes, chat familiar, tarjeta de emergencia e informes semanales en PDF.
- **Turnos y control horario:** registro de fichajes de entrada/salida y resumen de horas de cuidado.
- **Multi-idioma completo:** interfaz localizada en español (`es`), valenciano/catalán (`ca`) e inglés (`en`).

---

## 🏗️ Arquitectura

```mermaid
flowchart LR
    M["easycare-mobile<br/>React Native + Expo"] <--> DB[("WatermelonDB<br/>SQLite local")]
    M <-- "HTTPS REST + SSE<br/>JWT / Refresh Token" --> API["easycare-backend<br/>Spring Boot 4"]
    API <--> PG[("PostgreSQL 17")]
    API --> CLD["Cloudinary<br/>Adjuntos firmados"]
    API --> AI["Groq AI<br/>Whisper · LLM · Vision"]
    API --> FCM["Firebase Cloud Messaging<br/>Notificaciones Push"]
```

---

## 👥 Equipo

Proyecto desarrollado de forma colaborativa e independiente por:

| Nombre | GitHub |
| :--- | :--- |
| **Jordi Barrachina Méndez** | [@JBDev23](https://github.com/JBDev23) |
| **Sergio Camacho Roig** | [@SergioCamRoig18](https://github.com/SergioCamRoig18) |
| **Brad Owen Valladares Quispe** | [@DaaAarb](https://github.com/DaaAarb) |
| **Jorge Clérigues Malet** | [@joorgecm](https://github.com/joorgecm) |
| **Nahuel Chosco Flores** | [@Roldann89](https://github.com/Roldann89) |

---

## 📄 Licencia

Todos los repositorios de esta organización se distribuyen bajo licencia **MIT**.
