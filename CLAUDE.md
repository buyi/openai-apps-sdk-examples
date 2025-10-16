# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is an OpenAI Apps SDK Examples Gallery showcasing UI widget components and MCP (Model Context Protocol) servers. The repository demonstrates how to build rich, interactive UI widgets that can be embedded in ChatGPT through MCP servers. The key innovation is that MCP server responses include both structured data and HTML/JS/CSS bundles that ChatGPT renders as interactive widgets inline.

## Build and Development Commands

### Install dependencies
```bash
pnpm install
```

### Build all widget bundles
```bash
pnpm run build
```
This runs `build-all.mts`, which:
- Scans `src/` for all `index.{tsx,jsx}` files
- Bundles each widget (including CSS) using Vite
- Generates hashed filenames in `assets/` (e.g., `pizzaz-0038.js`, `pizzaz-0038.css`)
- Creates self-contained HTML files that include inlined CSS and JS

### Run development server
```bash
pnpm run dev
```
Starts Vite dev server on `http://localhost:4444` with hot reload. The dev server automatically creates endpoints for all widgets (e.g., `/pizzaz.html`, `/solar-system.html`).

### Serve static assets
```bash
pnpm run serve
```
Serves the built assets from `assets/` on port 4444 with CORS enabled. Useful for previewing builds without running MCP servers.

### Type checking
```bash
pnpm run tsc        # Check all TypeScript
pnpm run tsc:app    # Check app code only
pnpm run tsc:node   # Check Node code only
```

## MCP Server Commands

### Node MCP Server (Pizzaz)
```bash
cd pizzaz_server_node
pnpm start
```
Runs on port 8000 by default (or `PORT` env var). Exposes MCP endpoints:
- `GET http://localhost:8000/mcp` - SSE stream
- `POST http://localhost:8000/mcp/messages?sessionId=...` - Message endpoint

### Python MCP Servers

**Setup (one-time):**
```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r pizzaz_server_python/requirements.txt
pip install -r solar-system_server_python/requirements.txt
```

**Run Pizzaz Python server:**
```bash
source .venv/bin/activate
uvicorn pizzaz_server_python.main:app --port 8000
```

**Run Solar System Python server:**
```bash
source .venv/bin/activate
uvicorn solar-system_server_python.main:app --port 8000
```

**Expose local server for ChatGPT testing:**
```bash
ngrok http 8000
```
Then add `https://<custom_endpoint>.ngrok-free.app/mcp` as a connector in ChatGPT Settings > Connectors.

## Architecture

### Widget System

**Widgets** are standalone React components bundled into self-contained HTML files. Each widget:
1. Lives in `src/<widget-name>/index.{tsx,jsx}`
2. Is auto-discovered by the build system
3. Gets bundled with its CSS into `assets/<widget-name>-<hash>.{html,js,css}`
4. Must render into a root element with id `<widget-name>-root`

**Widget Build Process** (`build-all.mts`):
1. Finds all `src/**/index.{tsx,jsx}` entry points
2. For each entry, collects:
   - Global CSS (`src/index.css` for Tailwind)
   - Per-entry CSS (all CSS files in widget directory)
3. Bundles everything into a single JS file (no code splitting)
4. Generates hash from `package.json` version (e.g., `0038`)
5. Creates HTML shell with inlined `<style>` and `<script type="module">`

**Current widgets:**
- `pizzaz` - Interactive map widget with Mapbox
- `pizzaz-carousel` - Carousel component
- `pizzaz-list` - List view
- `pizzaz-albums` - Album gallery
- `pizzaz-video` - Video player
- `solar-system` - 3D solar system viewer (Three.js)
- `todo` - Todo list demo

### MCP Server Architecture

MCP servers expose **tools** (functions ChatGPT can call) that return **widgets** (UI to display). The flow:

1. **List tools** - Server advertises available tools with JSON Schema + metadata
2. **Call tool** - ChatGPT calls tool with arguments
3. **Return widget** - Server returns:
   - Plain text response (for text display)
   - `structuredContent` (parsed data for the model)
   - `_meta["openai.com/widget"]` (embedded HTML resource)
   - `_meta["openai/outputTemplate"]` (widget URI reference)

**Key MCP concepts:**
- **Resources**: HTML bundles served via `ui://widget/<name>.html` URIs
- **Resource templates**: URI templates for dynamic resources
- **Tools**: Functions with input schemas that return content + metadata
- **Metadata fields**:
  - `openai/outputTemplate` - Widget URI to render
  - `openai/toolInvocation/invoking` - Loading message
  - `openai/toolInvocation/invoked` - Success message
  - `openai/widgetAccessible` - Widget is accessible
  - `openai/resultCanProduceWidget` - Result can produce widget
  - `annotations.readOnlyHint` - Tool is read-only

**Transport**: Both Node and Python servers use HTTP/SSE (Server-Sent Events) transport. The MCP protocol is transport-agnostic.

### Node MCP Implementation

Located in `pizzaz_server_node/src/server.ts`:
- Uses official `@modelcontextprotocol/sdk` TypeScript SDK
- Implements request handlers for:
  - `ListTools` → Returns array of tools
  - `CallTool` → Validates input with Zod, returns widget
  - `ListResources` → Returns available widget resources
  - `ReadResource` → Returns HTML content for widget
  - `ListResourceTemplates` → Returns resource templates
- Uses `SSEServerTransport` for SSE connections
- Manual session management via `Map<string, SessionRecord>`

### Python MCP Implementation

Located in `pizzaz_server_python/main.py`:
- Uses `mcp.server.fastmcp.FastMCP` wrapper
- Decorators auto-register handlers: `@mcp._mcp_server.list_tools()`
- Input validation via Pydantic models
- Returns `types.ServerResult` with `CallToolResult`/`ReadResourceResult`
- Uses `mcp.streamable_http_app()` for FastAPI/Uvicorn integration
- CORS middleware added for local development

## Adding New Widgets

1. **Create widget directory**: `src/<widget-name>/`
2. **Create entry point**: `src/<widget-name>/index.tsx` or `index.jsx`
3. **Export component**: Must render into `<div id="<widget-name>-root"></div>`
4. **Add to build**: Edit `build-all.mts` targets array (line 17) to include widget name
5. **Rebuild**: Run `pnpm run build`
6. **Update MCP server**: Add widget metadata to `widgets` array in Node/Python server
7. **Test**: Start MCP server, add to ChatGPT, invoke tool

**Widget requirements:**
- Must export default component or named `App` export
- Must render into root element with id `<widget-name>-root`
- Can use shared utilities from `src/` (e.g., `use-openai-global.ts`, `use-widget-props.ts`)
- Can import global CSS via `src/index.css` (Tailwind)

## Shared Widget Utilities

Located in `src/`:
- `use-openai-global.ts` - Access OpenAI runtime globals
- `use-widget-props.ts` - Parse widget props from parent frame
- `use-widget-state.ts` - Manage widget state
- `use-display-mode.ts` - Detect display mode (light/dark/compact)
- `use-max-height.ts` - Handle responsive height constraints
- `types.ts` - Shared TypeScript types

## TypeScript Configuration

- `tsconfig.json` - Root config (references app and node configs)
- `tsconfig.app.json` - App code (React, widgets)
- `tsconfig.node.json` - Node scripts (Vite config, build scripts)
- `pizzaz_server_node/tsconfig.json` - MCP server

## Dependencies

**Frontend:**
- React 19 + React Router
- Vite 7 (build tool)
- Tailwind CSS 4
- Three.js + React Three Fiber (3D)
- Mapbox GL (maps)
- Framer Motion (animations)

**MCP Servers:**
- Node: `@modelcontextprotocol/sdk`, `zod`
- Python: `mcp[fastapi]`, `fastapi`, `uvicorn`

## Testing in ChatGPT

1. Enable [developer mode](https://platform.openai.com/docs/guides/developer-mode)
2. Build widgets: `pnpm run build`
3. Start MCP server (Node or Python)
4. Expose via ngrok: `ngrok http 8000`
5. Add connector in ChatGPT Settings > Connectors with URL: `https://<custom_endpoint>.ngrok-free.app/mcp`
6. Select connector in chat via "More" options
7. Invoke tool (e.g., "Show me the best pizzas in town")

## Important Notes

- **Hash updates**: Widget hashes are derived from `package.json` version. Bump version and rebuild to update asset URLs.
- **No code splitting**: Widgets use `inlineDynamicImports: true` to produce single JS files.
- **MIME type**: Widget HTML uses `text/html+skybridge` MIME type.
- **CORS required**: Both dev server and static serve enable CORS for local development.
- **Session isolation**: Each MCP SSE connection creates isolated server instance.
- **Widget accessibility**: All widgets set `openai/widgetAccessible: true` in metadata.
