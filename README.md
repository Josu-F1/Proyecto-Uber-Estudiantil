# 🚗 Proyecto Uber Estudiantil — Plataforma de Viajes Compartidos Universitarios

**Proyecto Uber Estudiantil** (también conocido bajo el nombre técnico **U-Ride**) es una plataforma web monorepo diseñada para que estudiantes de una institución educativa puedan coordinar y compartir viajes de manera segura, eficiente y completamente verificada. El sistema valida las cuentas mediante correos institucionales, ofrece roles diferenciados y proporciona un ecosistema robusto de seguridad, pagos y geolocalización.

Este repositorio está desarrollado bajo estándares profesionales de ingeniería de software, utilizando una **Arquitectura Limpia (Clean Architecture)** en el backend y un flujo de trabajo moderno en el frontend respaldado por un **completo ecosistema de pruebas unitarias, integración y extremo a extremo (E2E)**.

---

## 📋 Tabla de Contenidos

- [✨ Características Principales](#-características-principales)
- [🛠️ Stack Tecnológico](#️-stack-tecnológico)
- [🏗️ Arquitectura del Software](#️-arquitectura-del-software)
- [🗄️ Esquema de Base de Datos](#️-esquema-de-base-de-datos)
- [📁 Estructura del Monorepo](#-estructura-del-monorepo)
- [🚀 Instalación y Configuración](#-instalación-y-configuración)
- [📊 Carga de Datos (Seed)](#-carga-de-datos-seed)
- [🧪 Ecosistema de Pruebas (Testing Suite)](#-ecosistema-de-pruebas-testing-suite)
- [⚡ Ejecución en Desarrollo](#-ejecución-en-desarrollo)
- [🏭 Despliegue y Orquestación (PM2 y Docker)](#-despliegue-y-orquestación-pm2-y-docker)
- [🌳 Endpoints de la API](#-endpoints-de-la-api)
- [💻 Guía de Desarrollo](#-guía-de-desarrollo)
- [👥 Contribuidores y Licencia](#-contribuidores-y-licencia)

---

## ✨ Características Principales

### 👤 Usuarios y Seguridad
* **Registro Institucional:** Autenticación estricta con correos académicos verificados (`@uride.edu.ec` o similar) y sistema de envío de códigos OTP.
* **Perfiles Detallados:** Información sobre carreras, zonas/barrios de origen, biografías y datos de contacto/teléfono de emergencia.
* **Roles Definidos:** Roles de **Pasajero (Passenger)**, **Conductor (Driver)** y **Administrador (Admin)**.
* **Sistema de Reputación:** Calificaciones cruzadas con comentarios tras finalizar cada viaje.
* **Auditoría del Sistema:** Registro detallado de acciones en una tabla de auditoría para fines de seguridad.

### 🚗 Core de Negocio (Viajes)
* **Publicación de Viajes:** Conductores registran rutas especificando origen, destino, plazas disponibles, precio por asiento, vehículo y reglas del viaje.
* **Búsqueda y Filtros:** Búsqueda avanzada de viajes disponibles filtrando por origen, destino, asientos libres y hora de salida.
* **Flujo de Reservas:** Los pasajeros envían solicitudes con mensajes opcionales; el conductor puede aceptarlas o rechazarlas.
* **Seguimiento GPS (Tracking):** Envío en tiempo real de coordenadas de geolocalización (latitud, longitud, velocidad, rumbo) mientras el viaje está en progreso.
* **Ciclo de Viajes:** Transición automática de estados del viaje (`PUBLISHED` ➔ `FULL` ➔ `IN_PROGRESS` ➔ `COMPLETED` o `CANCELLED`).

### 💰 Pagos e Incidentes
* **Pasarela de Pagos:** Soporte para transacciones en Efectivo (Cash), Transferencias y pagos virtuales con **PayPal** (integración directa con botones inteligentes SDK).
* **Gestión de Reportes:** Los estudiantes pueden reportar comportamientos inadecuados o problemas de seguridad adjuntando evidencias.
* **Panel Administrativo:** Monitoreo global de estadísticas, suspensión temporal o permanente de cuentas problemáticas, y resolución de incidentes.

---

## 🛠️ Stack Tecnológico

### Frontend (`packages/frontend`)
* **React 18 & Vite:** Framework reactivo ultra-rápido para la interfaz de usuario.
* **TypeScript:** Tipado estático para garantizar la robustez del código frontend.
* **Tailwind CSS:** Diseño moderno, responsivo y ágil mediante clases de utilidad.
* **React Router Dom (v6):** Manejo de rutas del lado del cliente y protección de dashboards.
* **Leaflet & React-Leaflet:** Mapas interactivos para la selección de rutas y rastreo GPS.

### Backend (`packages/backend`)
* **Node.js & Express.js:** Entorno de ejecución y framework minimalista para APIs REST.
* **TypeScript:** Código limpio y fuertemente tipado.
* **PostgreSQL:** Base de datos relacional para consistencia y auditoría de datos.
* **JWT (JSON Web Tokens):** Flujo de autenticación seguro basado en Access Tokens y Refresh Tokens.
* **Nodemailer:** Envío automatizado de correos para verificación de cuentas y recuperación de contraseñas.

### Infraestructura y Herramientas Comunes
* **pnpm Workspaces:** Gestor de paquetes ultrarrápido configurado para monorepositorios.
* **Docker & Docker Compose:** Containerización de la base de datos PostgreSQL.
* **PM2:** Gestor de procesos en producción para el balanceo y monitorización de servicios.

---

## 🏗️ Arquitectura del Software

### Clean Architecture en el Backend

El backend está diseñado bajo los principios de **Clean Architecture (Arquitectura Limpia)**. Esto aísla las reglas de negocio de la base de datos y de los frameworks de entrega (Express, HTTP), facilitando el mantenimiento y permitiendo pruebas automáticas aisladas.

```
                  ┌─────────────────────────────────────────┐
                  │          HTTP / Express Route           │  ← Capa de Infraestructura (Controladores)
                  ├─────────────────────────────────────────┤
                  │     Application / Use Cases             │  ← Capa de Aplicación (Lógica de Negocio)
                  ├─────────────────────────────────────────┤
                  │   Domain / Entities & Interfaces        │  ← Capa de Dominio (Reglas de Negocio Puras)
                  ├─────────────────────────────────────────┤
                  │   Infrastructure / Repositories & DB    │  ← Capa de Datos (Acceso a BD, Servicios de terceros)
                  └─────────────────────────────────────────┘
```

* **Domain (Dominio):** Contiene las entidades puras de la aplicación (como `User`, `Ride`, `Payment`) y define las interfaces (`IUserRepository`, `IPaymentService`) que deben cumplir los adaptadores externos.
* **Application (Aplicación):** Contiene los casos de uso (`LoginUseCase`, `CreateRideUseCase`, `VerifyEmailUseCase`) y los DTOs (Data Transfer Objects). Ejecuta la lógica del negocio orquestando entidades y repositorios.
* **Infrastructure (Infraestructura):** Implementa el acceso a la base de datos (repositorios de PostgreSQL usando queries SQL nativas), controladores HTTP de Express, routers, middlewares de autenticación, y servicios externos como Nodemailer o JWT.

#### Inyección de Dependencias
Para asegurar el desacoplamiento, todas las dependencias se inyectan a través del constructor. Esto permite cambiar, por ejemplo, el repositorio de PostgreSQL por un mock de memoria en los tests de manera trivial:
```typescript
// Ejemplo de inyección de dependencias
const userRepository = new UserRepository();
const emailService = new EmailService();
const verifyEmailUseCase = new VerifyEmailUseCase(userRepository, emailService);
const userController = new UserController(verifyEmailUseCase);
```

---

## 🗄️ Esquema de Base de Datos

El motor de base de datos utilizado es **PostgreSQL**. A continuación se detallan las tablas principales del sistema representadas en el dump SQL (`baseCompleta.sql`):

| Tabla | Propósito | Relaciones Clave |
| :--- | :--- | :--- |
| **`usuarios`** | Almacena cuentas, contraseñas hash, roles (`STUDENT`, `ADMIN`), reputación y estado de suspensión. | - |
| **`perfiles_usuario`** | Información complementaria del estudiante (carrera, teléfono, zona, contacto de emergencia). | `usuario_id` (FK ➔ `usuarios.id`) |
| **`vehiculos`** | Información de autos registrados por conductores (placa, marca, modelo, capacidad de pasajeros). | `propietario_id` (FK ➔ `usuarios.id`) |
| **`viajes`** | Rutas publicadas con zonas, horas de salida, precios, asientos disponibles y estado (`PUBLISHED`, `IN_PROGRESS`, etc.). | `conductor_id` (FK ➔ `usuarios.id`), `vehiculo_id` (FK ➔ `vehiculos.id`) |
| **`solicitudes_viaje`** | Reservaciones de asientos enviadas por pasajeros a conductores con estados (`PENDING`, `ACCEPTED`, `REJECTED`). | `viaje_id` (FK ➔ `viajes.id`), `pasajero_id` (FK ➔ `usuarios.id`) |
| **`pagos`** | Control de transacciones monetarias (monto, método de pago, referencia externa e imagen de comprobante). | `solicitud_viaje_id` (FK ➔ `solicitudes_viaje.id`) |
| **`seguimiento_viaje`** | Coordenadas GPS del viaje activo (latitud, longitud, rumbo, velocidad). | `viaje_id` (FK ➔ `viajes.id`) |
| **`eventos_viaje`** | Historial de estados por los que ha pasado un viaje (`STARTED`, `COMPLETED`, etc.). | `viaje_id` (FK ➔ `viajes.id`) |
| **`calificaciones`** | Puntuaciones de 1 a 5 y comentarios asignados entre conductores y pasajeros. | `viaje_id` (FK), `calificador_id` (FK), `calificado_id` (FK) |
| **`reportes`** | Denuncias o reclamos sobre conductas inapropiadas que son revisadas por los administradores. | `reportante_id` (FK), `reportado_id` (FK), `viaje_id` (FK) |
| **`reglas_seguridad`** | Políticas de seguridad cargadas en base de datos para mostrar dinámicamente en el frontend. | - |
| **`registros_auditoria`** | Bitácora de operaciones y cambios realizados en el sistema. | `realizado_by` (FK ➔ `usuarios.id`) |

---

## 📁 Estructura del Monorepo

El proyecto utiliza un espacio de trabajo **pnpm (Workspaces)** estructurado de la siguiente forma:

```
Proyecto-Uber-Estudiantil/
├── packages/
│   ├── backend/                # API REST (NodeJS + Express + TypeScript)
│   │   ├── src/
│   │   │   ├── main.ts         # Inicialización del servidor
│   │   │   ├── app.ts          # Configuración de Express y Middlewares
│   │   │   ├── config/         # Conexión a Base de Datos y Variables de Entorno
│   │   │   ├── modules/        # Módulos del negocio organizados por capas
│   │   │   │   ├── auth/       # Registro, Login, Recuperación, Verificación
│   │   │   │   ├── rides/      # Gestión y publicación de rutas de viajes
│   │   │   │   └── ...         # Módulos de pagos, perfiles, reportes, tracking, etc.
│   │   │   └── shared/         # Tipos compartidos, middlewares y manejadores de errores
│   │   ├── scripts/            # Scripts para sembrado de datos y pruebas rápidas de API
│   │   ├── tests/              # Suites de Pruebas Unitarias y de Integración
│   │   └── package.json
│   │
│   ├── frontend/               # Aplicación Web (React + Vite + Tailwind)
│   │   ├── src/
│   │   │   ├── main.tsx        # Punto de entrada de React
│   │   │   ├── App.tsx         # Configuración de Rutas (React Router)
│   │   │   ├── components/     # Componentes compartidos (Mapas, Botones, Inputs, Layouts)
│   │   │   ├── pages/          # Páginas (Login, Registro, Dashboard, Viajes, Reportes)
│   │   │   └── services/       # Clientes HTTP (Axios) para comunicarse con el backend
│   │   ├── cypress/            # Pruebas E2E del módulo Frontend
│   │   └── package.json
│   │
│   └── shared/                 # Código y tipos TypeScript compartidos en todo el monorepo
│
├── tests/                      # Suite Cypress E2E Global del Monorepo
│   ├── e2e/                    # Pruebas integradas de flujos completos
│   ├── cypress.config.ts
│   └── package.json
│
├── baseCompleta.sql            # Dump completo de la estructura y datos de la Base de Datos
├── docker-compose.yml          # Orquestación del contenedor de PostgreSQL
├── ecosystem.config.js         # Configuración del servidor con PM2 para producción
├── setup.sh                    # Script bash para automatizar la configuración inicial
├── start-system.bat            # Script por lotes de Windows para levantar el sistema con PM2
├── pnpm-workspace.yaml         # Configuración de espacios de trabajo del monorepo
└── README.md                   # Este archivo informativo
```

---

## 🚀 Instalación y Configuración

### ⚡ Configuración Automatizada (Recomendado)
El proyecto incluye un script en Bash (`setup.sh`) que automatiza por completo la instalación de dependencias, creación de bases de datos PostgreSQL local y compilación del código TypeScript.

Para ejecutarlo, simplemente corre desde tu terminal Bash:
```bash
bash setup.sh
```

---

### 🔧 Configuración Manual Paso a Paso

Si prefieres realizar la configuración de manera manual o estás en un entorno específico, sigue estos pasos:

#### 1. Clonar el Repositorio
```bash
git clone https://github.com/Josu-F1/Proyecto-Uber-Estudiantil.git
cd Proyecto-Uber-Estudiantil
```

#### 2. Instalar pnpm (si no está instalado) e Instalar Dependencias
Instala el gestor de paquetes de manera global e instala el monorepo entero:
```bash
npm install -g pnpm
pnpm install
```

#### 3. Configurar Variables de Entorno
Copia los archivos de plantilla `.env` y configura tus credenciales locales:
* En la raíz del proyecto, asegúrate de tener un archivo `.env` configurado.
* En `packages/backend/.env` establece los datos de acceso para PostgreSQL y JWT.

*Ejemplo de configuración en `packages/backend/.env`:*
```env
PORT=3002
NODE_ENV=development
DB_USER=postgres
DB_PASSWORD=tu_contraseña_postgres
DB_HOST=localhost
DB_PORT=5432
DB_NAME=u_ride_esp
JWT_SECRET=tu_jwt_secreto_super_largo
JWT_REFRESH_SECRET=tu_jwt_refresh_secreto_super_largo
EMAIL_USER=tu_correo_gmail@gmail.com
EMAIL_PASS=tu_password_de_aplicacion_gmail
```

#### 4. Levantar la Base de Datos con Docker (Opcional)
Si prefieres no instalar PostgreSQL localmente en tu sistema operativo, puedes iniciarlo mediante Docker Compose:
```bash
pnpm docker:up
```
Este comando creará y levantará un contenedor PostgreSQL preconfigurado.

#### 5. Cargar el Esquema de la Base de Datos
Crea la base de datos `u_ride_esp` en tu cliente de PostgreSQL e importa la estructura del archivo `baseCompleta.sql`:
```bash
# Crear base de datos
createdb -U postgres u_ride_esp

# Importar el esquema y datos iniciales
psql -U postgres -d u_ride_esp -f baseCompleta.sql
```

---

## 📊 Carga de Datos (Seed)

Para poblar la base de datos con usuarios ficticios listos para realizar pruebas (conductores, pasajeros y administradores con viajes ya programados, perfiles completos e historial de seguimiento), ejecuta el siguiente comando desde la raíz del proyecto:

```bash
pnpm -F @u-ride/backend seed:data
```

Esto ejecutará el script `seed-data.js` que realiza las siguientes operaciones:
1. Limpia las tablas clave para evitar duplicados.
2. Inserta usuarios con contraseñas cifradas.
3. Inserta vehículos, perfiles de usuarios, reglas del sistema, calificaciones e incidentes de prueba.
4. Deja el sistema listo para interactuar.

---

## 🧪 Ecosistema de Pruebas (Testing Suite)

Este proyecto cuenta con una infraestructura de pruebas de nivel profesional, abarcando diferentes niveles de la pirámide de pruebas (unitarias, de integración, smoke tests de API, y extremo a extremo con Cypress).

A continuación se detalla cómo ejecutar cada tipo de prueba:

| Nivel de Prueba | Herramienta / Runner | Ubicación de los Archivos | Comando de Ejecución |
| :--- | :--- | :--- | :--- |
| **Unitarias (Backend)** | Jest + ts-jest | `packages/backend/tests/unit` | `pnpm -F @u-ride/backend test:unit` |
| **Integración (Backend)** | Jest + Supertest | `packages/backend/tests/integration` | `pnpm -F @u-ride/backend test:integration` |
| **API Smoke Tests** | Node.js HTTP | `packages/backend/scripts/test-apis.js` | `pnpm -F @u-ride/backend test:apis` |
| **Unitarias (Frontend)** | Vitest | `packages/frontend/src` | `pnpm -F @u-ride/frontend test` |
| **E2E (Frontend Módulos)** | Cypress (Local) | `packages/frontend/cypress/e2e` | (Abriendo Cypress desde el frontend) |
| **E2E (Globales de Flujo)** | Cypress (Workspace) | `tests/e2e` | `pnpm test:e2e` (consola) o `pnpm cypress:open` |

---

### 1. Pruebas Unitarias del Backend (Jest)
Validan de forma aislada las reglas de negocio puras, validadores de DTOs y lógica lógica de encriptación o validación de correos.
* **Comando:** `pnpm -F @u-ride/backend test:unit`
* **Pruebas clave:**
  * `auth.test.ts`: Validación de formato y creación de tokens.
  * `profile-validators.test.ts`: Comprobación de campos obligatorios en el perfil de estudiante.
  * `register.test.ts`: Reglas de contraseñas seguras y dominios de correos universitarios.
  * `recover-password.test.ts`: Comportamiento de tokens temporales de recuperación.

### 2. Pruebas de Integración del Backend (Jest + Supertest)
Prueban la interacción entre las distintas capas (Controllers, Use Cases y Repositories) verificando que las consultas SQL nativas se ejecuten correctamente y que el ciclo de vida de los datos persista de forma adecuada en la base de datos de pruebas.
* **Comando:** `pnpm -F @u-ride/backend test:integration`
* **Pruebas clave:**
  * `LoginUseCase.test.ts`: Validación de autenticación consultando la base de datos.
  * `UserProfileRepository.test.ts`: Escritura, lectura y actualización de perfiles en PostgreSQL.
  * `VerifyEmailUseCase.test.ts`: Actualización correcta del estado `esta_verificado` en la base de datos tras ingresar el código OTP.
  * `app.test.ts` y `auth.test.ts`: Levantamiento de las rutas de Express y validación de middlewares de protección JWT.

### 3. Pruebas de Funcionamiento de APIs (Smoke Tests)
Se trata de un script personalizado (`test-apis.js`) escrito en Node.js que simula un flujo completo del negocio llamando secuencialmente al servidor backend real en ejecución. Es excelente para validar de un solo golpe que todas las rutas clave de la API responden con los códigos de estado HTTP correctos.
* **Comando:** `pnpm -F @u-ride/backend test:apis`
* **Flujo validado por el script:**
  1. Intento de inicio de sesión con una cuenta no verificada (debe retornar `401 Unauthorized`).
  2. Inicio de sesión exitoso del conductor Carlos Martínez y almacenamiento de su JWT.
  3. Consulta del perfil del conductor y sus vehículos asociados.
  4. Consulta de viajes disponibles (estado `PUBLISHED`) y obtención de un ID de viaje.
  5. Consulta de solicitudes pendientes del viaje seleccionado.
  6. Consulta del historial de pagos y sumario financiero.
  7. Simulación de envío y recuperación del rastreo GPS (`/tracking/:id/current` e historia).
  8. Consulta de reportes y estadísticas en el endpoint de Administrador (usando token Admin).
  9. Registro de un usuario nuevo y verificación de su cuenta mediante el código simulado.

### 4. Pruebas Unitarias del Frontend (Vitest)
Validan los componentes individuales de React, los custom hooks y las utilidades sin necesidad de levantar un navegador pesado.
* **Comando:** `pnpm -F @u-ride/frontend test`
* **Adicionales:**
  * `pnpm -F @u-ride/frontend test:ui`: Abre una interfaz web de Vitest sumamente amigable para ver el estado de las pruebas.
  * `pnpm -F @u-ride/frontend test:coverage`: Genera un reporte detallado del porcentaje de código cubierto por las pruebas unitarias.

### 5. Pruebas E2E del Frontend (Cypress)
Prueban la experiencia de usuario real abriendo un navegador automatizado, interactuando con los botones de la interfaz, rellenando formularios y simulando la navegación.
* **Comando E2E Global (Consola Headless):** `pnpm test:e2e`
* **Comando E2E Global (Interfaz Interactiva):** `pnpm cypress:open`
* **Archivos E2E Principales implementados:**
  * `login.cy.ts` & `register.cy.ts`: Flujo completo de autenticación y redirecciones dinámicas de vistas.
  * `profile.cy.ts`: Edición de perfil estudiantil (carrera, barrio, contacto de emergencia).
  * `tripCreation.ts`: Formulario de publicación de viaje para conductores.
  * `searchRides.cy.ts`: Filtrado de viajes por origen y destino desde el panel del pasajero.
  * `travelRequest.cy.ts`: Flujo de solicitud para unirse a un viaje.
  * `completeTravel.cy.ts`: Flujo completo de punta a punta: inicio del viaje, envío de ubicación en el mapa, término del viaje y pago de la tarifa.
  * `adminPage.cy.ts`: Panel del administrador, visualización de estadísticas e historial de auditoría del sistema.

---

## ⚡ Ejecución en Desarrollo

Para arrancar el proyecto en modo de desarrollo local con soporte de **Hot Reload** (recarga en caliente tanto para los cambios en TypeScript del backend como del frontend):

Abre una terminal en la raíz del monorepo y ejecuta:
```bash
pnpm dev
```
Este comando iniciará de forma paralela los siguientes servidores:
* **Backend:** Ejecutándose en `http://localhost:3002`
* **Frontend:** Ejecutándose en `http://localhost:5173`

*¡Listo! Abre tu navegador en [http://localhost:5173](http://localhost:5173) y empieza a interactuar con la aplicación.*

---

## 🏭 Despliegue y Orquestación (PM2 y Docker)

Para entornos de producción o pruebas continuas, el monorepo está equipado para ejecutarse en segundo plano como servicios administrados.

### 📦 Orquestación de Contenedores con Docker
Puedes levantar todo el ecosistema (PostgreSQL de forma predeterminada, extensible a otros servicios) utilizando Docker Compose:
* **Iniciar servicios:** `pnpm docker:up`
* **Apagar servicios:** `pnpm docker:down`
* **Resetear base de datos y volumen:** `pnpm docker:reset`

### 💻 Gestión en segundo plano con PM2 (Producción)
Para servidores de producción (especialmente en entornos de servidores locales o Windows Server), se incluye un archivo de configuración de procesos de PM2 (`ecosystem.config.js`).

#### Comandos de control (desde la raíz):
* **Arrancar backend y frontend compilados:**
  ```bash
  start-system.bat
  ```
  *(Este script compila los proyectos de TypeScript e inicia PM2 cargando la configuración de `ecosystem.config.js` en segundo plano).*

* **Detener los servicios:**
  ```bash
  pnpm pm2:stop
  ```

* **Reiniciar los servicios:**
  ```bash
  pnpm pm2:restart
  ```

* **Eliminar procesos de la lista de PM2:**
  ```bash
  pnpm pm2:delete
  ```

* **Ver logs en tiempo real:**
  Las salidas estándar y de error se redirigen a archivos logs físicos ubicados en `./pm2_logs/` para facilitar la auditoría e inspección de errores del servidor.

---

## 🌳 Endpoints de la API

La API REST del backend expone los siguientes endpoints principales agrupados por módulos en la versión `/api/v1`:

### 🔐 Módulo de Autenticación (`/auth`)
* `POST /auth/register` - Registro de nuevos usuarios.
* `POST /auth/verify-email` - Verificación de OTP para correos institucionales.
* `POST /auth/login` - Inicio de sesión (Retorna token de acceso JWT y Refresh Token).
* `POST /auth/refresh` - Refresca el token de acceso expirado.
* `POST /auth/recover-password` - Solicita código de recuperación de contraseña.
* `POST /auth/reset-password` - Restablece la contraseña de usuario con el código OTP.
* `GET /auth/me` *(Protegido)* - Información del usuario con sesión activa.
* `POST /auth/logout` *(Protegido)* - Cierre de sesión.

### 👥 Módulo de Usuarios (`/users`)
* `GET /users/profile` *(Protegido)* - Obtiene el perfil ampliado del estudiante.
* `PUT /users/profile` *(Protegido)* - Actualiza la carrera, barrio, teléfono o datos de emergencia.
* `GET /users/vehicles` *(Protegido)* - Lista los vehículos asociados al usuario.
* `POST /users/vehicles` *(Protegido)* - Registra un nuevo vehículo para conductor.
* `DELETE /users/vehicles/:id` *(Protegido)* - Elimina un vehículo registrado.

### 🛣️ Módulo de Viajes (`/rides`)
* `POST /rides` *(Protegido - Driver)* - Publica un nuevo viaje.
* `GET /rides` *(Protegido)* - Busca viajes activos aplicando filtros.
* `GET /rides/my-rides` *(Protegido)* - Obtiene los viajes del usuario actual (como conductor o pasajero).
* `GET /rides/:id` *(Protegido)* - Detalles de un viaje específico.
* `PUT /rides/:id/status` *(Protegido - Driver)* - Cambia el estado del viaje (`IN_PROGRESS`, `COMPLETED`).
* `DELETE /rides/:id` *(Protegido - Driver)* - Cancela un viaje programado.

### 📨 Módulo de Solicitudes (`/ride-requests`)
* `POST /ride-requests` *(Protegido)* - Envía una solicitud para unirse a un viaje.
* `GET /ride-requests/ride/:rideId` *(Protegido - Driver)* - Obtiene las solicitudes de un viaje específico.
* `PUT /ride-requests/:id/status` *(Protegido - Driver)* - Acepta o rechaza la reserva de un pasajero.
* `GET /ride-requests/my-requests` *(Protegido)* - Historial de solicitudes del usuario.

### 💰 Módulo de Pagos (`/payments`)
* `POST /payments/create` *(Protegido)* - Inicia un pago (por PayPal o genera datos para transferencia).
* `POST /payments/confirm` *(Protegido)* - Confirma una transacción exitosa.
* `GET /payments/my-payments` *(Protegido)* - Historial de pagos realizados por el pasajero.
* `GET /payments/received` *(Protegido)* - Historial de pagos recaudados por el conductor.
* `GET /payments/summary` *(Protegido)* - Balance global de egresos e ingresos.

### 📡 Módulo de Tracking y Geolocalización (`/tracking`)
* `POST /tracking/:rideId/update` *(Protegido - Driver)* - Actualiza las coordenadas actuales del vehículo en viaje.
* `GET /tracking/:rideId/current` *(Protegido)* - Obtiene la ubicación en tiempo real de un viaje en progreso para los pasajeros.
* `GET /tracking/:rideId/history` *(Protegido)* - Historial de coordenadas del recorrido del viaje.

---

## 💻 Guía de Desarrollo

### Agregar una nueva funcionalidad al Backend
Para mantener los principios de Clean Architecture al crear una nueva funcionalidad (por ejemplo, "Guardar Ubicaciones Preferidas"):

1. **Definir la Entidad y el Repositorio en la capa de Domain:**
   Crea la interfaz del repositorio en `src/modules/saved-locations/domain/ISavedLocationsRepository.ts`.
2. **Crear el Use Case en la capa de Application:**
   Crea el caso de uso que implemente la lógica de negocio en `src/modules/saved-locations/application/usecases/SaveLocationUseCase.ts`.
3. **Implementar el Repositorio e Infraestructura:**
   Desarrolla las consultas SQL nativas en la capa de datos `src/modules/saved-locations/infrastructure/repositories/PgSavedLocationsRepository.ts`.
4. **Crear el Controlador e inyectar dependencias:**
   Desarrolla el controlador HTTP en `src/modules/saved-locations/infrastructure/controllers/SavedLocationsController.ts`.
5. **Vincular en las Rutas:**
   Registra las rutas Express correspondientes e inyecta la instancia del repositorio y caso de uso en `src/modules/saved-locations/saved-locations.routes.ts`.

---

## 👥 Contribuidores y Licencia

Este proyecto ha sido desarrollado con fines académicos y de demostración de arquitectura de software para soluciones de movilidad inteligente.

* **Josu** - *Propietario del Repositorio* - [Josu-F1](https://github.com/Josu-F1)
* **Marlon** - *Arquitecto de Software & Desarrollador Principal*
* **Claude / Antigravity** - *Asistentes en Calidad de Código, Pruebas Unitarias y Documentación*

---
**Última actualización de documentación:** Junio de 2026.
