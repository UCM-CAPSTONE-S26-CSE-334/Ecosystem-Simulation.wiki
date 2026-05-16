# Ecosystem Simulator

An educational, web-based sandbox game built in Godot 4.6 with GDScript, where players draw terrains and place plants and animals to see how their choices shape an ecosystem over time. It includes multiple game modes: Free Play, Pre-Lab, Walk-Through simulation, and Explore Planets; plus an AI helper bot with text/speech support, as well as post-simulation analysis, to help high school and undergraduate students learn STEM concepts. Quizzes at the end of Pre-Lab and Walk-Through, sim scrubbing, and a 3D sandbox round it out.

# How to Play

## Getting in

The game opens to a **lobby** (`Scenes/lobby_view.tscn`) with four mode cards. Three buttons live in the header on every screen: **Tutorial**, **Helper Bot** (💬), and **Home**.

## The 3D sandbox (the heart of the game)

This screen is shared by Free Play, Pre-Lab, and Walk-Through. UI is in `Scenes/free_play_view.tscn`, logic in `Main.gd` and `sandbox_canvas.gd`.

**Left panel: Build Tools** has six tabs:

*   **Terrain**: Grass, Forest, Water, Sand, Rock, Mountain
*   **Plants**: Wild Grass, Shrub, Reeds, Kelp, Pine
*   **Animals**: Rabbit, Deer, Fox, Wolf, Fish, Eagle
*   **Tools**: Remove Terrain, Remove Plants, Remove Animals
*   **Atmosphere**: temperature & precipitation sliders
*   **Presets**: Savanna, Temperate Forest, Coastal Wetland, Alpine, Desert Oasis, Rainforest

**Controls:**

| Action | Input |
| :--- | :--- |
| Paint a cell | Left-click |
| Brush stroke | Left-click + drag |
| Bigger brush | Hold **Shift** while painting |
| Rotate camera | Right-click + drag |
| Zoom | Mouse wheel |
| Pan mode | **G** (WASD) |
| Rotate mode | **R** (WASD) |
| Hover info | Move cursor over an entity |
| Detail panel | Click entity / **Esc** to close |

**Simulation buttons:** ▶ Play, ⏸ Pause, Reset, ⏹ End Simulation, plus a 0–2× **speed slider**.

**Timeline:** drag to scrub back to any earlier tick (auto-pauses); a **Live** button appears to jump back to the current tick. Resuming from a scrubbed point branches a new outcome.

**End of run:** End Simulation opens a summary with population/climate stats and an **AI analysis** of your ecosystem, plus **Try Again** (replay from tick-0) and **Reset**.

## The four modes

1.  **Free Play**: open sandbox, no goals. Includes a realism slider and a "Perfect Ecosystem" reference button.
2.  **Pre-Lab** (`prelab_topic_controller.gd`): pick a topic (Climate → Water, Herbivore Overpopulation, Plants → Food, Predators → Balance), then go through four steps: **Hypothesis** (fill an If/then/because template)  →  **Simulation**  →  **CER** (Claim/Evidence/Reasoning, ≥10 chars each)  →  **5-question Quiz** with AI explanations.
3.  **Walk-Through** (`walkthrough_bot.gd`): same topics plus a Getting Started tutorial and a Custom Prompt. **EcoBot** highlights UI elements, narrates with TTS, accepts text or 🎤 voice input, and ends with a quiz.
4.  **Explore Planets** (`globe_explorer.gd`): drag/WASD to rotate the globe, scroll to zoom, click to pick a real-world location. `planet_data_fetcher.gd`) pulls live data from Open-Meteo/GBIF/Overpass/NASA and loads a matching biome into the sandbox.

## Voice features

The 🎤 mic button is hold-to-record (speech-to-text). The **Audio On/Off** toggle mutes EcoBot's narration. Both are wired through `voice_service.gd`.

## Recommended first run

Lobby → **Tutorial** in header → **Walk-Through: Getting Started** → **Free Play** to experiment → a **Pre-Lab** topic for the full learning loop → **Explore Planets** to load a real biome.

# Game Features

### Game modes

* **Free Play**: open sandbox, no constraints; experiment freely with terrain, plants, animals, and climate.
* **Pre-Lab**: structured Hypothesis → Simulation → CER → Quiz flow across 4 ecology topics.
* **Walk-Through Simulation**: EcoBot-guided lessons across 4 topics plus a Getting Started tutorial and a Custom Prompt option.
* **Explore Planets**: interactive 3D Earth globe; click a real-world location to load its biome.

### Sandbox & world

* **3D voxel-style terrain** with 6 types (Grass, Forest, Water, Sand, Rock, Mountain), each with its own height, color, and ecological props.
* **Heightmap-based world** with mountain elevation and water pooling in low areas.
* **6-tab Build Tools** palette: Terrain, Plants, Animals, Tools (erasers), Atmosphere, Presets.
* **Brush painting**: single-click or click-and-drag, with **Shift** to expand the brush radius.
* **6 biome presets**: Savanna, Temperate Forest, Coastal Wetland, Alpine Highlands, Desert Oasis, Lush Rainforest.
* **"Perfect Ecosystem" reference**: one-click loads a balanced temperate forest plus an info overlay explaining why it's balanced.
* **Mixed-biome generator**: auto-paints terrain variety across the canvas.
* **Atmosphere sliders**: temperature, precipitation, and oxygen, all of which feed the simulation.
* **Realism slider with profiles**: adjusts how strict ecological rules are (food/water needs, reproduction caps).

### Species & ecology

* **5 plant species** (`species_data.gd`): Wild Grass, Shrub, Reeds, Kelp, Pine, each with terrain preferences, water needs, and growth rate.
* **7 animal species**: Rabbit, Deer, Fox, Wolf, Fish, Eagle, Crab, with diet, prey list, habitat, reproduction rate, temperature tolerance.
* **Plant simulation** (`Main.gd:1681`): growth, water consumption, death from drought or wrong terrain.
* **Animal simulation** (`entity.gd`): pathfinding, hunger, thirst, eating, drinking, reproduction, predator/prey hunting, aging, death.
* **Population caps & food-abundance estimation**: keeps species from over-spawning.
* **Extinction/end-game detection** (`Main.gd`).

### Camera & input

* **Right-click drag** to rotate; **mouse wheel** to zoom (clamped 8–280 units).
* **G** toggles pan mode; **R** toggles WASD-rotate mode; **WASD** then pans/rotates.
* **Hover-info panel** for plants/animals; click-to-open detail panel; **Esc** closes.

### Simulation lifecycle

* **Play / Pause / Reset / End Simulation** buttons; speed slider (0–2×).
* **Day-of-year and hour-of-day** advance with each tick.
* **Snapshot system**: auto-snapshot every 5 ticks, up to 200 snapshots (`Main.gd`).
* **Timeline scrubbing**: drag to rewind; "Live" button to jump back to the current tick; resuming from a scrubbed tick branches a new outcome.
* **Try Again**: restores the tick-0 snapshot for replay; **Reset** wipes everything.

### Ecosystem metrics (`sim_metrics.gd`)

* **Biodiversity**: Shannon diversity index + species richness.
* **Food web balance**: herbivore-to-plant and predator-to-herbivore ratios.
* **Water quality**: combines water level, base quality, and sediment.
* **Soil health**: terrain props weighted by plant cover.
* **Carbon storage**: terrain carbon weighted by plant cover.
* **Erosion safety**: slope/elevation variance vs. soil health.
* **Driver explanation**: human-readable summary of what's stressing the ecosystem.

### Water & climate (`water_climate.gd`)

* **Per-cell water grid** with quality.
* **Slope-based runoff** and sediment.
* **Rainfall recharge** tied to the precipitation slider.

### End-of-run analysis

* **Stats summary:** ticks, day/hour, populations, climate, survival.
* **AI ecosystem analysis**: sends the run state to an LLM and renders a written critique inside the summary overlay.

### EcoBot (walkthrough guide)

* **Multi-step lessons** with Instruction / Action / Reflection / Answer-reveal step types (`walkthrough_bot.gd`).
* **UI highlighting**: dims the screen and outlines the next button to click.
* **Reflection box**: text input with min-character validation.
* **Help / Back / Next** buttons; notify dot for new messages.
* **Pre-recorded audio cache** with TTS fallback.
* **Custom Walk-Through prompt**: player types a topic, the AI generates a step-by-step list and bot dialogue (`Main.gd`).

### Pre-Lab learning scaffolds

* **Hypothesis builder**: If / then / will / because template with placeholders.
* **Topic instructions panel**: collapsible objective list.
* **CER step**: separate Claim, Evidence, Reasoning fields, each ≥10 chars; original hypothesis shown for reference.
* **5-question quiz per topic** with hardcoded fallback bank if AI is unavailable.
* **AI quiz feedback** for wrong answers; instant explanations for all answers.

### Helper bot chat (`Main.gd`)

* **Floating chat panel** accessible from the header (💬 button) at any time.
* **Context-aware**: chat builds a snapshot of the current sim state and mode/phase before each request.
* **Contextual greetings** and suggestion chips based on what the player is doing.
* **Mode separators** in the chat history when the player switches modes.
* **Profanity filter** (`profanity_filter.gd`) on user input.

### Voice (text-to-speech & speech-to-text)

* **Hold-to-record mic button** (🎤) in chat and reflection inputs.
* **Audio On/Off toggle** mutes all bot speech.
* **Web Speech API** on web (`web_stt_provider.gd`, `web_tts_provider.gd`); OS-native TTS fallback (`os_tts_provider.gd`) on desktop.
* **VoiceService** (`voice_service.gd`) orchestrates queueing, mic permissions, and toggle state.

### Tutorial system (`Main.gd`)

* **Per-mode tutorial steps**: separate scripts for Free Play, Walk-Through, Pre-Lab, and Earth Explorer.
* **Step dots** indicating progress; **Back / Next** navigation.
* **Auto-task polling**: some steps wait until the player performs the required action before advancing.
* **Highlights the relevant control** on each step.

### Globe & planet explorer (`globe_explorer.gd`)

* **3D Earth**: drag/WASD to rotate, scroll to zoom, click to select latitude/longitude.
* **Real-world data fetcher** (`planet_data_fetcher.gd`) pulling from Open-Meteo (climate), GBIF (species), Overpass (terrain), and NASA (planet data).
* **Earth-specific Build Tools palette** — biome-flavored species shown after a location loads.
* **Planet switcher** (< >) extensible architecture in (`planet_config.gd`).
* **Sub-views**: switch between globe and earth-sandbox with a **Back** button.

### Engagement tracking

* **Per-mode time spent** and visit counts displayed on the lobby cards `Main.gd`.

### Polish & infrastructure

* **AudioManager** autoload (`audio_manager.gd`) for SFX/BGM.
* **Custom font fallback** via theme + FontVariation (fonts/).
* **Snowfall toggle** in the canvas for cold biomes.
* **Sky / palette swapping** when planets change.
* **GUT unit tests** (test/) covering entities, profanity filter, sim metrics, species data, water/climate.

## Creation Process

Before coding my game, I wrote down all the features I wanted in the game and did some brainstorming on how I wanted the game to run and function. I then put the same prompt into ChatGPT 5.2, Gemini 3, and Claude Sonnet 4.5 to compare the results. Prompt: "Create a web-based HTML game where the STEM topic is Ecology / Environmental Science. Have it where the player starts off with an environment, and they can drag and drop different plants and animals. They can adjust the physical environment too, adding sand, rocks, trees, rivers, lakes, oceans, hills, and mountains. Each time the player adds or changes something it will show the effects of it in the game." ChatGPT 5.2 developed the best-looking game that ran smoothly and had a good amount of features as well. I proceeded to use ChatGPT 5.2 to help me code my game using only HTML, CSS, and JavaScript. Once, I had a fully developed game that was close to completion, I thought of some more features to add to the game. I did research, weights pros and cons, and brainstormed using Google Gemini Pro. I concluded that using only HTML, CSS, and JavaScript would make it hard to implement the new features, so I decided to transition my game to the Godot game engine. Once using Godot, I switched to using Claude Opus 4.5, 4.6, and 4.7 to help me code.

## Key Takeaways

Could have kept API keys in Godot in an `.env` file and put them into environment variables when deploying on the web; however, it made things harder and more complicated than necessary. Using a backend was more secure and easier to implement. To avoid AI hallutionation I had it referecne real world data to ensure all facts and details were correct. Some features that worked fine locally on Godot do not always work well or at all on the web when you deploy them. 