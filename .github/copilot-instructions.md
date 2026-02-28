# Copilot instructions for Kenium-Music

## Big picture architecture
- This is a Discord music bot built on `seyfert` + `aqualink`; startup is centralized in `index.ts`.
- `index.ts` wires process env, client services, Aqua node config, playback event handlers, presence rotation, graceful shutdown, and DB init/flush.
- Audio control UI is split across:
  - command handlers in `src/commands/**`
  - button interaction router in `src/events/interactionCreate.ts` (now-playing and playlist button actions)
- Persistent data uses the custom SQLite-backed `SimpleDB` (`src/utils/simpleDB.ts`) with typed accessors in `src/utils/db.ts`.

## Core data flow to preserve
- Slash command -> (optional middleware) -> command `run()` -> `ctx.client.aqua` player/queue mutation -> optional message/update.
- Button clicks for playback/playlist are handled in `src/events/interactionCreate.ts`, not per-command.
- Guild settings writes are often batched via `src/utils/db_helper.ts`; shutdown calls `flushDatabaseUpdates()` to avoid data loss.
- 24/7 mode settings are read on startup in `src/events/botReady.ts` and may trigger auto-rejoin logic.

## Developer workflows
- Install deps: `bun install` (repo also works with npm/pnpm).
- Run bot:
  - Bun: `bun startBun`
  - Node/tsx: `npm run startNode`
- DB migration helper: `bun run migrate-db` (script `scripts/migrate-json-to-sqlite.ts`).
- No formal test runner is configured; use focused scripts like `scripts/test-simpledb.ts` for local DB behavior checks.

## Project-specific conventions
- Commands are class-based with Seyfert decorators (`@Declare`, `@Options`, `@Middlewares`) and usually `export default class ... extends Command`.
- Ephemeral responses are common; use `flags: 64` (or existing composed flags seen in file context).
- Keep component/button IDs consistent with existing parsers:
  - `interactionCreate.ts` ignores IDs prefixed with `ignore_`.
  - Playlist controls encode action/name/user/page and are parsed by `_functions.parsePlaylistButtonId`.
- Reuse shared helpers/constants before adding new utilities:
  - `src/shared/constants.ts`, `src/shared/utils.ts`, `src/utils/i18n.ts`.
- Keep embed styling aligned with project branding (`EMBED_COLOR`/shared icon sets) rather than introducing new visual schemes.

## Database and settings patterns
- Use `src/utils/db.ts` collection helpers (`getPlaylistsCollection`, `getTracksCollection`, `getSettingsCollection`) instead of ad-hoc tables.
- Guild settings identity is `_id === guildId`; preserve this invariant (`src/utils/db_helper.ts`).
- For immediate consistency-sensitive writes (e.g., language/24-7 toggles), existing code uses `updateGuildSettingsSync`; for high-frequency changes prefer queued updates.

## i18n and language support
- Resolve language from guild settings via `getContextLanguage()` / `getContextTranslations()` (`src/utils/i18n.ts`).
- When adding user-facing strings, update language files under `src/languages/*.ts` (at minimum `en.ts`, and ideally all supported locales).

## Integration points and runtime assumptions
- Required env vars include bot token (`id`) and Lavalink/Aqualink node values (`NODE_HOST`, `NODE_PORT`, `NODE_PASSWORD`, etc.).
- `seyfert.config.ts` controls command/event/lang discovery under `src/`.
- `commands.json` is used as command upload cache (`client.uploadCommands({ cachePath: './commands.json' })`).

## Practical guidance for AI edits
- Prefer minimal, surgical changes in existing command/event files over introducing new abstraction layers.
- If adding playback controls, update both UI emitters (embeds/buttons) and interaction handlers.
- If changing shutdown/startup behavior, keep `initDatabase()` and `flushDatabaseUpdates()` semantics intact.
