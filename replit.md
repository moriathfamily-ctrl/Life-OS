# Life OS

Life OS is a Portuguese-language personal life management Next.js 16 + React 19 + Tailwind v4 app with a soft pastel design and 5 themes (light/dark variants).

## Architecture

- **Framework**: Next.js 16.2.4 (App Router, Turbopack), React 19
- **Styling**: Tailwind v4 with `@theme inline` design tokens in `app/globals.css`
- **UI primitives**: shadcn-style in `components/ui/*`, plus custom `GlassCard` glassmorphism components
- **Icons**: lucide-react
- **Drag & drop**: @dnd-kit
- **State / persistence**: Dual-layer — React Context + `localStorage` (optimistic, instant) + **Replit PostgreSQL** (persistent, cross-device). DB synced via Next.js API Routes with debounced writes.
- **Real-time**: Server-Sent Events (SSE) via `/api/sync` — polls `sync_events` table every 3s, pushes diffs to all open tabs.
- **Intelligence**: `/api/suggestions` generates context-aware suggestions from DB patterns (time of day, habit completion, urgent tasks, active reading).
- **Database**: `pg` npm package. Tables: `users`, `tasks`, `habits`, `events`, `studies`, `writing`, `reading`, `pet_state`, `sync_events`.

## Layout

The shell (sidebar, topbar, floating pet, quick actions) is provided by `components/app-layout.tsx` and wrapped by `LifeOSThemeProvider` and `StoreProvider` in `app/layout.tsx`.

Routes:
- `/` — Hub (dashboard with draggable widgets that read live store data)
- `/tarefas` — Task management (categories+subcategories, priority, status, subtasks, progress, deadlines, list+board views)
- `/habitos` — Habit tracking with garden visualization (plants grow with streak), heatmap, pet mood
- `/agenda` — Planner with day/week/month, drag-drop on the day view, smart suggestions, auto-pulled events from tasks/habits/study
- `/estudos` — Study system with 3 tracks (Faculdade/Escola, Idiomas, Outros), subjects, sessions, time tracking, absences, AI helper, language module (R/W/L/S)
- `/escrita` — Writing system with projects (genre, chapters, word count, goals, character cards, mind map, structure templates, references to Obsidian/Reedsy/Google Docs)
- `/leitura` — Reading library: livros, ebooks, audiolivros, mangas, manhwas, manhuas, novels, fanfics, artigos, HQs. Customizable progress modes (paginas/porcentagem/capitulos/volumes/episodios/tempo/palavras/localizacao). Reading sessions log, journal notes (nota/citacao/reflexao/highlight/duvida), 0-10 ratings, reviews, virtual shelves, series sequel/prequel linking, yearly reading goal, cover upload (URL or file→dataURL).
- `/midia` — Media tracker: filmes, series, animes, doramas, novelas, documentarios, curtas, realities, animacoes, minisseries. Episodic types use full season/episode manager (toggle per ep, mark all season, add ep on demand); movies use minute-based progress. Platform tagging (Netflix/Disney/etc), franchise grouping with prequel/sequel links, journal notes with T/E refs, ratings, reviews, custom watch lists.

## Data store (`lib/store.tsx`)

- `StoreProvider` wraps the entire app inside the theme provider.
- Hooks: `useStore()` returns all collections + setters (tasks, categories, habits, events, subjects, sessions, notebooks, projects, writingLogs, readings, medias, shelves, readingGoals, prefs).
- All collections are persisted to `localStorage` under keys prefixed with `lifeos:`.
- Hydration runs in a single `useEffect` after mount and flips a `readyRef` so SSR matches client.
- Helpers: `uid()`, `todayISO()`, `computeStreak()`, `longestStreak()`, `todayCompletionRatio()`.
- Seed data is provided so the app feels alive on first load (sample tasks, habits with 60 days of history, events, study subjects, sessions, one writing project).

- `/pet` — Casinha (pet's home): full pet care hub with stats, interactions, customization, and stats pages

## Virtual Pet System

The pet system is composed of three layers:

### State (`lib/pet-store.tsx`)
`PetProvider` wraps the app (inside StoreProvider). `usePet()` returns:
- `pet` state: name, species, coatColor, eyeColor, level, xp, hunger, happiness, energy, mood, accessories, createdAt
- Actions: `feed()`, `play()`, `petAction()`, `bath()`, `updateFromActivity()`, `updatePet()`
- Mood computed automatically from stats: happy/neutral/sad/tired
- Persisted to `localStorage` under `lifeos:pet`

### Chibi SVG Art (`components/chibi-pet-svg.tsx`)
`ChibiPetSVG` renders an animated SVG chibi character:
- Species: cat, bunny, dog, bird — each with unique SVG design
- Mood-responsive faces: happy/neutral/sad/tired eye + mouth variants
- CSS keyframe animations: breathing, tail wag, bounce, walk, fly, wing flap, sparkle
- Props: species, mood, coatColor, eyeColor, size, animating, action (idle/walk/play/excited/sleep/rollover)

### Floating Pet (`components/floating-pet.tsx`)
- Hidden on `/pet` page (shown in Casinha instead)
- Free-roaming via `requestAnimationFrame` physics with velocity and wall bouncing
- Stays in lower 45% of screen, full width
- Changes action randomly: idle pause → walk → play bursts
- Flips horizontally based on direction
- Emotion bubbles with mood + page-specific messages (8-14s intervals)
- Environment glow based on current page (garden green, library amber, etc.)
- Environment label badge when navigating between pages
- Click → shows chat dialog

### Chat Dialog (`components/pet-chat-dialog.tsx`)
- Slide-up chat UI, keyword-based personality responses
- Simulated AI responses with typing indicator delay
- Context-aware (page, habit completion, mood)
- Personality: playful, warm, motivating Japanese emoticons

### Casinha Page (`app/pet/page.tsx`)
Three tabs: Casinha (home), Personalizar (customize), Status (stats)
- Home: cozy room background, large pet render, action buttons (feed/play/pet/bath), XP progress
- Customize: species selector, coat color, eye color, accessories (toggle-based)
- Stats: XP levels, connected activity metrics (habits → happiness, tasks → XP, studies → energy)

## Conventions

- Portuguese UI text without accents (matches existing convention in seeded data and components).
- Always use existing UI primitives (`GlassCard`, `Button`, `Input`, `Select`, `Tabs`, `Dialog`, `Checkbox`, `Progress`, `Badge`, `Textarea`).
- Use `var(--primary)`, `var(--accent)`, etc. tokens via Tailwind classes — never hard-code theme colors except for category/habit user-chosen colors.
- New routes must NOT modify the layout shell. They live in `app/<route>/page.tsx` and use `'use client'`.

## Workflow

- `Start application` runs `npm run dev -- --port 5000 --hostname 0.0.0.0`.
- `next.config.mjs` sets `allowedDevOrigins` for the Replit proxied iframe preview.
