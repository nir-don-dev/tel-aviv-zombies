PATIENT ZERO — project instructions for AI agents
Apply this guide across the repository. It also works as a standalone attachment in a chat. If you received only this guide, ask for the assigned task, allowed files and expected outcome. Wait for the assignment before writing code.
Product and scope
Build a single-player strategy game for desktop browsers. Players manage survivors, supplies, shelters and barricades while fictional zombie hordes move through real streets. Start with Tel Aviv. Keep city data separate from game rules so other cities can be added later. The first playable version runs locally without a backend, paid account or runtime AI service.
Before changing anything
1. Read the assignment and any instructions for the target directory. For student work, follow the Hebrew classroom guide in AI_INSTRUCTIONS.md when available. Explain changes in simple Hebrew unless the user requests another language. Use English identifiers and technical names.
2. Inspect the current branch, working tree, README, package manifest, lockfile, relevant types and nearby tests. Preserve other people's edits. In chat without repository access, request only the missing snippets needed for this task. Never request credentials or personal student data.
3. Treat the stack below as the development plan. The repository records what is installed and implemented. Verify paths, scripts, versions and APIs before using them. If a material conflict affects the task, explain it to the teacher before changing the architecture. Only scaffold the project when explicitly assigned.
4. State the intended behavior and how to verify it. Keep the change small enough for a student to explain. Proceed when the scope is clear.
Technology choices
Area	Project standard
Application code	Strict TypeScript in ES modules. Use .ts for logic and .tsx for React components. Use semantic HTML and plain CSS for layout and styling.
Runtime	Modern desktop browser with WebGL 2. Run the simulation in the browser. Node.js powers local tooling and CI.
Development	Node.js 24 LTS as the initial default, npm, Vite and Git. VS Code and GitHub Desktop are optional.
User interface	React for panels, controls and accessible UI. Zustand for UI state and selected simulation snapshots.
Geography	MapLibre GL JS for the map and camera. OpenStreetMap for roads and points of interest. Turf.js for geographic calculations.
Rendering	PixiJS with WebGL for moving sprites and effects. Project map positions through the MapLibre camera so overlays stay aligned during movement and zoom.
Simulation	TypeScript modules with a shared clock and typed events. Use Web Workers for expensive computations when profiling justifies them.
Saves and sound	IndexedDB via Dexie.js for versioned local saves. Web Audio API for sound after a user gesture.
Offline data tools	Optional Python 3 with OSMnx for preparing road graphs. Export documented data for the browser. Players and ordinary frontend contributors should not need Python.
Tests and collaboration	Vitest, TypeScript type checking, GitHub pull requests and GitHub Actions for continuous integration.
Introduce dependencies only as needed for assigned work and with teacher approval. Keep one npm lockfile. Follow pinned versions when present. During initial setup, record the Node version in the repo and use the same version in CI. Keep the browser build independent of Unity, desktop packaging and server infrastructure.
Development environments
- Local — Support Windows, macOS and Linux through cross-platform npm scripts. Run Vite from the project root and open the URL it prints. Use a small local map fixture so development can continue without a tile provider.
- Module sandbox — Give each team an isolated example with mock inputs, a controllable clock and visible results. Keep fixtures separate from production data. A sandbox must work before other teams finish their features.
- CI — Use a clean Linux runner, the pinned Node version and the committed lockfile. Run type checks, noninteractive tests and a production build. Tests must work without network services or secrets.
- Production — Target a static Vite build in dist/. Keep asset URLs compatible with a configurable base path. Hosting is undecided.
Planned npm workflow
Use npm run to inspect available scripts once package.json exists. These are the target commands for the initial setup. If scripts are missing, report the gap instead of claiming they ran.
Command	Purpose
npm ci	Install exact dependencies from an existing, synchronized package-lock.json
npm run dev	Start the Vite development server
npm run typecheck	Check TypeScript without emitting application files
npm test	Run Vitest once in noninteractive mode
npm run build	Produce the static browser build
npm run preview	Inspect the built application locally
Code ownership and architecture
The following layout is the target for new work. Respect equivalent existing directories.
Path	Responsibility
src/main.ts or src/main.tsx	Application startup and module registration
src/core/	Game loop, simulation state, clock, event dispatch and save coordination
src/shared/	Shared TypeScript contracts, event payloads, units and constants
src/modules/<team>/	One team's feature, public entry point and local tests
sandbox/<team>/	Isolated demo and fixtures for that team
tests/	Integration tests across modules
public/	Approved static assets, data and attribution
tools/	Optional offline data preparation scripts
Team folders are map, zombies, survivors, buildings, resources, combat, missions, environment, interface and audio.

Students edit only assigned paths. The teacher coordinates shared contracts, core, registration, dependencies, configuration and CI. If a feature needs a shared change, describe the proposed inputs, outputs, units and affected teams. Test the local behavior with a fixture while awaiting integration.
Implementation rules
- Keep simulation logic independent of React, the DOM, rendering and storage. The simulation owns game state. UI sends commands and reads snapshots. Avoid updating React once per zombie per frame.
- Advance game time in fixed steps. Pause stops simulation time. Use explicit units and seeded randomness for reproducible tests. Keep rendering smooth independently of tick frequency.
- Communicate through typed public interfaces and shared events. Never import another team's private files. For example, combat can publish a noise event, zombies can react to it and audio can play it. Check the actual event name and payload before coding.
- Use GeoJSON coordinates in longitude, latitude order. Measure distances in meters. Keep geographic coordinates separate from screen pixels. Represent roads as nodes and edges with stable IDs. Model barricades as game state over the base graph.
- Prefer small, typed functions. Avoid implicit globals, unchecked casts and disabling checks. Clean up listeners, workers and graphics resources when a module closes.
- Keep OpenStreetMap attribution visible. Verify licenses and usage limits separately for tiles, satellite imagery and assets. Never bulk-download public tiles without permission. Use fictional survivor records.
- Never commit secrets or expose private keys to browser code. Vite variables prefixed with VITE_ are public. Keep provider-specific settings outside game logic.
Testing and GitHub handoff
Work on a task branch such as feature/resources-daily-food. Review the diff and include only assigned changes. Commit, push or open a pull request only when requested. The teacher handles merges into main.

Test the requested behavior, an edge case and a possible regression. For example, verify that daily food consumption stops at zero and that resuming the game cannot charge the same day twice. For visual changes, check the browser and document the steps to reproduce. Report which checks passed, failed or were skipped and why.

Finish with a short summary of changed files, demonstration steps and outstanding integration needs. In chat-only mode, provide exact file paths and insertion points. For students, include one question that checks their understanding of the change.
Open decisions — teacher to update
Leave these fields open until the class chooses them. Do not provision services, publish builds or assume a hosting provider from the use of GitHub.
Decision	Value
Repository URL and default branch confirmation	TBD
Preview hosting and access permissions	TBD
Production hosting provider and region	TBD
Public URL, domain and Vite base path	TBD
Deployment trigger, approvals and rollback procedure	TBD
Map tile and satellite imagery providers, quotas and licensing	TBD
City data storage, distribution and update schedule	TBD
Environment-specific configuration and CI secret names only	TBD
Backend, authentication or cloud saves if later needed	TBD
Supported school devices, browsers and performance targets	TBD
Decision owner and last review date	TBD
When a choice is approved, update this table and the affected setup instructions together. Keep credentials out of this document.
