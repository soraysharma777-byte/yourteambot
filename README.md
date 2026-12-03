<div align="center">

# Your Team

<img src="public/app-icon-512.png" alt="Your Team logo" width="180">

**An AI-powered multi-agent workforce platform.**

Development status: active local-first desktop application.

</div>

## 1. What is Your Team?

Your Team is a coordinated AI workforce: users assign objectives to a Manager, while the Manager plans work and coordinates specialist agents. It is not only a single chatbot. Each bot can have an agent runtime, model, conversation, tools, workspace context and optional computer access.

The application combines a chat interface with agents, team coordination, tasks, projects, connected services and local or hosted server workspaces.

## Download and run on Windows

<a href="https://github.com/milind-soni/OpenMausBot/releases/latest/download/OpenMausBot-setup.exe">Download Your Team for Windows</a>

1. Click the download button above. It downloads the latest 64-bit Windows installer.
2. When the download finishes, open the installer. It installs for your Windows user and launches Your Team automatically.
3. Add an AI provider in Settings to start using agents. Provider credentials are not included with the app.

The installer is for 64-bit Windows and does not require Node.js, pnpm or Git. Windows may show an unknown-publisher warning because the installer is currently unsigned.

## 2. Core architecture

- **React 19** frontend in TypeScript.
- **Tailwind CSS** and Vite for the renderer and development server.
- **Electron** for the Windows, macOS and Linux desktop runtime.
- **Express**-compatible Node.js harness server under `server/`.
- **Agent execution runtime** for local CLI and other provider integrations.
- **MCP integration** for external tools and resources.
- **Local persistence** for configuration, credentials, conversations and application state.
- **Task and routine scheduling** in the server runtime.
- **Electron preload bridge** with context isolation and restricted IPC.

## 3. AI workforce

The implemented team model includes a Manager and specialist roles:

- **Manager:** understands objectives, plans work, assigns specialists and coordinates execution.
- **Developer:** software implementation, debugging and testing support.
- **Researcher:** technical research, source collection and reports.
- **Designer:** UI/UX planning and interface specifications.
- **Tester:** test execution, bug identification and verification reporting.

Available delegation behavior depends on the selected agent runtime, team configuration and approval settings. The app provides team coordination and assignment tools; it does not guarantee autonomous completion of every objective.

## 4. Application features

- **Home:** landing and workspace entry points.
- **My Team:** create, configure and coordinate agents.
- **Chat:** one-to-one and team conversations with streaming replies and tool activity.
- **Tasks:** task creation and execution status.
- **Projects:** project context and workspace organization.
- **Connections:** provider, app and connected-service configuration.
- **Connect PC:** opt-in local computer access with explicit approval boundaries.
- **Integrations:** MCP servers and supported external app integrations.
- **Activity:** execution, notification and routine activity.
- **Settings:** appearance, engines, credentials, privacy, automation and application preferences.

Exact availability can vary by runtime and local or hosted server configuration.

## 5. AI providers

The repository contains provider and engine integrations for local and external runtimes. The current UI and connector catalog should be treated as the source of truth for available providers. API credentials are entered in Settings or provider setup flows and are not expected to be committed to the repository.

The secure Electron credential bridge and server-side credential storage are used where implemented. Do not place real keys in source files, environment files you plan to share, or command-line arguments.

## 6. MCP integrations

The app supports Model Context Protocol servers and tool discovery through the MCP configuration surfaces. MCP configuration can include server commands, endpoints and authentication settings, subject to the server and platform implementation.

Tool use follows runtime permissions and approval rules. Access and approval requirements vary by tool, bot and configured approval mode.

## 7. Connect PC

Connect PC exposes local computer capabilities only after explicit setup and permission approval. The implementation uses Electron-native dialogs and restricted IPC for sensitive actions.

Folder and file access is scoped to application workflows and native dialogs rather than unrestricted renderer access. Shell, screen, browser and file operations remain subject to the app's permission and approval system.

## 8. Installation requirements

- For the packaged Windows app: a supported 64-bit Windows PC. Node.js, pnpm and Git are not needed to install or run the packaged app.
- For building from source: Node.js 24 or newer and pnpm 10.33.0 via Corepack.

## 9. Development setup

Run these commands from PowerShell in the folder containing this project's source:

```powershell
corepack enable
corepack pnpm install
```

Start the native desktop app (not the browser version):

```powershell
corepack pnpm electron:dev
```

This starts the desktop window and its local app services together.

## 10. Running Your Team

- `pnpm dev`: Vite browser development server for UI development only.
- `pnpm dev:server`: backend development server.
- `pnpm electron:dev`: Electron desktop development mode with Vite and backend startup.
- `pnpm dev:desktop`: compatibility alias for `pnpm electron:dev`.
- `pnpm build`: frontend and server TypeScript validation plus Vite production build.
- `pnpm build:desktop`: production desktop resources.
- `pnpm package:win`: create a one-click Windows installer and a portable ZIP in `release/`.

### Install on Windows

1. Download the latest installer with the [Windows download button](https://github.com/milind-soni/OpenMausBot/releases/latest/download/OpenMausBot-setup.exe) and open it. The installer installs for the current Windows user and launches Your Team automatically.
2. To use the portable copy instead, extract `Your-Team-<version>-x64.zip` to a folder and open `Your Team.exe` inside the extracted folder.

To share the app, send either installer file to another person using your normal file-sharing method. They can run the installer on their own Windows PC; the ZIP must be extracted first. Each computer keeps its own app data. Agents and chats stay on the local computer unless you explicitly configure a separate hosted workspace.

The installer and ZIP are produced locally by `pnpm package:win`. This build does not use an upstream app-update feed or automatically download updates. Sharing the installer shares the application only; it does not sync conversations or create a shared workspace between computers.

## 11. Project structure

Important directories:

- `src/`: React renderer, components, state and localized UI.
- `server/`: Express harness server, provider runtime and persistence.
- `electron/`: Electron main process, preload bridge and native integration.
- `shared/`: types and contracts shared across application components.
- `packages/`: workspace packages, including the phone protocol.
- `scripts/`: build, packaging and verification automation.
- `public/`: web icons, manifest and static assets.
- `build/`: installer and application icon resources.
- `docs/`: technical documentation and verification recipes.
- `test/`, `tests/`, `*.test.*`: existing automated tests.

## 12. Database and persistence

The application uses local application data and server persistence rather than a browser-only database. Data locations and formats are managed by the server and Electron application profile.

Task, project and execution state is persisted by the server runtime. Conversations, checkpoints and credentials use server or platform-specific storage. Backups and migrations are implemented in application settings where available.

## 13. Security

- Electron uses context isolation and disables Node.js integration in renderer windows.
- Sensitive operations use a preload bridge and validated IPC handlers.
- Remote and local origins are distinguished for renderer capabilities.
- API credentials should be stored through the secure credential flows rather than source code.
- MCP and provider access follows configured approval levels and tool scopes.
- Native file dialogs and workspace boundaries reduce unrestricted file access.
- External navigation is handled through Electron navigation protections and external-link handling.

This README describes implemented controls but does not claim a formal security audit.

## 14. Testing

The repository uses Vitest, Node test runners and Electron-specific tests.

```powershell
pnpm typecheck
pnpm test
pnpm test:electron
pnpm check:electron
pnpm lint
pnpm build
```

The Windows packaging command is:

```powershell
pnpm package:win
```

Packaging output is written to `release/`. Installer success must be confirmed from an actual generated artifact.

## 15. Troubleshooting

### pnpm is not recognized

```powershell
corepack enable
corepack pnpm --version
```

### Git is not recognized

Install Git for Windows, reopen PowerShell and verify:

```powershell
git --version
```

### Missing dependencies

```powershell
corepack pnpm install
```

### Port 5199 is already in use

Set another Vite port:

```powershell
$env:OMB_UI_PORT="5200"
corepack pnpm electron:dev
```

For a backend port conflict:

```powershell
$env:OMB_PORT="8800"
corepack pnpm electron:dev
```

### Electron does not open

- Confirm Node.js and Electron dependencies are installed.
- Run `pnpm check:electron`.
- Check the console output from `pnpm electron:dev`.
- On Windows, allow Electron through any blocked local firewall prompt.

### Blank window

Confirm Vite is serving `http://127.0.0.1:5199/` and the backend is responding on `http://127.0.0.1:8799/`.

### Backend startup failure

Run `pnpm dev:server` directly to inspect the server error and verify required environment or native dependencies.

### Provider connection failure

Recheck provider credentials, engine installation, network access and provider status in Settings.

### MCP server failure

Verify the MCP command or URL, server dependencies, authentication and tool permissions.

### Windows packaging failure

Run `pnpm package:win` directly, then inspect Electron Builder output and `release/`. Native preparation steps must complete successfully on the target Windows architecture.

## 16. Roadmap

### Implemented

- React web renderer and Electron desktop shell.
- Agent, chat and team coordination runtime.
- MCP configuration and external integrations.
- Tasks, projects, activity and settings surfaces.
- Windows packaging configuration.

### In progress

- Ongoing desktop packaging and branding verification.
- Cross-platform behavior and automated Electron coverage.

### Planned

Only features explicitly added to verified project plans or issue tracking should be considered roadmap items.

## 17. Contributing

- Use focused branches and descriptive commits.
- Preserve existing UI conventions in `DESIGN.md`.
- Run targeted tests before full validation.
- Run `pnpm typecheck` and `pnpm lint` for code changes.
- Run the relevant Electron and browser tests for Electron or renderer changes.
- Include user-facing documentation changes in the same change.
- Do not commit credentials, local databases or generated release artifacts.

## 18. License and acknowledgements

The project is licensed under Apache-2.0. Preserve `LICENSE`, `NOTICE` and `third_party/` attribution when distributing or modifying the application.

For bundled third-party dependencies and legal notices, see `LICENSE`, `NOTICE` and Electron packaging entries in `electron-builder.yml`.

## 19. Project status

- Development status: active

