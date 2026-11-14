Developer	Role	Assigned Files
Dev 1	Simulation Engine & Types	src/types.ts
src/engine/index.ts
src/engine/rules.ts
src/engine/queue.ts
src/engine/events.ts
src/engine/report.ts
src/engine/rng.ts
src/engine/__tests__/engine.test.ts
Dev 2	Content, State Stores & Server	package.json, vite.config.ts, tsconfig.json, .env.example, metadata.json
server.ts
public/assets/*
src/content/scenario.json
src/content/facts.json
src/store/gameStore.ts
src/store/nasaDataStore.ts
src/store/settingsStore.ts
Dev 3	3D Graphics & Animations (Three.js)	src/three/MoonGlobe.tsx
src/three/CommandBay3D.tsx
Dev 4	App Shell, Title Screen & UI Kit	index.html
src/main.tsx
src/App.tsx
src/index.css
src/screens/title/TitleScreen.tsx
src/ui/Bar.tsx
src/ui/AstronautFace.tsx
src/ui/DetailTap.tsx
src/ui/ScienceLibraryModal.tsx
src/ui/icons.tsx
Dev 5	Gameplay HUD & Round Flow	src/screens/round/RoundScreen.tsx
src/screens/round/StationScene.tsx
src/screens/round/ChoiceButton.tsx
src/screens/round/CrewComms.tsx
src/screens/round/EventBanner.tsx
src/screens/round/ResultLine.tsx
src/screens/round/MissionOutcomeModal.tsx
Dev 6	End Report & Audio/Speech	src/screens/end/WinScreen.tsx
src/screens/end/MissionReport.tsx
src/screens/end/ReportChain.tsx
src/screens/end/RetryButtons.tsx
src/audio/sfx.ts
src/audio/speak.ts
src/ui/SpeakerButton.tsx