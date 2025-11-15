# Dungeon Explorer - Procedural Tactical Combat Game

## Overview

Dungeon Explorer is a turn-based tactical roguelike game built as a full-stack web application. Players navigate through procedurally generated dungeons, fighting monsters in tactical combat. The game features two playable classes (Mage and Warrior) with distinct combat styles, room-based progression, and strategic decision-making around movement, attacks, and healing.

The application is a single-page React application with an Express backend that handles game state management and turn resolution. Game logic is server-authoritative to prevent cheating, with the client serving as a presentation layer.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: React 18 with TypeScript, using Vite as the build tool and development server.

**UI Component Library**: shadcn/ui (Radix UI primitives) with Tailwind CSS for styling. The design follows a hybrid approach drawing from tactical game conventions (Into the Breach, Slay the Spire) with Material Design principles for information density. Typography uses DM Sans for UI text and Fira Mono for numbers/stats.

**State Management**: TanStack Query (React Query) for server state management. No global client-side state manager is used - game state is fetched from the server and mutations trigger refetches. Local component state (useState) manages UI interactions like selected tiles and monsters.

**Routing**: Wouter for lightweight client-side routing (though currently only serves a single game route and 404 page).

**Layout Strategy**: Grid-based layout with center-dominant game board (60-70% viewport width), fixed-width sidebars (300-350px) for stats and information. Mobile uses vertical stacking (stats top, board middle, actions bottom).

**Key Design Decisions**:
- Server-driven game state eliminates need for complex client-side game logic
- Optimistic UI updates are avoided - all actions wait for server confirmation to maintain game integrity
- Component composition separates concerns: board rendering, stats display, action controls, and monster info are isolated components

### Backend Architecture

**Framework**: Express.js with TypeScript running on Node.js.

**Game Engine**: Custom procedural generation system (`GameEngine` class) that creates randomized dungeon rooms with varying dimensions (8-10 tiles wide/tall), monster spawns, and obstacle placement. Turn resolution handles player actions (move, attack, heal, skip) and AI monster responses.

**API Design**: RESTful endpoints with JSON request/response:
- `GET /api/game` - Retrieve current game state
- `POST /api/game/new` - Start new game with selected class
- `POST /api/game/action` - Submit player action and resolve turn

**State Persistence**: In-memory storage via `MemStorage` class. Game state is volatile and lost on server restart. The architecture is designed to easily swap in database persistence through the `IStorage` interface.

**Validation**: Zod schemas validate all incoming requests and define type-safe contracts between client and server (shared schema definitions in `/shared/schema.ts`).

**Key Design Decisions**:
- Server-authoritative game logic prevents client-side manipulation
- Stateful server design (vs stateless) simplifies turn-based game mechanics
- Memory storage chosen for simplicity but interface allows database migration
- All game calculations (damage, pathfinding, AI decisions) happen server-side

### Data Models

**Core Entities** (defined in `shared/schema.ts`):

- **GameState**: Root game object containing rooms array, current room index, player stats, turn count, game status, and monsters defeated counter
- **Room**: Contains 2D tile grid, monster list, cleared status, and unique ID
- **Player**: HP, max HP, position, damage, class (mage/warrior), attack range, armor, heals remaining
- **Monster**: Type (melee/ranged), HP, position, attack range, damage, unique ID
- **Tile**: Type (empty, wall, player, monster, heal_potion), position, walkable flag

**Game Flow**:
1. Player selects class (Mage: 4-tile range, Warrior: 1-tile melee)
2. Server generates dungeon with 1-5 rooms
3. Turn-based combat: player action → server validates → monsters respond → update state
4. Room progression when all monsters defeated
5. Game ends on player death or final room cleared

### External Dependencies

**Database**: PostgreSQL via Neon serverless driver. Drizzle ORM configured but schema not yet defined - currently using in-memory storage. The drizzle.config.ts is set up for future migration.

**UI Components**: Radix UI primitives (@radix-ui/*) provide accessible, unstyled components. Custom styling applied via Tailwind CSS with shadcn/ui configuration.

**Development Tools**:
- Replit integration plugins (cartographer, dev-banner, runtime-error-modal)
- Vite for HMR and fast development builds
- esbuild for production server bundling

**Fonts**: Google Fonts (DM Sans, Fira Mono) loaded via CDN in index.html.

**Session Management**: connect-pg-simple for potential session storage (imported but not actively used given in-memory game state).

**Notable Architectural Choice**: The application is configured for PostgreSQL but doesn't currently use it. Game state lives in memory. This creates a development simplicity vs. production readiness tradeoff - the interface exists to migrate to persistent storage when needed.