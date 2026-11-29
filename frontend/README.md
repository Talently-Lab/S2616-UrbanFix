# UrbanFix Solutions — Frontend

## Descripción

Aplicación web SPA desarrollada con React para UrbanFix Solutions, una plataforma que conecta clientes con técnicos independientes para gestionar solicitudes de mantenimiento y reparación.

Proyecto colaborativo de Talently Lab — Equipo S2616.

## Demo oficial

- Frontend: https://urbanfix-2616-qa.vercel.app/
- Backend: https://s2616-urbanfix.onrender.com/api
- Health check: https://s2616-urbanfix.onrender.com/health

Las credenciales de demostración se comparten de forma privada con el equipo.

## Equipo Frontend

- Erika Helfenstern
- Cristina Carrizo

## Stack tecnológico

- React 19.2
- Vite 8.3
- JavaScript
- Tailwind CSS 4.3
- React Router DOM 7.18
- Axios
- Context API
- Oxlint
- pnpm

## Funcionalidades del MVP

### Cliente

- Registro e inicio de sesión.
- Creación de solicitudes de servicio.
- Consulta y seguimiento de solicitudes.
- Visualización de estados.

### Técnico

- Consulta de solicitudes disponibles.
- Aceptación de trabajos.
- Inicio y finalización de servicios.
- Seguimiento de trabajos asignados.

### Administrador

- Dashboard administrativo.
- Gestión de usuarios.
- Consulta de solicitudes.
- Control de acceso por roles.

## Requisitos

- Node.js LTS compatible con Vite 8.
- pnpm.
- Git.
- Backend disponible para autenticación real.

## Instalación local

Desde la raíz del repositorio:

```bash
cd frontend
pnpm install --frozen-lockfile
cp .env.example .env
pnpm dev
```

La aplicación estará disponible en:

http://localhost:5173

## Variables de entorno

Configurar el archivo `.env`:

```env
VITE_API_URL=http://localhost:3001/api
VITE_MOCK_AUTH=false
```

- `VITE_API_URL`: dirección base de la API REST.
- `VITE_MOCK_AUTH`: permite utilizar autenticación simulada durante el desarrollo local, según la configuración de la rama.

El entorno oficial de demostración utiliza autenticación real.

No incluir credenciales ni secretos en archivos versionados.

## Comandos disponibles

| Comando | Descripción |
|---------|-------------|
| `pnpm dev` | Iniciar servidor de desarrollo |
| `pnpm build` | Generar compilación de producción |
| `pnpm preview` | Visualizar compilación local |
| `pnpm lint` | Ejecutar análisis estático |

## Arquitectura

```text
frontend/
├── public/
├── src/
│   ├── components/
│   │   ├── auth/
│   │   ├── layout/
│   │   └── ui/
│   ├── constants/
│   ├── context/
│   ├── hooks/
│   ├── pages/
│   ├── routes/
│   └── services/
├── .env.example
├── package.json
└── pnpm-lock.yaml
```

La aplicación utiliza componentes reutilizables, gestión de sesión mediante Context API y servicios centralizados para la comunicación con Backend.

## Autenticación y seguridad

- Autenticación mediante JWT.
- Protección de rutas según el rol.
- Redirección al iniciar sesión según el perfil.
- Interceptores de Axios.
- Manejo de sesiones no autorizadas.
- Pantalla de acceso denegado (403).
- Restricciones de acceso administrativo aplicadas también desde Backend.

## Despliegue

El entorno oficial de demostración utiliza:

- Vercel para Frontend.
- Render para Backend.
- PostgreSQL para persistencia de datos.

La configuración SPA mediante `vercel.json` permite resolver las rutas gestionadas por React Router en el entorno de demostración.

Las correcciones de integración del entorno desplegado pueden no estar incorporadas todavía a la rama `main`.

## Validaciones realizadas

- Inicio de sesión por roles.
- Creación de solicitudes.
- Aceptación de solicitudes por técnicos.
- Inicio y finalización de servicios.
- Consulta desde el panel administrativo.
- Restricciones de acceso por roles.
- Navegación directa a rutas protegidas.

La validación formal de QA permanece pendiente de cierre.

### Tickets relacionados

- KAN-266: acceso a paneles de otro rol.
- KAN-267: modificación no autorizada de roles.
- KAN-268: error 404 en rutas protegidas.
- KAN-256: despliegue Frontend.
- KAN-257: documentación profesional.

## Mejoras post-MVP

- Integración de telemetría con Data Analytics.
- Estadísticas administrativas mediante Backend.
- Validación completa del entorno alternativo Railway.

## Documentación complementaria

- [README principal](../README.md)
- [Documentación Backend](../backend/README.md)
- [Contrato de API](../backend/docs/API_CONTRACT.md)
- [Inventario de componentes](../COMPONENTES.md)
- [Confluence del proyecto](https://stefaniasanudo.atlassian.net/wiki/spaces/CUF/overview)

---

UrbanFix Solutions — S2616 | Talently Lab 2026
