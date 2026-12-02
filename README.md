# Sistema de Reserva de Salas Académicas

**Proyecto de Aplicaciones Móviles**

Aplicación móvil para la consulta, reserva y administración de salas académicas, orientada a optimizar la gestión de espacios y facilitar el acceso a información sobre su disponibilidad.

---

## 1. Información del proyecto

**Nombre:** Sistema de Reserva de Salas Académicas  
**Plataforma:** Android  
**Tipo de solución:** Aplicación móvil cliente-servidor

### Integrantes

| Integrante | Responsabilidad |
|---|---|
| Jordan Quezada | Base de datos, autenticación e integración del backend con el frontend. |
| Ricardo Hardy | Integración de servicios API en Android y consumo de API meteorológica. |

## 2. Descripción del caso

La gestión de salas académicas requiere mantener información actualizada sobre los espacios disponibles, sus características y los horarios en los que pueden ser utilizados.

La ausencia de una plataforma centralizada puede generar dificultades en la administración de reservas, consulta de disponibilidad y coordinación de los espacios, además de aumentar el riesgo de conflictos entre solicitudes.

Ante esta situación, se plantea el desarrollo de una aplicación móvil que permita digitalizar y centralizar el proceso de consulta y reserva de salas académicas.

## 3. Solución propuesta

Se desarrolló un sistema móvil que permite a los usuarios consultar salas, revisar su disponibilidad y realizar reservas mediante una interfaz diseñada para dispositivos Android.

La solución incorpora mecanismos de autenticación, administración de usuarios según sus permisos, validación de disponibilidad y almacenamiento de información tanto remoto como local.

### Funcionalidades implementadas

- Registro e inicio de sesión mediante autenticación JWT.
- Consulta de salas y sus características.
- Consulta de disponibilidad por fecha y horario.
- Creación y consulta de reservas.
- Prevención de conflictos y reservas duplicadas.
- Administración de salas y reservas mediante el perfil de coordinador.
- Consulta de usuarios y asignación de permisos de coordinación.
- Consulta de información previamente sincronizada en modo offline.
- Visualización de la última actualización de los datos locales.
- Integración de un servicio externo de información meteorológica.

### Perfiles de usuario

**Trabajador Relator (`TRABAJADOR_RELATOR`)**

Puede consultar salas, revisar disponibilidad, realizar reservas cuando existe conexión y consultar sus reservas registradas.

**Coordinador de Infraestructura (`COORDINADOR_INFRAESTRUCTURA`)**

Dispone de las funcionalidades del trabajador relator y, adicionalmente, puede administrar salas, gestionar reservas, consultar usuarios y asignar permisos de coordinación.

## 4. Arquitectura de la solución

La aplicación utiliza una arquitectura cliente-servidor que separa la interfaz móvil, la lógica de negocio y la persistencia de datos.

### Tecnologías utilizadas

| Capa | Tecnología |
|---|---|
| Aplicación móvil | Kotlin |
| Interfaz | Jetpack Compose |
| Arquitectura móvil | MVVM |
| Comunicación HTTP | Retrofit |
| Almacenamiento local | Room / SQLite |
| Backend | Java / Spring Boot |
| Servicios | API REST |
| Autenticación | JWT |
| Base de datos central | PostgreSQL |
| Infraestructura | AWS EC2 |
| Contenedores de base de datos | Docker |
| Servicio externo | Sin API externa |

### Diagrama de arquitectura

```mermaid
flowchart TB
    subgraph APP["Aplicación Android"]
        UI["Jetpack Compose"]
        VM["ViewModel"]
        RETROFIT["Retrofit"]
        ROOM[("Room / SQLite")]

        UI --> VM
        VM --> RETROFIT
        VM <--> ROOM
    end

    subgraph SERVER["Servidor AWS EC2"]
        API["Spring Boot REST API"]
        JWT["Autenticación JWT"]
        LOGIC["Lógica de negocio"]
        DB[("PostgreSQL")]

        API --> JWT
        API --> LOGIC
        LOGIC <--> DB
    end

    RETROFIT <-->|"HTTP / JSON"| API
    LOGIC <-->|"Solicitudes externas"| WEATHER["API meteorológica"]
```

## 5. Flujo de navegación

El siguiente diagrama representa el flujo general de acceso y navegación de los usuarios.

```mermaid
flowchart TD
    A["Inicio"] --> B{"Sesión iniciada"}
    B -->|No| C["Inicio de sesión"]
    C --> D["Validación de credenciales"]
    D -->|Correctas| E["Pantalla principal"]
    D -->|Incorrectas| C
    B -->|Sí| E

    E --> F["Consultar salas"]
    E --> G["Mis reservas"]
    E --> H["Información meteorológica"]
    E --> I["Perfil"]

    F --> J["Seleccionar sala"]
    J --> K["Consultar disponibilidad"]
    K --> L["Seleccionar fecha y horario"]
    L --> M["Confirmar reserva"]

    E --> N{"Perfil coordinador"}
    N -->|Sí| O["Panel de administración"]
    O --> P["Administrar salas"]
    O --> Q["Gestionar reservas"]
    O --> R["Gestionar usuarios"]
```

## 6. Proceso de reserva

El proceso contempla la validación de disponibilidad antes de registrar una reserva, evitando conflictos de horario para una misma sala.

```mermaid
flowchart TD
    A["Seleccionar sala"] --> B["Seleccionar fecha"]
    B --> C["Consultar disponibilidad"]
    C --> D{"¿Horario disponible?"}

    D -->|No| E["Informar indisponibilidad"]
    E --> C

    D -->|Sí| F["Seleccionar bloque horario"]
    F --> G["Enviar solicitud al backend"]
    G --> H["Validar disponibilidad"]
    H --> I{"¿Reserva válida?"}

    I -->|No| J["Informar conflicto"]
    J --> C

    I -->|Sí| K["Registrar en PostgreSQL"]
    K --> L["Confirmar reserva"]
```

## 7. Funcionamiento offline

La aplicación incorpora almacenamiento local mediante Room, permitiendo consultar información previamente sincronizada cuando el dispositivo no dispone de conexión con el servidor.

En este escenario, se mantienen disponibles los últimos datos almacenados y se informa la fecha y hora de su última actualización. La creación de nuevas reservas queda restringida mientras no exista conexión.

Este mecanismo permite mantener el acceso a información de consulta sin depender permanentemente de la conectividad.

## 8. Infraestructura y despliegue

El backend se encuentra desplegado en una instancia de AWS EC2 y utiliza Spring Boot para exponer los servicios REST de la aplicación.

La persistencia central se realiza mediante PostgreSQL, ejecutado en un contenedor Docker. La aplicación Android se comunica con el backend mediante solicitudes HTTP y utiliza autenticación JWT para acceder a los recursos protegidos.

## 9. Resultado del proyecto

El resultado es una aplicación móvil funcional que centraliza la consulta y reserva de salas académicas, incorporando herramientas de administración, autenticación y almacenamiento local.

La solución integra tecnologías de desarrollo Android, servicios REST y persistencia relacional, proporcionando una plataforma para mejorar la organización y gestión de los espacios académicos.

## 10. Repositorios

**Frontend – Aplicación Android:**  
https://github.com/Fideito14/Proyecto-Reserva-de-salas-Frontend

**Backend – Servicios REST:**  
https://github.com/Fideito14/ProyectoReservaDeSalas-Backend

---

**Proyecto académico de desarrollo de aplicaciones móviles.**
