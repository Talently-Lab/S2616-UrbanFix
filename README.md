# UrbanFix Solutions | S2616

Marketplace de oficios que conecta clientes con técnicos independientes para gestionar solicitudes de mantenimiento y reparación de forma estructurada y trazable.

Proyecto colaborativo desarrollado durante la simulación laboral de Talently Lab.

## Demo oficial — 30/11/2026

| Servicio | Enlace |
|---|---|
| Frontend (Vercel) | [Abrir UrbanFix](https://urbanfix-2616-qa.vercel.app/) |
| Backend (Render) | [API REST](https://s2616-urbanfix.onrender.com/api) |
| Estado del servidor | [Health check](https://s2616-urbanfix.onrender.com/health) |

Solicitar las credenciales de prueba al equipo por un canal privado. Utilizar datos ficticios.

## Funcionalidades del entorno de demostración

- **Cliente:** registro, inicio de sesión, creación y seguimiento de solicitudes.
- **Técnico:** consulta de solicitudes disponibles, aceptación, inicio y finalización de servicios.
- **Administrador:** consulta de solicitudes, gestión de usuarios y control de acceso por roles.

## Stack tecnológico

| Frontend | Backend | Infraestructura |
|---|---|---|
| React 19, Vite 8 | Node.js, Express 5 | Vercel, Render |
| Tailwind CSS 4, React Router 7 | Prisma 7, PostgreSQL | Docker |
| Axios, Context API | JWT, bcryptjs, Zod | Git, GitHub |
| pnpm, Oxlint | npm | |

## Estado de entrega — cierre del 30/11/2026

El entorno oficial de demostración utiliza autenticación real y permite recorrer el circuito **cliente–técnico–administrador**. Las correcciones de control de acceso por roles y navegación directa se encuentran disponibles en el entorno de demostración.

El equipo de QA informó la ejecución y entrega de las pruebas asignadas. Su documentación final se incorporó a `main` mediante el **[PR #23](https://github.com/Talently-Lab/S2616-UrbanFix/pull/23)**. Los resultados, las evidencias y las observaciones —incluidas las relativas al comportamiento de acceso denegado **403** frente a los criterios originales de redirección— deben consultarse en los [informes de QA](./qa/reportes/). **Prueba ejecutada no implica necesariamente prueba aprobada**: los resultados específicos se detallan en dichos informes.

**Alcance de la entrega:** el despliegue de demostración puede incluir correcciones de integración aún no incorporadas a `main`; por lo tanto, no se garantiza que la rama principal reproduzca exactamente el entorno publicado. El código de la aplicación se mantiene sin modificaciones para el cierre de la presentación.

## Documentación de calidad (QA)

La carpeta [`qa/`](./qa/) contiene los materiales de la entrega final:

- [Plan de pruebas](./qa/plan-de-pruebas/): casos y criterios de validación.
- [Reportes](./qa/reportes/): resultados, incidencias, observaciones e informe final.
- [Evidencias](./qa/evidencias/): registros de las pruebas realizadas.
- [Postman](./qa/postman/): colección de solicitudes y plantilla de entorno para las verificaciones de API.

Consultar el [README de QA](./qa/README.md) para la organización y el uso de estos recursos. Las tareas de seguridad y navegación documentadas incluyen **KAN-266, KAN-267 y KAN-268**.

## Mejoras posteriores al MVP y verificaciones adicionales

- Telemetría (KAN-234): propuesta post-MVP; su implementación e integración requieren coordinación con Backend.
- Estadísticas administrativas: integración con Backend post-MVP; los conteos actuales pueden estar limitados por la paginación.
- Railway: entorno alternativo pendiente de validación autenticada.
- Pagos integrados y chat en tiempo real: fuera del alcance del MVP.

<details>
<summary>📖 Datos del proyecto</summary>

## Problema
La contratación de oficios independientes suele ser un caos informal: acuerdos por WhatsApp, poca trazabilidad y falta de organización.

## Solución (MVP)
Plataforma web tipo SPA que permite:
- Registro público de clientes y técnicos; inicio de sesión con tres roles: **cliente**, **técnico** y **administrador**.
- Clientes: crear y gestionar solicitudes de servicio.
- Técnicos: consultar solicitudes, aceptar trabajos e iniciar y finalizar servicios.
- Administrador: panel básico de gestión.
- Consumo de API REST.
- Despliegue del entorno de demostración.

## Fuera de alcance
- Pagos integrados.
- Chat en tiempo real.

## Objetivo técnico
Demostrar una SPA con autenticación, manejo de múltiples roles, consumo de API REST y despliegue web, como resultado del trabajo colaborativo de un equipo multidisciplinario.

## Documentación
Información detallada del proyecto en Confluence: [CUF - Wiki del proyecto](https://stefaniasanudo.atlassian.net/wiki/spaces/CUF/overview)
Inventario de componentes visuales (tablero Kanban): [COMPONENTES.md](./COMPONENTES.md)

Entrega final de pruebas: [documentación de QA](./qa/README.md)

</details>

<details>
<summary>👥 Equipo y roles</summary>

## Integrantes y responsabilidades

| Área | Integrantes | Responsabilidad principal |
|---|---|---|
| Project Management | Stefanía Sañudo | Coordinación, planificación y seguimiento de la entrega. |
| Frontend | Erika Helfenstern, Cristina Noemí Carrizo | Interfaz, navegación e integración con la API. |
| Backend | Gonzalo, Julián | API REST, autenticación y lógica del servidor. |
| Data Analytics | Matías | Análisis y documentación de datos. |
| UX/UI | Carina Luna | Experiencia de usuario, diseño visual y componentes. |
| QA | Lorena Delgado | Planificación, ejecución y documentación de pruebas. |

Los nombres se presentan con el nivel de detalle confirmado en la documentación disponible. Las colaboraciones entre áreas se reflejan en los aportes y registros del proyecto.

Los contactos, credenciales y accesos de prueba se comparten únicamente por los canales internos autorizados.

</details>

<details>
<summary>⚙️ Cómo configurar el proyecto</summary>

## Estructura

```
S2616-UrbanFix/
├── frontend/   # SPA React (Vite + pnpm)
├── backend/    # API REST
├── qa/         # Pruebas y QA
└── data/       # Datos del proyecto
```

## Requisitos
- [Node.js](https://nodejs.org/) (LTS)
- [pnpm](https://pnpm.io/) (`npm install -g pnpm`)

## Instalación

```bash
# Frontend
cd frontend
pnpm install --frozen-lockfile
cp .env.example .env
pnpm dev        # http://localhost:5173
```

### Variables de entorno (frontend)

Copiar `.env.example` a `.env`:

| Variable | Descripción |
|----------|-------------|
| `VITE_API_URL` | URL base de la API REST para axios. Default `http://localhost:3001/api` |
| `VITE_MOCK_AUTH` | `false`: autenticación real en el entorno de demo. `true`: modo simulado para desarrollo local. Verificar el valor por defecto de la rama utilizada. |

## Arquitectura frontend (base documentada desde Semana 2)

### Estructura de carpetas

```
frontend/src/
├── components/
│   ├── auth/              # ProtectedRoute (guard por rol)
│   ├── layout/            # AppShell (C01), Navbar (C02), PagePlaceholder
│   └── ui/                # design system base (ver abajo)
├── constants/roles.js     # ROLES: cliente | tecnico | admin
├── context/               # estado global (AuthContext)
├── hooks/                 # useAuth, useToast
├── pages/                 # vistas completas por ruta (public, cliente, tecnico, admin)
├── routes/index.jsx       # definición de rutas (React Router)
└── services/              # acceso a datos (axios)
    ├── api.js             # instancia de axios + interceptores (token y 401)
    ├── client.js          # alias de api.js (compatibilidad con imports existentes)
    └── auth.js            # login, register, me (mock o API real)
```

### Sistema de diseño

Fuente: [data/05-sistema-de-diseno-base.md](./data/05-sistema-de-diseno-base.md) y
[data/06-inventario-de-componentes.md](./data/06-inventario-de-componentes.md) (UX/UI, KAN-13).

**Tokens** declarados en `@theme` de `src/index.css` (Tailwind v4) — cada `--color-*` genera sus
propias utilidades (`bg-primary`, `text-text-muted`, `border-border-input`…):

| Grupo | Tokens |
|-------|--------|
| Marca y neutros | `primary` `primary-hover` `accent` `text` `text-muted` `bg` `surface` `border` `border-input` |
| Semánticos | `success` `warning` `error` `info` |
| Radios | `rounded-field` (6 px) · `rounded-card` (12 px) · `rounded-full` (etiquetas) |
| Tipografía | Inter (Google Fonts en `index.html`), pesos 400/500/600/700 |
| Breakpoints | `xs: 360` (referencia móvil) · `md: 768` · `lg: 1024` · `xl: 1280` |

Reglas aplicadas: foco visible de 2 px con `primary` (`:focus-visible` global en `index.css`),
alto mínimo de 44 px en botones y controles (`min-h-11`), etiqueta visible en cada campo, y
borde de campos con `border-input` (nunca `border`, no alcanza el contraste).

### Design system base (`src/components/ui`)

| Componente | Props principales | Estados / novedades |
|------------|-------------------|---------------------|
| `Button` | `variant` (primary/secondary/danger/ghost), `loading`, `disabled` | loading (spinner + disabled), min 44 px, foco 2 px |
| `ButtonLink` | `to`, `variant` | link con aspecto de botón (no anida `Button` en `Link`) |
| `Input` | `label`, `error`, `required`, `type` | error (borde + mensaje), **mostrar/ocultar contraseña** |
| `Select` | `label`, `error`, `options` | error, min 44 px |
| `Textarea` | `label`, `error`, `maxLength` | error, **contador de caracteres** (warning al 90 %) |
| `Modal` | `open`, `onClose`, `title`, `footer` | cerrado (`null`), Esc cierra, radio 12 px |
| `Badge` | `tone` (slate/emerald/amber/rose) | — |
| `Spinner` | `size` (sm/md/lg) | — |
| `EmptyState` | `title`, `description`, `action` | empty state |
| `ErrorAlert` | `message`, `onRetry` | error state (+ reintentar) |
| `ToastProvider` + `useToast` | `show(message, type)` | info/success/error con tokens semánticos, auto-cierra a los 4s |
| `RoleBadge` | `role` | etiqueta capitalizada (Cliente / Técnico / Admin) |

### Componentes de dominio y constantes

| Archivo | Qué aporta |
|---------|-----------|
| `components/solicitudes/EstadoSolicitudBadge.jsx` | **D1**: etiqueta con ícono + texto para los 6 estados, con los pares texto/fondo del sistema de diseño |
| `constants/estadosSolicitud.js` | códigos y etiquetas de `PENDIENTE … CANCELADA` + `opcionesEstados()` |
| `constants/categorias.js` | las 8 categorías del backend + `etiquetaCategoria()` / `opcionesCategorias()` |
| `constants/mensajesVacios.js` | mensajes de estado vacío (§3 del inventario) para `EmptyState` |

### Estado: contexto global vs local

**Va en contexto global (`src/context`):**
- **Sesión/Auth** (`AuthContext`): usuario, rol, `status` (`idle`/`loading`/`error`/`authenticated`), `login`, `register`, `logout`. Necesario en el navbar, los guards de ruta y cualquier llamada autenticada.
- **Toasts** (`ToastProvider`): feedback global de éxito/error.
- *(Extensión futura, si el flujo lo requiere: estado compartido de ofertas o trabajos.)*

**Se queda en estado local (useState en la página/componente):**
- Formularios (login, registro, nueva solicitud): los campos se resetean al navegar.
- Listados y filtros de una vista concreta (solicitudes del cliente, disponibles del técnico).
- UI transitoria: modal abierto/cerrado, paginación de una tabla.

Regla general: si dos componentes no emparentados necesitan el mismo dato, va a contexto; si solo lo usa una pantalla, useState local.

### Decisiones tomadas

- **React Router con `createBrowserRouter`**: rutas protegidas por rol con `ProtectedRoute` + `Navigate`; la estructura inicial contemplaba placeholders hasta la maquetación de diseño.
- **AuthContext con mock** (`services/auth.js`): para desarrollo local, `VITE_MOCK_AUTH=true` simula login/register/me (misma API que la real). El token de la sesión se guarda en `localStorage` (`urbanfix.session`) y el interceptor de axios lo adjunta automáticamente.
- **Tailwind CSS v4** vía plugin `@tailwindcss/vite` (sin `tailwind.config.js`).
- **Tokens de UX/UI aplicados** (Semana 3): el sistema de diseño base vive en `src/index.css` como `@theme`; los componentes de `components/ui` ya usan los tokens, el foco de 2 px, los 44 px mínimos y la etiqueta visible. **Recibido también el inventario oficial de componentes** (`data/06-inventario-de-componentes.md`).
- **Registro histórico de diseño (UX/UI, Semana 3)**: Home pública, dashboards, detalle de solicitud, tablas de admin (D5–D6), paginación (D9) y sidebar por rol (C03); ya aplicados los listados de cliente/técnico, `SolicitudCard`, `FilterChips`, el menú "Nombre ▾" del navbar y Nueva solicitud. Ver [data/07-pendientes-de-diseno.md](./data/07-pendientes-de-diseno.md) (el avance de implementación está en [COMPONENTES.md](./COMPONENTES.md)).

## Integración con la API (Semana 3)

El frontend se adaptó al contrato del backend (`backend/docs/API_CONTRACT.md`) **sin modificar nada de `backend/`**:

- **`services/api.js`**: instancia de axios con `baseURL` = `VITE_API_URL` (default `http://localhost:3001/api`).
  - *Request*: adjunta `Authorization: Bearer <token>` desde `localStorage` (`urbanfix.session`).
  - *Response*: ante un `401` limpia la sesión y redirige a `/login` (con guard para no entrar en bucle si ya estás en `/login`).
- **Envoltorio**: el backend responde `{ data: { usuario, token } }`; `services/auth.js` lo aplana a `{ token, user }` y mapea `usuario.rol` → `user.role` (minúsculas, igual que `ROLES`) y `usuario.nombre` → `user.name`. Por eso el resto de la app (`ProtectedRoute`, `RoleBadge`, `Home`) no cambió.
- **Errores**: `extractErrorMessage()` lee `error.response.data.error.message` y devuelve un `Error` con mensaje legible para el `ErrorAlert`.
- **Registro**: envía `{ email, password, nombre, celular?, rol }`, con contraseña mínima de 8 caracteres (zod en el backend). Solo `CLIENTE`/`TECNICO`, igual que el contrato.
- **Login**: el backend recibe sólo `{ email, password }`; la redirección post-login usa el `role` que devuelve la API. En modo mock sigue existiendo el selector de perfil para probar las rutas por rol.
- **Integración final:** el entorno de demostración utiliza la API real y PostgreSQL. Para desarrollo local, consultar la guía de Backend.


## Backend

API REST con Node.js, Express, Prisma y PostgreSQL. Consultar la [guía de Backend](./backend/README.md) y el [contrato de API](./backend/docs/API_CONTRACT.md).

El backend utiliza npm y dispone de `package-lock.json`. Las instrucciones de migraciones, seed y Docker de la guía requieren confirmación del equipo Backend antes de ejecutarse. Configurar `DATABASE_URL`, `PORT`, `JWT_SECRET` y `JWT_EXPIRES_IN` en un archivo local no versionado. No utilizar credenciales ni bases de datos del entorno de demostración para pruebas locales.

</details>
