# AI Engineer Roadmap 2026: Interactive Progress Tracker
 
A single-page, browser-based roadmap for a self-study path to AI Engineer roles (GenAI and Agentic AI). It covers 56 steps across 13 phases, with a teaching strategy, a checkpoint, concept breakdowns and a completion checklist for each phase, plus a progress dashboard that updates as you tick steps off.
 
**Live demo:** https://raghul1822.github.io/Ai-Engineer-RM-2K26/AI_Engineer_RM.html
 
> Replace the link above if your repository has a different name.
 
---
 
## Features
 
- **56 steps in 13 phases (R01 to R13)**, each tagged Essential, Recommended, Advanced or Optional
- **Phase strategy and checkpoint** for every phase, so you know how to study it and how to prove it is learned
- **Five-part learning loop** for every step: read, minimal example, break it on purpose, use it in a project, explain it aloud
- **Concept breakdowns** for each phase and step, with a searchable index of topics
- **Completion checklists** per phase, covering the projects and proof-of-learning you should be able to show
- **Progress dashboard** with KPIs, a timeline sized by planned weeks, progress by phase and tag, a week-by-week plan, and a list of open items
- **Search, filters and navigation**: filter by tag, search steps and concepts, hide completed steps, jump to the next incomplete step
- **Light and dark themes**, responsive layout for phones and desktops
- **Backup and restore** through a copy-and-paste text box
 
## Roadmap at a glance
 
| Phase | Topic | Steps | Planned weeks |
|-------|-------|-------|---------------|
| R01 | Foundations (Linux, Bash, Python, OOP, Git, GitHub) | 8 | 3 |
| R02 | Web and systems basics (HTTP, SSH, Docker, JavaScript, TypeScript) | 5 | 2 |
| R03 | Backend engineering (Pydantic, FastAPI, SQL, PostgreSQL) | 4 | 3 |
| R04 | Data and math (linear algebra, statistics, NumPy, Pandas, EDA) | 4 | 2 |
| R05 | Machine learning | 1 | 2 |
| R06 | Deep learning (PyTorch) | 2 | 2 |
| R07 | NLP, transformers and Hugging Face | 3 | 3 |
| R08 | LLM engineering (APIs, prompting, structured outputs, Ollama) | 7 | 3 |
| R09 | Embeddings, vector databases and RAG | 4 | 4 |
| R10 | Tool calling, agents and MCP | 6 | 5 |
| R11 | Docker, caching and cloud deployment | 4 | 3 |
| R12 | GPU, fine-tuning and serving | 3 | 2 |
| R13 | Evaluation, observability and production | 5 | 4 |
 
The roadmap totals 38 planned weeks at 21 to 28 hours a week.
 
## How to use it
 
1. Open the live demo, or the `index.html` file locally.
2. Start with the **Progress dashboard** to see where you stand.
3. Open a phase, read its strategy and checkpoint, then work through its steps.
4. For each step, go through the learning loop. Tick the step as done only when you can explain it aloud.
5. Use the phase checklist to confirm the checkpoint is met before moving to the next phase.
6. Use **Backup** regularly, especially before clearing browser data or switching devices.
 
## Where your progress is saved
 
Progress is stored in your browser's `localStorage`. This means:
 
- It stays on the **browser and device** where you ticked the steps.
- It is **not** synced across devices or browsers.
- Clearing site data or browser storage will erase it.
 
To move progress to another device, click **Show backup**, copy the text, then paste it into the box on the other device and click **Restore from backup**.
 
## Run it locally
 
No build step or dependencies are needed.
 
```bash
git clone https://github.com/Raghul1802/ai-engineer-roadmap.git
cd ai-engineer-roadmap
# Either open index.html directly in a browser, or serve the folder:
python -m http.server 8000
# then visit http://localhost:8000
```
 
## Deploy to GitHub Pages
 
1. Create a public repository named `ai-engineer-roadmap`.
2. Add the file as `index.html` in the repository root. GitHub Pages serves this file as the home page.
3. Commit and push the file, along with this `README.md`.
4. In the repository, go to **Settings → Pages**.
5. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, then save.
6. After a minute or two, the site is live at `https://raghul1802.github.io/ai-engineer-roadmap/`.
 
## Project structure
 
```
ai-engineer-roadmap/
├── index.html    # The entire app: HTML, CSS and JavaScript in one file
└── README.md     # This file
```
 
## Technology
 
- Plain HTML, CSS and vanilla JavaScript, with no frameworks or build tools
- Fonts: Newsreader and IBM Plex Sans, loaded from Google Fonts
- Data is stored in the browser with `localStorage`; nothing is sent to a server
 
## Customising the roadmap
 
All content lives in the `<script>` section of `index.html`:
 
- `PHASES`: phase IDs, names, strategies, checkpoints and the step list (`[name, tag]` pairs, where tag is `E`, `R`, `A` or `O`)
- `BLOCKS`: concept breakdowns for each phase, as `[title, "item; item; item"]` pairs
- `CHECKLISTS`: completion checklist items for each phase
- `STEP_BLOCKS`: maps each step ID (`s01` to `s56`) to the concept blocks shown on its detail page
 
The total step count is calculated from `PHASES`. If you add or remove steps, update `STEP_BLOCKS` so that step IDs still match the right concepts. The planned weeks are set in the `WEEKS` object inside the dashboard function.
 
## A note on currency
 
Some items cover free-tier offers, cloud credits, model names and tool versions. These change often, and the roadmap itself flags them for checking. Confirm current terms on the provider's pricing or documentation page before you rely on them.
 
## Author
 
**Raghul**
- GitHub: [@Raghul1802](https://github.com/Raghul1802)
- LinkedIn: [linkedin.com/in/raghul-ai](https://linkedin.com/in/raghul-ai)
 
## License
 
This project is licensed under the MIT License. See `LICENSE` for details. *(Add a LICENSE file to the repository, or remove this section.)*
 