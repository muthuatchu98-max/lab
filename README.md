# Pipe Friction & Head Loss — Civil Engineering Virtual Lab

A self-contained browser-based virtual laboratory for undergraduate Civil and Hydraulics Engineering students.

## Run locally
1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. No installation, build tools, external libraries, or API keys are required.

## Deploy with GitHub Pages
1. Create a new GitHub repository.
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then save.
6. After deployment, open the published URL shown in the Pages settings.

## Included features
- Five-stage guided workflow with locked progression.
- Clickable apparatus schematic and component descriptions.
- Pipe dimensions, water temperature, viscosity, density and roughness setup.
- Interactive valve control and live flow simulation.
- Three to five recorded experimental trials.
- Discharge, velocity, Reynolds number, head loss and Darcy friction factor calculations.
- Dynamic head-loss versus velocity-squared graph.
- Printable lab report and CSV export.
- Four-question viva quiz with immediate explanations.
- Responsive layout for desktop and mobile.

## Engineering model and limitations
The application is an educational deterministic simulation. It models a horizontal circular test pipe and calculates the Darcy friction factor using the laminar relation (`64/Re`) or an iterative Colebrook-style approximation for turbulent flow. The recorded collection volume/time determines the observed discharge. Simulated pressure-head loss is scaled consistently with the selected operating point.

The model omits minor losses, entrance effects, elevation changes, pump characteristics and instrument uncertainty. It must not be represented as certified laboratory measurement software. Compare with physical apparatus readings during actual laboratory work.

## Files
- `index.html` — complete single-file application (HTML, CSS and JavaScript).
- `README.md` — project description and GitHub Pages deployment instructions.
