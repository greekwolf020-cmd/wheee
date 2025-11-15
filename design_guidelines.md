# Procedural Dungeon Explorer - Design Guidelines

## Design Approach

**Selected Approach:** Hybrid System - Drawing from tactical game UI conventions (Into the Breach, Slay the Spire) with Material Design principles for information density and clear hierarchy.

**Core Principle:** Clarity and readability are paramount. Every UI element must communicate game state instantly without cluttering the tactical view.

## Layout System

**Grid Foundation:** 
- Game board: Center-dominant layout occupying 60-70% of viewport width
- Side panels: Fixed 300-350px sidebars for stats and information
- Mobile: Stack vertically - stats top, game board middle, actions bottom

**Spacing Scale:** Consistent use of Tailwind units: 2, 4, 8, 12, 16
- Tight spacing (2-4): Within cards, between related stats
- Medium spacing (8-12): Between UI sections, card padding
- Large spacing (16+): Major layout sections, viewport margins

## Typography

**Font Stack:**
- Primary: 'Inter' or 'DM Sans' (Google Fonts) - clean, readable sans-serif
- Monospace: 'Fira Mono' - for numbers, stats, coordinates

**Hierarchy:**
- Page Title/Game Over: text-4xl font-bold (36-40px)
- Section Headers: text-xl font-semibold (20px)
- Stats/Numbers: text-lg font-mono (18px)
- Body Text: text-base (16px)
- Labels: text-sm font-medium (14px)
- Metadata: text-xs (12px)

## Core Components

### Game Board Container
- Central focus with subtle border (border-2)
- Padding: p-4
- Grid display for tiles (CSS Grid, not Tailwind grid)
- Each tile: Fixed square dimensions (40-50px desktop, 30-35px mobile)
- Tile states: Empty, Wall, Player, Monster (Melee), Monster (Ranged)
- Icons from Heroicons for player/monsters

### Player Stats Panel (Left Sidebar)
- Fixed width container (w-80)
- Card-based design with p-6
- HP Display: Large text-3xl font-mono with progress bar underneath (h-3 rounded-full)
- Secondary stats: Room counter, turn counter, kills - each in text-lg
- Vertical stack with gap-4 between stat groups

### Monster Info Panel (Right Sidebar)
- Mirror layout of stats panel (w-80)
- Active monster details when hovering/selecting
- Monster type icon, HP, attack range, attack damage
- If no selection: "Hover over monster for details" placeholder
- List view when multiple monsters visible with compact cards (p-3, gap-2)

### Action Controls (Bottom Bar or Mobile Stack)
- Button group: "Move", "Attack", "Skip Turn", "New Game"
- Buttons: Consistent size (px-6 py-3 text-base font-semibold)
- Primary actions (Move/Attack): Larger prominence
- Border radius: rounded-lg throughout
- Disabled states when actions unavailable

### Room Progression Indicator
- Horizontal step progress bar at top
- Circles for each room (1-5) with connecting lines
- Current room: Highlighted with larger size
- Completed: Checkmark icon
- Remaining: Outline only
- Height: h-16 with flex justify-between

### Win/Lose Modal
- Overlay: Full-screen semi-transparent backdrop
- Modal card: Centered, max-w-md, p-8
- Large result text: text-5xl font-bold
- Stats summary: Rooms cleared, monsters defeated, turns taken
- CTA button: "Play Again" (px-8 py-4 text-lg)

### Map Legend
- Compact floating card (fixed position bottom-right)
- Small icons with labels: Player, Melee Monster, Ranged Monster, Wall
- Minimal padding: p-3, gap-1
- Can be toggled/hidden on mobile

## Interaction Patterns

**Tile Selection:**
- Click to select valid movement tiles
- Visual feedback with subtle border highlight (border-4)
- Invalid moves: No interaction, cursor-not-allowed

**Combat Flow:**
1. Select monster target (click)
2. Confirm attack button becomes active
3. Animation shows damage numbers (text overlay, fade out)
4. HP updates in real-time

**Turn Progression:**
- Clear "Your Turn" / "Enemy Turn" indicator at top center
- Turn counter increments visibly
- Auto-advance after player confirms action

## Responsive Behavior

**Desktop (lg+):** Three-column layout (stats | game | info)
**Tablet (md):** Two-column (game + collapsible side panel)
**Mobile (base):** Single column vertical stack:
- HP bar fixed top
- Game board scrollable center
- Action buttons fixed bottom

## Icons & Assets

**Icon Library:** Heroicons (CDN)
- Player: user-circle or hero icon
- Melee Monster: sword or shield icon
- Ranged Monster: arrow-up-circle or target
- HP: heart
- Attack: bolt
- Move: arrows-pointing-out

**No Custom SVG** - Use icon library exclusively

## Animation Strategy

**Minimal, Purposeful Motion:**
- Damage numbers: Fade up and out (1s duration)
- HP bar changes: Smooth width transition (300ms)
- Turn indicator: Subtle pulse on state change
- NO tile hover animations, keep performance smooth

## Layout Specifications

**Container Structure:**
- Outer wrapper: min-h-screen flex flex-col
- Main game area: flex-1 flex (desktop) or flex-col (mobile)
- Max width constraint: max-w-7xl mx-auto for ultra-wide screens
- Background: Full viewport with subtle texture or pattern (no image)

**No Hero Section:** This is a game application - jump straight into gameplay

This design prioritizes tactical clarity, instant information access, and smooth turn-based gameplay flow without visual distractions.