# PATHWAY

**Every path should be possible. Every person should belong.**

PATHWAY is an accessible indoor navigation web app. It helps visitors find a route inside a public building that matches *their* needs (step-free, wide doorways, working elevators) and keeps working when something breaks: it recalculates around a broken elevator or a blocked corridor, or explains plainly when no suitable route exists.

- **Team:** Foundly Crew
- **Event:** Almaty International Hackathon 2026
- **Track:** Human-Centered Innovation, challenge “A Building for Everyone”

---

## The problem

Public buildings are meant for everyone, but stairs, narrow doors, inaccessible or broken elevators, blocked corridors and confusing layouts make many of them hard or unsafe to use. Accessibility information is usually missing. When an elevator is out of service, a wheelchair user typically finds out only after reaching it.

Most indoor maps show the *shortest* route. For many people the shortest route is unusable.

## Main features

| Area | What it does |
|---|---|
| Building selection | Choose a building; demo building **Almaty Public Learning Center** (3 floors, 19 destinations). A second building shows the “missing building information” state. |
| Personal settings | Wheelchair-friendly, avoid stairs, prefer elevators, prefer ramps, avoid narrow passages, minimize walking distance. Combine them freely, or use quick profiles (wheelchair, walking aid, stroller, fewer steps). |
| Interactive map | SVG floor plans with rooms, corridors, entrances, elevators, stairs and ramps. Multiple floors, the route drawn on each floor, start/destination markers, floor-change badges. Tap a room to set it as start or destination. |
| Directions | Step-by-step instructions with turns and landmarks, walking distance, floor changes, time estimate, and **why this route suits you**. |
| Obstacle reporting | Report blocked corridors, broken elevators, unavailable ramps, construction or other obstacles. Reports immediately affect routing. No account, no personal data. |
| Recalculation | When a connection becomes unavailable, the route is recalculated, the previous route is shown dashed, and a banner explains what changed and the new distance. |
| No-route states | Clear explanations: which step-free connections are unavailable, what other routes would require (e.g. stairs), and what the visitor can do next. Stairs are **never** offered as an accessible alternative. |
| Accessibility info | Elevators (cabin and door size, Braille, voice), ramps (length, slope), entrances, doorways, corridors, accessible restrooms, other facilities, with live status. |
| Staff dashboard | View reports with location and time, mark them resolved, switch elevators/ramps/corridors on or off. Changes affect navigation immediately. (Prototype: no login.) |
| Demo mode | Guided scenarios with a reset button (see below). |
| Languages | English, Russian, Kazakh (all interface text, directions, alerts, errors). |
| App accessibility | Keyboard navigation, screen-reader labels and live announcements, large controls, larger-text mode, high contrast, icons with text (nothing relies on colour alone), reduced-motion support, responsive mobile layout. |

## How routing works

The building is a graph (`src/data/buildings.js`):

- **Nodes:** rooms, entrances, corridor junctions, elevators, stairs, ramps (with floor and coordinates).
- **Edges:** connections with distance, width (cm), `stairs`, `wheelchair` flags, and a kind (corridor, door, ramp, steps, stairs, elevator, lift, narrow passage, outdoor path).
- **Targets:** groups of edges whose availability can change (Elevator A, a corridor section…). Availability lives in app state, so reports and staff can change it.

`src/core/router.js` runs **Dijkstra’s algorithm**:

- **Hard constraints** remove edges entirely: unavailable connections; *wheelchair-friendly* (no stairs, no edges marked not wheelchair-accessible, nothing under 90 cm); *avoid stairs*; *avoid narrow passages*.
- **Soft preferences** change edge cost: *prefer elevators*, *prefer ramps*, *minimize walking distance*.
- If no route exists, the engine diagnoses why: it re-runs ignoring availability (to find which unavailable step-free connections are the blockers) and ignoring preferences (to report what any other route would require).
- Instructions are generated from the path geometry (left/right turns, landmarks, elevator rides).

Routing logic has no DOM code and is covered by `test/router.test.js`, including a fuzz test (300 random obstacle combinations) that checks that a wheelchair route never uses stairs, narrow passages or unavailable connections.

## Technology

- Plain HTML, CSS and JavaScript (no framework, no build dependencies), so it is fast, works offline after load, and is easy to read.
- SVG for maps. `localStorage` for settings and reports in the visitor’s own browser.
- `build.py` bundles `src/` into one self-contained `index.html` for GitHub Pages.
- Tests: Node (routing) and Playwright (end-to-end).

```
index.html              ← built app (deploy this)
build.py                ← bundles src/ into index.html
src/
  data/buildings.js     ← building graph, facilities, sample reports
  core/router.js        ← Dijkstra, constraints, diagnosis, instructions
  core/store.js         ← app state + persistence
  i18n.js               ← EN / RU / KK translations
  ui/util.js, map.js, navigator.js, pages.js, demo.js
  app.js                ← shell, router, language switcher
  style.css, index.template.html
test/
  router.test.js        ← node test/router.test.js
  e2e.py                ← python3 test/e2e.py  (Playwright)
```

## Install and run

No installation is needed. Open `index.html` in any modern browser.

To change the code: edit files in `src/`, then run

```bash
python3 build.py            # rebuilds index.html
node test/router.test.js    # routing tests
python3 test/e2e.py         # full UI test (needs: pip install playwright && playwright install chromium)
```

## Deploy to GitHub Pages

1. Put `index.html` (and optionally this README and `src/`) in the root of a GitHub repository.
2. Settings → Pages → *Deploy from a branch* → `main` / root.
3. The app is served at `https://<user>.github.io/<repo>/`.

## Using the demonstration

Open the site and press **Try the guided demo** (or go to `#/demo`). A bar at the bottom guides you:

**Scenario 1: Elevator fails.** Aigerim uses a wheelchair and travels from the Main Entrance to the Library.
1. Set up the trip (wheelchair-friendly + avoid stairs).
2. See the accessible route: entrance ramp → Elevator A → Library (88 m).
3. Simulate a problem: *Elevator A stops working* or *Corridor near the Library is blocked*. A warning appears.
4. Recalculate: new step-free route via the East Entrance and Elevator B (101 m), old route shown dashed, explanation of why it suits her.
5. Report the obstacle; confirmation with a report ID.
6. Done. Open the staff dashboard to resolve it.

**Scenario 2: No step-free route.** Both Elevator A and Elevator B are out of service (Service lift C is too small for a wheelchair). PATHWAY does not offer stairs; it lists the unavailable connections and suggests next steps.

**Reset demo** restores the sample building state at any time.

## Current prototype limitations

- No real-time positioning or GPS: the visitor chooses their start point.
- Not connected to real elevator sensors or building systems: status comes from visitor reports and staff updates (simulated in the demo).
- The Almaty Public Learning Center is a **fictional** building with sample data.
- Not an official accessibility certification.
- Not connected to emergency services; does not replace building staff.
- Data is stored only in the visitor’s browser, so reports are not shared between devices. The staff dashboard has no login. A real deployment would need a backend, authentication and verified building surveys.

## Privacy

No account, no location tracking, no personal data. A report contains only the problem type, the location and an optional short note (the form asks visitors not to include names or phone numbers).

---

Made by **Foundly Crew** for the Almaty International Hackathon 2026.
