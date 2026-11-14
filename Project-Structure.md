my-3d-sim-app/
├── index.html                        # HTML entry point & Google Fonts / meta tags
├── package.json                      # Dependencies & scripts (dev, build, start, lint)
├── tsconfig.json                     # TypeScript configuration
├── vite.config.ts                    # Vite + React + Tailwind v4 setup
├── server.ts                         # Express server + /api/* routes + Vite/dist serving
├── .env.example                      # Environment variable template (API keys)
├── public/                           # Static assets served at /
└── src/
    ├── main.tsx                      # React root mount
    ├── App.tsx                       # Top-level screen router (title / playing / end) + modals
    ├── index.css                     # Tailwind CSS (@import "tailwindcss") & keyframe animations
    ├── types.ts                      # Shared domain interfaces (GameState, Round, Choice, Report)
    │
    ├── content/                      # Data-driven game scenarios & educational content
    │   ├── scenario.json             # Mission rounds, choices, costs, delayed effects, warnings
    │   └── facts.json                # Science library / reference cards
    │
    ├── engine/                       # Pure, framework-agnostic simulation logic (100% unit testable)
    │   ├── index.ts                  # Core turn reducer: initGame(), stepRound(), getRoundView()
    │   ├── rules.ts                  # Resource math, upkeep formulas, failure/win thresholds
    │   ├── events.ts                 # Scenario loader & round schedule generator
    │   ├── queue.ts                  # Delayed consequence queue & warning generator
    │   ├── report.ts                 # Post-mission cause/effect & hint analyzer
    │   ├── rng.ts                    # Seeded PRNG for deterministic runs
    │   └── __tests__/
    │       └── engine.test.ts        # Vitest test suite for rules & end states
    │
    ├── store/                        # Zustand state management (bridges engine <-> React UI)
    │   ├── gameStore.ts              # Active game state, actions, modal state, restart/back flows
    │   ├── settingsStore.ts          # Audio/SFX/preferences state
    │   └── nasaDataStore.ts          # External API data cache & preloading
    │
    ├── three/                        # Self-contained Three.js WebGL canvases (no UI state inside)
    │   ├── MoonGlobe.tsx             # Full-screen homepage orbital 3D scene (Moon, Earth, satellite)
    │   └── CommandBay3D.tsx          # Interactive full-screen mission bay + astronauts + animations
    │
    ├── screens/                      # Screen-level compositions organized by flow stage
    │   ├── title/
    │   │   └── TitleScreen.tsx       # Full-screen 3D hero backdrop + launch actions
    │   ├── round/
    │   │   ├── RoundScreen.tsx       # Main gameplay HUD + vitals + decision panel
    │   │   ├── StationScene.tsx      # Full-screen/inline wrapper around CommandBay3D & raycast inspect
    │   │   ├── ChoiceButton.tsx      # Decision cards with costs/delayed indicators
    │   │   ├── CrewComms.tsx         # Contextual crew hints & radio status
    │   │   ├── EventBanner.tsx       # Round event banner
    │   │   ├── ResultLine.tsx        # Delayed-outcome summary feed
    │   │   └── MissionOutcomeModal.tsx # Win/Loss popup overlay over the 3D scene
    │   └── end/
    │       ├── WinScreen.tsx         # End-of-mission wrapper screen
    │       ├── MissionReport.tsx     # Full stats, inline 3D replay, and coaching notes
    │       ├── ReportChain.tsx       # Decision-to-outcome causal timeline
    │       └── RetryButtons.tsx      # Try Again / New Mission / Back controls
    │
    ├── ui/                           # Reusable atomic UI components
    │   ├── Bar.tsx                   # Resource meter (Power, Oxygen, Health)
    │   ├── AstronautFace.tsx         # Dynamic crew mood indicator SVG
    │   ├── DetailTap.tsx             # Expandable inline info popover
    │   ├── ScienceLibraryModal.tsx   # Reference modal backed by facts.json
    │   ├── SpeakerButton.tsx         # Text-to-speech trigger button
    │   └── icons.tsx                 # SVG icon set
    │
    └── audio/                        # Web Audio API sound effects & speech synthesis
        ├── sfx.ts                    # Procedural UI/alert sound effects
        └── speak.ts                  # Browser SpeechSynthesis wrapper