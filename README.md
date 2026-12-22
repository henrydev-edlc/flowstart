<div align="center">

# 🚀 Flowstart

**Plataforma de onboarding, KYC y evaluación de riesgo de clientes corporativos.**

Alta de prospectos, integración de expedientes, validaciones externas, consulta de listas restringidas y bitácora completa de actividad, en una sola plataforma.

<br />

![Microservicios](https://img.shields.io/badge/Arquitectura-Microservicios-2563EB?style=for-the-badge)
![Spring](https://img.shields.io/badge/Spring-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?style=for-the-badge&logo=keycloak&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![OCR](https://img.shields.io/badge/OCR-Extracción_de_datos-F59E0B?style=for-the-badge)

<br />

[Módulos](#-módulos) ·
[Arquitectura](#-arquitectura) ·
[Stack](#-stack) ·
[Seguridad y roles](#-seguridad-y-roles) ·
[Capturas](#-capturas)

</div>

---

## ✨ ¿Qué es Flowstart?

Flowstart centraliza el proceso de incorporación (*onboarding*) de clientes de una empresa financiera o comercial. Un equipo corporativo registra prospectos, reúne su documentación, valida su identidad y su situación fiscal, consulta listas restringidas y evalúa su nivel de riesgo, todo con trazabilidad completa de cada acción.

| | |
|---|---|
| 🧾 **Expedientes digitales** | Un expediente por cliente, con checklist, documentos y datos validados. |
| 🪪 **Validación de identidad** | Extracción de datos por OCR de documentos de identidad y cotejo automático contra lo capturado. |
| 🛡️ **Cumplimiento** | Búsqueda en listas de sanciones y listas restringidas, con apoyo de un agente de IA. |
| 📊 **Riesgo** | Scoring y evaluación de perfiles mediante una matriz de riesgo. |
| 🔍 **Auditoría** | Bitácora de actividad de la aplicación, de inicios de sesión y de consultas crediticias. |

---

## 🧩 Módulos

### 📈 Resumen

Tablero con los indicadores generales de la plataforma:

- Totales de prospectos, expedientes, personas y documentos, con su variación.
- Incidentes del sistema.
- Nivel de riesgo de la cartera (alto, medio y bajo).
- Distribución de personas morales, físicas y físicas con actividad empresarial.
- Progreso de los expedientes por estado.
- Identificaciones (INE y pasaporte), validaciones (RFC, CURP, teléfono, correo e INE) y documentos validados contra no validados.

### 👥 Prospectos

- Listado con filtros, búsqueda, filtro "Mis prospectos" y paginación.
- Alta de prospectos como **persona física** o **persona moral**, con validación del RFC ante el SAT.
- Estados: *Pendiente de inicio*, *Autorizado* y *Completado*.

### 🗂️ Expedientes

Cada expediente reúne todo lo relacionado con un cliente:

| Sección | Contenido |
|---|---|
| **Resumen de datos** | Reporte general, partes interesadas, reporte SIGER 2.0, reporte SAT y datos financieros. Incluye información fiscal tomada de la Constancia de Situación Fiscal (verificada con su código QR), domicilio y datos de constitución obtenidos del acta constitutiva. |
| **Checklist** | Errores del expediente, validaciones externas, estatus del aval y lista de tareas por sección (situación fiscal y crediticia, datos generales y documentación). |
| **Lista de documentos** | Documentos cargados con su validez y fecha de carga, con descarga. |
| **Historial crediticio** | Reporte del cliente y de las partes interesadas. |
| **Bitácora** | Historial de acciones del expediente. |

Estados del expediente: *Pendiente de inicio*, *En progreso*, *Enviar autorización*, *Autorizado*, *Rechazado* y *Pendiente de actualización*.

### 🚫 Listas restringidas

Búsqueda de personas y empresas en listas de sanciones y listas restringidas, complementada con un análisis automatizado mediante un agente de IA sobre bases de datos judiciales y fuentes públicas.

### 🧾 Bitácora

| Vista | Qué muestra |
|---|---|
| **Aplicación** | Eventos y respuestas de la aplicación, con estatus, hora y descripción. |
| **Inicio de sesión** | Usuario, fecha, ubicación, IP y dispositivo de cada acceso. Incluye indicadores de sesiones internacionales, sistema operativo, dispositivo y navegador más usados, y una vista de mapa. |
| **Historial crediticio** | Consultas al buró de crédito con su expediente, quién autorizó, el estado de la consulta y la validación. |

### 🧑‍💼 Equipo

Administración de usuarios internos: sesiones activas, total de usuarios, usuarios bloqueados, sesiones del día, rol, departamento, última actividad y estado de cada cuenta. Permite crear nuevos usuarios.

### 📊 Analytics

Panel de analítica para administradores.

---

## 🧱 Arquitectura

La plataforma está construida con **microservicios** independientes.

<!-- Diagrama referencial: ajústalo a la arquitectura real (gateway, mensajería, etc.) -->
```mermaid
flowchart LR
    U([Usuario corporativo]) --> FE["Aplicación web"]
    FE --> SEG["Seguridad<br/>Keycloak y JWT"]
    FE --> REG["Registros<br/>expedientes, bitácora y auditoría"]
    FE --> KYC["KYC<br/>OCR y cotejo de datos"]
    FE --> RISK["Matriz de riesgo<br/>scoring y perfiles"]
    REG --- DB[("Base de datos")]
    KYC --> EXT["Fuentes externas<br/>SAT, SIGER 2.0, buró de crédito<br/>y listas restringidas"]
    RISK --> EXT
```

| Microservicio | Responsabilidad |
|---|---|
| **Seguridad** | Autenticación y autorización con JWT y Keycloak, que controlan el acceso a la plataforma. |
| **KYC** | Extracción de datos por OCR de documentos de identidad y cotejo automatizado con la información ingresada por el usuario. |
| **Registros** | Gestión y auditoría de datos con Spring Data JPA y Hibernate. |
| **Matriz de riesgo** | Lógica de negocio para el cálculo de scoring y la evaluación de perfiles, con patrones de resiliencia (*Circuit Breaker* y *Retry*) para asegurar la disponibilidad. |

---

## 🧰 Stack

| Área | Tecnología |
|---|---|
| **Arquitectura** | Microservicios |
| **Backend** | Spring, Spring Data JPA, Hibernate |
| **Seguridad** | Keycloak, JWT |
| **Resiliencia** | Circuit Breaker y Retry |
| **Extracción de datos** | OCR sobre documentos de identidad |
| **Integraciones** | Validación de RFC ante el SAT, SIGER 2.0, buró de crédito, listas de sanciones y agente de IA |
| **Acceso** | Correo y contraseña, e inicio de sesión con Google |

<!-- Completar cuando aplique: Frontend, base de datos, mensajería, contenedores, CI/CD y despliegue -->

---

## 🔐 Seguridad y roles

- Autenticación y autorización con **Keycloak** y tokens **JWT**.
- Inicio de sesión con correo y contraseña o con Google, con recuperación de contraseña.
- La plataforma pide el **permiso de geolocalización** del navegador para continuar, y registra la ubicación, IP y dispositivo de cada acceso en la bitácora.
- Los usuarios tienen un **rol** y un **departamento**. Los roles que usa la plataforma incluyen Administrador, Cumplimiento, Comercial y Crédito.
- Cada usuario puede estar activo o bloqueado, y se contabilizan sus sesiones.
- Todas las acciones relevantes quedan registradas en la bitácora para auditoría.

> [!NOTE]
> Este README no incluye datos reales de clientes ni de usuarios. Las capturas de pantalla deben anonimizarse antes de publicarlas.

---

## 📸 Capturas

<!--
Cuando tengas capturas ANONIMIZADAS (datos ficticios), guárdalas en docs/images/ y activa este bloque:

<div align="center">

| Resumen | Prospectos |
|:---:|:---:|
| <img src="docs/images/dashboard.png" width="420" /> | <img src="docs/images/prospectos.png" width="420" /> |

| Checklist del expediente | Resumen de datos |
|:---:|:---:|
| <img src="docs/images/checklist.png" width="420" /> | <img src="docs/images/resumen-datos.png" width="420" /> |

| Bitácora | Equipo |
|:---:|:---:|
| <img src="docs/images/bitacora.png" width="420" /> | <img src="docs/images/equipo.png" width="420" /> |

</div>
-->

*Próximamente.*

---

<div align="center">

Hecho con ❤️ para simplificar el onboarding de clientes

</div>
