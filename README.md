<p align="center">
  <a href="https://vibekanban.com">
    <picture>
      <source srcset="frontend/public/vibe-kanban-logo-dark.svg" media="(prefers-color-scheme: dark)">
      <source srcset="frontend/public/vibe-kanban-logo.svg" media="(prefers-color-scheme: light)">
      <img src="frontend/public/vibe-kanban-logo.svg" alt="Logo de Vibe Kanban">
    </picture>
  </a>
</p>

<p align="center">Obtén 10 veces más de Claude Code, Gemini CLI, Codex, Amp y otros agentes de programación...</p>
<p align="center">
  <a href="https://www.npmjs.com/package/vibe-kanban"><img alt="npm" src="https://img.shields.io/npm/v/vibe-kanban?style=flat-square" /></a>
  <a href="https://github.com/BloopAI/vibe-kanban/blob/main/.github/workflows/publish.yml"><img alt="Estado de compilación" src="https://img.shields.io/github/actions/workflow/status/BloopAI/vibe-kanban/.github%2Fworkflows%2Fpublish.yml" /></a>
  <a href="https://deepwiki.com/BloopAI/vibe-kanban"><img src="https://deepwiki.com/badge.svg" alt="Preguntar a DeepWiki"></a>
</p>

<h1 align="center">
  <a href="https://jobs.polymer.co/vibe-kanban?source=github"><strong>¡Estamos contratando!</strong></a>
</h1>

![](frontend/public/vibe-kanban-screenshot-overview.png)

## Descripción General

Los agentes de programación con IA están escribiendo cada vez más el código del mundo y los ingenieros humanos ahora dedican la mayor parte de su tiempo a planificar, revisar y orquestar tareas. Vibe Kanban optimiza este proceso, permitiéndote:

- Cambiar fácilmente entre diferentes agentes de programación
- Orquestar la ejecución de múltiples agentes de programación en paralelo o en secuencia
- Revisar trabajo rápidamente e iniciar servidores de desarrollo
- Rastrear el estado de las tareas en las que están trabajando tus agentes de programación
- Centralizar la configuración de MCP de los agentes de programación
- Abrir proyectos de forma remota vía SSH cuando ejecutas Vibe Kanban en un servidor remoto

Puedes ver un video de descripción general [aquí](https://youtu.be/TFT3KnZOOAk).

## Instalación

Asegúrate de haberte autenticado con tu agente de programación favorito. Una lista completa de agentes de programación compatibles se puede encontrar en la [documentación](https://vibekanban.com/docs). Luego en tu terminal ejecuta:

```bash
npx vibe-kanban
```

## Documentación

Por favor dirígete al [sitio web](https://vibekanban.com/docs) para la documentación más reciente y guías de usuario.

## Soporte

Usamos [GitHub Discussions](https://github.com/BloopAI/vibe-kanban/discussions) para solicitudes de funcionalidades. Por favor abre una discusión para crear una solicitud de funcionalidad. Para errores por favor abre un issue en este repositorio.

## Contribuir

Preferimos que las ideas y cambios se presenten primero al equipo principal a través de [GitHub Discussions](https://github.com/BloopAI/vibe-kanban/discussions) o [Discord](https://discord.gg/AC4nwVtJM3), donde podemos discutir detalles de implementación y alineación con la hoja de ruta existente. Por favor no abras PRs sin antes discutir tu propuesta con el equipo.

## Desarrollo

### Requisitos Previos

- [Rust](https://rustup.rs/) (última versión estable)
- [Node.js](https://nodejs.org/) (>=18)
- [pnpm](https://pnpm.io/) (>=8)

Herramientas de desarrollo adicionales:
```bash
cargo install cargo-watch
cargo install sqlx-cli
```

Instalar dependencias:
```bash
pnpm i
```

### Ejecutar el servidor de desarrollo

```bash
pnpm run dev
```

Esto iniciará el backend. Se copiará una base de datos vacía desde la carpeta `dev_assets_seed`.

### Compilar el frontend

Para compilar solo el frontend:

```bash
cd frontend
pnpm build
```

### Compilar desde código fuente (macOS)

1. Ejecuta `./local-build.sh`
2. Prueba con `cd npx-cli && node bin/cli.js`


### Variables de Entorno

Las siguientes variables de entorno se pueden configurar en tiempo de compilación o en tiempo de ejecución:

| Variable | Tipo | Por Defecto | Descripción |
|----------|------|-------------|-------------|
| `POSTHOG_API_KEY` | Compilación | Vacío | Clave API de PostHog analytics (desactiva analytics si está vacío) |
| `POSTHOG_API_ENDPOINT` | Compilación | Vacío | Endpoint de PostHog analytics (desactiva analytics si está vacío) |
| `PORT` | Ejecución | Auto-asignado | **Producción**: Puerto del servidor. **Dev**: Puerto del frontend (backend usa PORT+1) |
| `BACKEND_PORT` | Ejecución | `0` (auto-asignado) | Puerto del servidor backend (solo modo dev, sobrescribe PORT+1) |
| `FRONTEND_PORT` | Ejecución | `3000` | Puerto del servidor dev del frontend (solo modo dev, sobrescribe PORT) |
| `HOST` | Ejecución | `127.0.0.1` | Host del servidor backend |
| `DISABLE_WORKTREE_ORPHAN_CLEANUP` | Ejecución | No establecido | Desactivar limpieza de git worktree (para depuración) |

**Variables de tiempo de compilación** deben establecerse al ejecutar `pnpm run build`. **Variables de tiempo de ejecución** se leen cuando la aplicación inicia.

### Despliegue Remoto

Al ejecutar Vibe Kanban en un servidor remoto (ej., vía systemctl, Docker, o hosting en la nube), puedes configurar tu editor para abrir proyectos vía SSH:

1. **Acceso vía túnel**: Usa Cloudflare Tunnel, ngrok, o similar para exponer la interfaz web
2. **Configura SSH remoto** en Configuración → Integración de Editor:
   - Establece **Host SSH Remoto** con el hostname o IP de tu servidor
   - Establece **Usuario SSH Remoto** con tu nombre de usuario SSH (opcional)
3. **Requisitos previos**:
   - Acceso SSH desde tu máquina local al servidor remoto
   - Claves SSH configuradas (autenticación sin contraseña)
   - Extensión Remote-SSH de VSCode

Cuando esté configurado, los botones "Abrir en VSCode" generarán URLs como `vscode://vscode-remote/ssh-remote+user@host/path` que abrirán tu editor local y se conectarán al servidor remoto.

Consulta la [documentación](https://vibekanban.com/docs/configuration-customisation/global-settings#remote-ssh-configuration) para instrucciones detalladas de configuración.
