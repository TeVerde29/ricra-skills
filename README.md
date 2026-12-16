# ricra-skills

Colección modular de **skills en español** para agentes de código e inteligencia artificial (OpenCode, Claude Code, Cursor, Windsurf, Antigravity, GitHub Copilot y compatibles) junto con configuración de servidores **MCP** (Model Context Protocol).

---

## Índice

- [Resumen del Proyecto](#resumen-del-proyecto)
- [Compatibilidad con Agentes](#compatibilidad-con-agentes)
- [Catálogo de Skills (13)](#catálogo-de-skills-13)
  - [Diseño Visual y UI/UX](#diseño-visual-y-uiux)
  - [Flujo Git y Despliegue](#flujo-git-y-despliegue)
  - [Auditoría, Documentación e Ingeniería Inversa](#auditoría-documentación-e-ingeniería-inversa)
  - [Gestión del Conocimiento y Obsidian ATLAS](#gestión-del-conocimiento-y-obsidian-atlas)
  - [Herramientas de Ecosistema y Productividad](#herramientas-de-ecosistema-y-productividad)
- [Arquitectura y Funcionamiento](#arquitectura-y-funcionamiento)
- [Estructura del Repositorio](#estructura-del-repositorio)
- [Servidores MCP (`opencode.json`)](#servidores-mcp-opencodejson)
- [Instalación y Configuración](#instalación-y-configuración)
  - [1. Instalación Global de Skills (Recomendada)](#1-instalación-global-de-skills-recomendada)
  - [2. Instalación por Proyecto](#2-instalación-por-proyecto)
  - [3. Configuración de Servidores MCP](#3-configuración-de-servidores-mcp)
- [Seguridad y Auditoría de Secretos](#seguridad-y-auditoría-de-secretos)
- [Licencia](#licencia)

---

## Resumen del Proyecto

**ricra-skills** reúne directivas operativas, patrones de arquitectura, listas de verificación y bases de conocimiento empaquetadas bajo el estándar de **Agent Skills** (`SKILL.md` con metadatos YAML).

A diferencia de los prompts genéricos, cada skill:
1. Se activa únicamente cuando la tarea coincide con su dominio (por contexto o invocación directa con `/nombre-skill`).
2. Proporciona instrucciones deterministas paso a paso, árboles de decisión y referencias técnicas detalladas sin sobrecargar innecesariamente el contexto base del modelo.
3. Está completamente redactada en **español técnico**, con terminología precisa de la industria.

---

## Compatibilidad con Agentes

Las skills de este repositorio son compatibles con cualquier entorno o agente que reconozca el formato `SKILL.md` o cargue carpetas de instrucciones:

| Herramienta / Agente | Soporte de Skills | Soporte MCP |
|---|---|---|
| **OpenCode** | Nativo (`~/.agents/skills` o `.agents/skills`) | Nativo (`opencode.json` en `~/.config/opencode/`) |
| **Claude Code / Desktop** | Nativo (`~/.agents/skills` o prompts de sistema) | Nativo (`claude_desktop_config.json`) |
| **Antigravity / Gemini CLI** | Nativo (`~/.agents/skills`) | Nativo vía configuración de plugins/MCP |
| **Cursor / Windsurf** | Vía carpetas de reglas/skills de usuario (`.cursorrules` / `.agents`) | Nativo (MCP integrado en configuración) |
| **Roo Code / Cline** | Compatible (prompts y carpetas de configuración) | Nativo (Settings MCP) |
| **GitHub Copilot CLI** | Compatible vía referencias en `.github/copilot-instructions.md` | En evolución |

---

## Catálogo de Skills (13)

### Diseño Visual y UI/UX

| Skill | Descripción y Casos de Uso |
|---|---|
| [`design-ricra`](skills/design-ricra/SKILL.md) | Sistema de diseño Tea Green: tipografía, paleta, temas claro/oscuro, tokens CSS y contraste. |
| [`frontend-design`](skills/frontend-design/SKILL.md) | Guía de diseño visual de Anthropic para crear interfaces distintivas e intencionales evitando estética genérica. |
| [`impeccable`](skills/impeccable/SKILL.md) | Suite integral de diseño y refinamiento UI/UX (23 subcomandos: `init`, `shape`, `critique`, `audit`, `polish`, `bolder`, `quieter`, `typeset`, `animate`, etc.). |

### Flujo Git y Despliegue

| Skill | Descripción y Casos de Uso |
|---|---|
| [`despliegue-seguro`](skills/despliegue-seguro/SKILL.md) | Protocolo de despliegue amplio: preparación de hooks pre-commit, barreras git, validaciones automáticas y commits estructurados. |
| [`commit-rapido`](skills/commit-rapido/SKILL.md) | Commits ágiles del día a día: mensajes concisos en español con validación mínima de seguridad. |

### Auditoría, Documentación e Ingeniería Inversa

| Skill | Descripción y Casos de Uso |
|---|---|
| [`auditoria-codigo`](skills/auditoria-codigo/SKILL.md) | Auditoría estática de código de solo lectura: detección de código espagueti, deuda técnica y reporte detallado con `archivo:línea`. |
| [`generador-readme`](skills/generador-readme/SKILL.md) | Generador completo y fáctico de archivos `README.md` basado en la inspección real del repositorio. |
| [`reverse-engineer-anything`](skills/reverse-engineer-anything/SKILL.md) | Ingeniería inversa con REA para binarios nativos, apps Electron/JavaScript, ensamblados gestionados, firmware y comportamiento en tiempo de ejecución. |

### Gestión del Conocimiento y Obsidian ATLAS

| Skill | Descripción y Casos de Uso |
|---|---|
| [`obsidian-proyecto`](skills/obsidian-proyecto/SKILL.md) | Análisis y generación de arquitectura de proyectos en Obsidian según el sistema ATLAS (dimensionamiento, carpetas núcleo, módulos, propiedades específicas por disciplina y plan de arranque). |
| [`obsidian-plantillas`](skills/obsidian-plantillas/SKILL.md) | Catálogo de piezas listas para copiar en Obsidian: plantillas de notas, bloques YAML, bases de datos (.base) y dashboards de proyecto. |
| [`obsidian-mantenimiento`](skills/obsidian-mantenimiento/SKILL.md) | Mantenimiento operativo de vaults ATLAS: revisiones periódicas (diaria, semanal, mensual), procesamiento ordenado del Inbox, control de tareas/bloqueos y protocolos de cierre/auditoría. |

### Herramientas de Ecosistema y Productividad

| Skill | Descripción y Casos de Uso |
|---|---|
| [`convertir-documentos-markdown`](skills/convertir-documentos-markdown/SKILL.md) | Conversión de documentos Word (.docx), PowerPoint (.pptx), Excel (.xlsx), PDF, OpenDocument, EPUB y CSV a Markdown. |
| [`buscar-habilidades`](skills/buscar-habilidades/SKILL.md) | Descubrimiento e instalación de skills disponibles en el ecosistema abierto de agentes. |

---

## Arquitectura y Funcionamiento

Cada skill opera como un módulo autocontenido que el agente activa bajo demanda:

```mermaid
flowchart TD
    A[Petición del Usuario] --> B{Detección de Contexto o Comando /skill}
    B -->|Coincidencia| C[Carga de SKILL.md y referencias]
    B -->|Sin coincidencia| D[Comportamiento base del Agente]
    C --> E[Ejecución guiada de la Skill]
    E --> F{¿Requiere integración externa?}
    F -->|Sí| G[Servidor MCP: Playwright / DevTools / BD]
    F -->|No| H[Edición de código y ejecución de pruebas]
    G --> H
    H --> I[Verificación final con evidencias]
    I --> J[Respuesta al Usuario]
```

---

## Estructura del Repositorio

```text
ricra-skills/
├── .gitignore                     # Filtros para cachés, dependencias y credenciales locales
├── README.md                      # Documentación central del proyecto
├── opencode.json                  # Manifiesto de 5 servidores MCP para agentes
└── skills/                            # 13 skills modulares
    ├── obsidian-mantenimiento/           # Mantenimiento, revisiones y auditorías de vault Obsidian (+ references/)
    ├── obsidian-plantillas/              # Plantillas, propiedades YAML y Bases para Obsidian ATLAS (+ references/)
    ├── obsidian-proyecto/                # Arquitectura y diseño de proyectos ATLAS en Obsidian (+ references/)
    ├── auditoria-codigo/              # Auditoría estática y detección de malas prácticas
    ├── buscar-habilidades/            # Descubridor e instalador de skills vía CLI
    ├── commit-rapido/                 # Mensajes de commit concisos en español
    ├── convertir-documentos-markdown/ # Conversor multiformato a Markdown
    ├── design-ricra/                  # Tokens y sistema de diseño Tea Green
    ├── despliegue-seguro/             # Flujo de verificación previa y despliegue
    ├── frontend-design/               # Dirección de diseño visual de Anthropic
    ├── generador-readme/              # Generador fáctico de documentación README
    ├── impeccable/                    # Suite de diseño UI/UX, auditoría y pulido (+ reference/, scripts/, agents/)
    └── reverse-engineer-anything/     # Flujo de ingeniería inversa con REA (+ references/)
```

---

## Servidores MCP (`opencode.json`)

El archivo [`opencode.json`](opencode.json) declara 5 servidores que extienden las capacidades del agente sin requerir claves de API privadas:

| Servidor | Tipo | Comando / URL | Utilidad |
|---|---|---|---|
| `brave-devtools` | Local | `npx -y brave-mcp@latest` | Inspección y automatización en Brave Browser. |
| `context7` | Remoto | `https://mcp.context7.com/mcp` | Documentación técnica y contexto de librerías actualizado. |
| `playwright` | Local | `npx -y @playwright/mcp@latest` | Navegación autónoma, pruebas E2E e interacción con DOM. |
| `dbhub` | Local | `npx -y @bytebase/dbhub@latest --transport stdio --demo` | Exploración de esquemas y consultas en bases de datos. |
| `chrome-devtools` | Local | `npx -y chrome-devtools-mcp@latest` | Diagnóstico de consola, accesibilidad, rendimiento y red en Chrome. |

---

## Instalación y Configuración

### 1. Instalación Global de Skills (Recomendada)

Permite que cualquier agente o CLI en tu equipo disponga de todas las skills:

```bash
# 1. Clonar el repositorio
git clone https://github.com/TeVerde29/ricra-skills.git

# 2. Copiar las skills al directorio global de agentes
# En Linux / macOS:
mkdir -p ~/.agents/skills
cp -r ricra-skills/skills/* ~/.agents/skills/

# En Windows (PowerShell):
New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills"
Copy-Item -Recurse -Force "ricra-skills\skills\*" "$HOME\.agents\skills\"
```

*(Si solo deseas algunas skills concretas, copia únicamente las carpetas deseadas, por ejemplo `auditoria-codigo`, `design-ricra` o `generador-readme`).*

### 2. Instalación por Proyecto

Si deseas incluir las skills únicamente en un proyecto específico para que todo el equipo las comparta:

```bash
# Dentro de la raíz de tu proyecto
mkdir -p .agents/skills
cp -r /ruta/a/ricra-skills/skills/auditoria-codigo .agents/skills/
cp -r /ruta/a/ricra-skills/skills/generador-readme .agents/skills/
```

### 3. Configuración de Servidores MCP

#### Para OpenCode
Copia el manifiesto a tu configuración de usuario:

```bash
# Linux / macOS:
cp ricra-skills/opencode.json ~/.config/opencode/opencode.json

# Windows (PowerShell):
Copy-Item "ricra-skills\opencode.json" "$HOME\.config\opencode\opencode.json"
```

#### Para Claude Desktop / Cursor / Antigravity
Puedes trasladar los servidores declarados en `opencode.json` al archivo de configuración correspondiente (por ejemplo en Claude Desktop: `%APPDATA%\Claude\claude_desktop_config.json` en Windows o `~/Library/Application Support/Claude/claude_desktop_config.json` en macOS) mapeando las entradas bajo la clave `"mcpServers"`.

#### Para `reverse-engineer-anything` (MCP de REA)
La skill [`reverse-engineer-anything`](skills/reverse-engineer-anything/SKILL.md) proporciona las instrucciones de flujo de trabajo para **REA (Reverse Engineer Anything)**, pero requiere registrar su servidor MCP (`rea-agents`) en tu agente:

```bash
npx rea-agents setup
```

---

## Seguridad y Auditoría de Secretos

El repositorio no almacena credenciales, tokens ni variables de entorno. Puedes auditar el código localmente antes de desplegar o sincronizar:

```powershell
# Búsqueda estricta de patrones de secretos en el repositorio
Select-String -Recurse -Path skills,opencode.json -Pattern 'sk-[A-Za-z0-9]|ghp_|xoxb|AKIA|password\s*[:=]\s*[''"][^''"]+[''"]' | Select-Object Path,LineNumber,Line
```

El resultado debe ser estrictamente cero coincidencias reales (las únicas apariciones son nombres de variables de ejemplo en guías teóricas).

---

## Licencia

Distribuido bajo la licencia **MIT** a nombre de **R I C R A**. Consulta el archivo [`LICENSE`](LICENSE) para más detalles.

*(Nota: las skills de terceros incluidas en `skills/` —como `frontend-design`, `impeccable` y `reverse-engineer-anything`— conservan sus respectivas licencias originales cuando corresponda).*
