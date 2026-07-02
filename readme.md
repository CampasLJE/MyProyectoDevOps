````markdown
# MyProyectoDevOpsCampas — Plataforma de Gestión de Actividades y Monitoreo DevOps

**Node.js · Express · Bootstrap · JavaScript · MySQL · GitHub Actions · Prometheus · Loki**

Plataforma web integral diseñada para la gestión de actividades y el monitoreo continuo de proyectos. Adoptando prácticas de DevOps, permite organizar el flujo de trabajo, administrar proyectos y asignar tareas en equipo, garantizando la estabilidad y el rendimiento del software mediante análisis de métricas, monitoreo en tiempo real y despliegue automatizado.

---

## Características Principales

Plataforma con soluciones centralizadas para la administración de flujos de trabajo y el seguimiento del ciclo de vida del software.

- **Gestión de Actividades:** Control de acceso mediante inicio de sesión para la administración y creación de proyectos.
- **Agenda de Tiempos y Responsables:** Asignación de tareas a miembros del equipo con registro detallado del tiempo estimado y real invertido en cada actividad.
- **Dashboard Interactivo:** Panel de control visual con diagramas tipo Gantt para el seguimiento del avance y los tiempos de entrega.
- **Comunicación por API REST:** Arquitectura desacoplada que conecta el frontend y el backend mediante servicios para el intercambio eficiente de información.
- **Automatización CI/CD:** Flujos de trabajo automatizados para pruebas, integración y despliegue continuo mediante GitHub Actions.
- **Monitoreo y Logs:** Seguimiento en tiempo real de la estabilidad y el rendimiento del sistema utilizando Prometheus y Loki.

---

## Tech Stack

| Tecnología | Herramienta |
|------------|-------------|
| **Runtime** | Node.js |
| **Framework Backend** | Express.js |
| **Frontend** | HTML, Bootstrap y JavaScript (Vanilla) |
| **Base de Datos** | MySQL |
| **Control de Versiones** | GitHub |
| **CI/CD** | GitHub Actions |
| **Despliegue** | Render / Railway |
| **Monitoreo** | Prometheus |
| **Gestión de Logs** | Loki |

---

## Quick Start

### Prerrequisitos

Antes de comenzar, asegúrate de tener instalado:

- Node.js 18 o superior.
- MySQL.
- Git.
- Una instancia de Prometheus.
- Una instancia de Loki.

---

### Clonar el repositorio

```bash
git clone https://github.com/tu-usuario/MyProyectoDevOpsCampas.git
cd MyProyectoDevOpsCampas
```

---

### Instalar dependencias

#### Backend

```bash
cd backend
npm install
```

#### Frontend

```bash
cd ../frontend
npm install
```

---

### Configuración del entorno

Crear un archivo `.env` dentro de la carpeta **backend**.

```env
PORT=3000

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=tu_contraseña
DB_NAME=miproyectodevops
```

---

### Ejecutar el proyecto

#### Backend

```bash
cd backend
npm run dev
```

#### Frontend

```bash
cd frontend
npm start
```

---

## Estructura del Proyecto

```text
MyProyectoDevOpsCampas/
│
├── .github/
│   └── workflows/              # Flujos CI/CD de GitHub Actions
│
├── backend/                    # API REST (Node.js + Express)
│
├── frontend/                   # HTML + Bootstrap + JavaScript
│
├── database/                   # Scripts SQL
│
├── docs/                       # Documentación técnica
│
├── images/                     # Recursos gráficos y capturas
│
├── .gitignore
├── LICENSE
└── README.md
```

---

## Arquitectura

### Frontend

Desarrollado con:

- HTML
- Bootstrap
- JavaScript (Vanilla)

Funciones principales:

- Inicio de sesión.
- Administración de proyectos.
- Gestión de tareas.
- Dashboard.
- Consumo de la API REST.

---

### Backend

Desarrollado con:

- Node.js
- Express.js

Responsabilidades:

- Autenticación.
- Gestión de proyectos.
- Gestión de tareas.
- Comunicación con MySQL.
- API REST.
- Registro de actividades.

---

## API REST

### Autenticación

| Método | Endpoint | Descripción |
|---------|----------|-------------|
| POST | `/api/auth/login` | Iniciar sesión |

### Proyectos

| Método | Endpoint | Descripción |
|---------|----------|-------------|
| POST | `/api/projects` | Crear un proyecto |

### Tareas

| Método | Endpoint | Descripción |
|---------|----------|-------------|
| POST | `/api/tasks` | Crear una tarea y asignar responsables |

### Dashboard

| Método | Endpoint | Descripción |
|---------|----------|-------------|
| GET | `/api/dashboard/metrics` | Obtener métricas del dashboard |

---

## Despliegue

| Componente | Plataforma |
|------------|------------|
| Backend | Render / Railway |
| Frontend | Render / Railway |
| Base de Datos | MySQL |

---

## Monitoreo

El proyecto incorpora herramientas DevOps para el monitoreo del sistema.

- **Prometheus** para la recopilación de métricas del servidor.
- **Loki** para el almacenamiento y consulta de logs de la aplicación.

---

## Licencia

Este proyecto se distribuye bajo la licencia **MIT**.

Consulta el archivo **LICENSE** para obtener más información.
````
