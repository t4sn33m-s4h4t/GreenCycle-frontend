# GreenCycle

A dashboard about blooms and pollen: weather data, crop prediction, maps and charts, plus flower games — built with React and an Express API.

**Frontend:** React 19 + Vite + Tailwind CSS 4, React Leaflet maps, Recharts.
**Backend:** see the [`GreenCycle-backend`](https://github.com/t4sn33m-s4h4t/GreenCycle-backend) repo (Express + Gemini AI).

## What it does

- **Dashboard** — bloom / pollen overview.
- **Map** — places on a Leaflet map, with a heat layer.
- **Filtering data** — filter the dataset by location, date and more.
- **Graph chart** — charts of weather and bloom data over time.
- **Crop prediction** — crop advice from weather + past data, with AI insights from the backend.
- **Solutions** — what to do about pollen / blooms.
- **Games** — six flower games: Bloom Matcher, Pollen Collector, Bloom Sequence, Plant Growth, Flower Match and Bloom Timeline.
- **About / Team** — about the project and the team.

## Run locally

```bash
npm install
npm run dev
# open http://localhost:5173
```

```bash
npm run build   # production build
npm run preview # preview the build
```

The frontend talks to the GreenCycle backend API (see that repo for its routes and setup). There is no live demo link yet.
