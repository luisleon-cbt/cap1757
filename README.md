# CAP1757 Introduction to Data Sciences: interactives

Interactive simulations for CAP1757 (CBT Technology Institute, program course). Each week has self-contained HTML pages: an explorer (Interactive A) and a scored challenge (Interactive B). The Canvas pages link to them through GitHub Pages.

Live site: https://luisleon-cbt.github.io/cap1757/

## Structure

| Folder | Topic | Interactive A | Interactive B |
|---|---|---|---|
| week1 | Questions and clean data | passenger-list-inspector.html | clean-the-ticket-log.html |
| week2 | Explore and chart in Excel | living-pivottable.html | pick-the-honest-chart.html |
| week3 | Simple predictions and a first app | prediction-rule-builder.html | catch-copilots-mistake.html |
| week4 | Dashboards and data stories | streamlit-code-to-screen.html | dashboard-repair-desk.html |

The `data/` folder holds the datasets used in the assignments, with a data dictionary in `data/README.md`.

## Publishing

1. Push this folder to the `main` branch of `luisleon-cbt/cap1757`.
2. In the repository, open Settings, then Pages, and set Source to "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Each page is then live at `https://luisleon-cbt.github.io/cap1757/weekN/<file>.html`.

The pages load the CBT logo from `luisleon-cbt/items`, and GSAP, ECharts, Jspreadsheet, PapaParse, Prism, and fonts from public CDNs. The week 4 pages also load stlite (Streamlit in the browser, about 28 MB) when the learner presses Start the app. The pages need no build step.
