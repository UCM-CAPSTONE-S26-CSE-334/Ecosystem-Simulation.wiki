# Ecosystem Simulator — Hosting & Setup

## Play It Live

https://s26-cse-334-10.onrender.com

No account or installation required. Preferably play on desktop.

> **Note:** The site is hosted on Render's free tier. If it hasn't had traffic recently, it may take 30–60 seconds to wake up on first load.

---

## Hosting Architecture

| Layer | Service | Details |
| :--- | :--- | :--- |
| Game client | Static web host (Render / GitHub Pages / itch.io) | Godot 4.6 HTML5 export: `Web/Ecosystem Simulator.html` plus `.wasm` and `.pck` files |
| Backend proxy | Render (free tier) | Node.js/Express process at `ecosystem-simulator-backend.onrender.com`; holds the API key and routes all AI requests |
| AI API | Backend → Google Gemini | All Gemini calls are made server-side via `POST /api/v1/chat`; the key is never exposed to the browser |
| External data APIs | Open-Meteo, GBIF, Overpass, NASA | Called directly from the game client (no key required) to populate real-world biomes in the Globe Explorer |
| Voice (TTS/STT) | Browser Web Speech API | Handled entirely in-browser via `WebTTSProvider` and `WebSTTProvider`; no server involved |

There is no database. All species, terrain, and level data are compiled into the exported `.pck` file. The backend is a thin proxy, its only job is to hold the Gemini API key and forward typed requests (`chat`, `simulation_summary`, `quiz_feedback`, `quiz_questions`, `species_profiles`, `custom_walkthrough`) to Gemini, then return the response in a normalized `{ ok, data, error }` envelope.

---

## Running It Yourself

### Prerequisites

* [Godot Engine 4.6](https://godotengine.org/) (Forward Plus renderer)
* A Google Gemini API key or an [OpenRouter](https://openrouter.ai/) API key (free tier available)
* Node.js 20+ (for the backend proxy)
* A modern Chromium-based or Firefox browser (required for Web Speech API voice features)

### Steps

1. **Clone the repository and open the project:**
   ```bash
   git clone <repo-url>
   cd S26-CSE-334-10

Open the project folder in Godot 4.6. The main scene is `res://Scenes/index.tscn`.

2. **Run the backend proxy locally:**

The backend lives in a separate repository. Clone it, create a `.env` file, and start it:

```bash
GEMINI_API_KEY=your_key_here
# or
OPENROUTER_API_KEY=your_key_here
```
```npm install
npm start
```


3. **Point the game at your local backend:**

In `api_key.gd` change the `_bacckend_url` line:

```
_backend_url = "http://localhost:3000"   # or whatever port your backend uses
```

4. **Press F5 in Godot (or use the Play button) to run in-editor.**

All four game modes work without the backend. The backend is only required for:

* Helper Bot chat responses

* End-of-simulation AI ecosystem analysis

* AI-generated quiz questions and feedback

* Custom Walk-Through prompts

* Globe Explorer species resolution (GBIF fallback mapping)

Voice input (🎤) and text-to-speech require a browser to run the HTML5 export for full voice support.

## Exporting to Web

In Godot: **Project** → **Export** → **Ecosystem Simulator (Web)** → **Export Project**.

Output goes to `Web/Ecosystem Simulator.html`. Serve that folder from any static host. The backend URL in `api_key.gd` must point to your deployed backend; the hardcoded value (ecosystem-simulator-backend.onrender.com) is the production deployment.

> Note: The Web export requires cross-origin isolation headers (`Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp`) for thread support. Render and most static hosts let you set these as custom response headers.

## Running Tests

```
# Open Godot, then in the editor bottom panel:
GUT → Run All

# Or from the command line:
godot --headless --path . -s addons/gut/gut_cmdln.gd
```

Test live in `test/` and ocver entity/plant behavior, sim metrics, species data, water/climate logic, and the profanity filer.