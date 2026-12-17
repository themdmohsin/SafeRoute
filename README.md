# SafeRoute

SafeRoute helps Bengaluru commuters report road hazards and explore reports from other riders. The dashboard brings those observations together, the assistant answers questions from stored reports, and the detection pipeline classifies road-sensor readings.

## Run locally

Configure the environment variables in section 11 of the [setup guide](docs/PROJECT_DOCUMENTATION.md). Start the API from the repository root in one terminal.

```sh
cd server
npm install
npm run dev
```

Open a second terminal in the repository root to start the web app.

```sh
npm install
npm run dev
```

## Explore the detection pipeline

Read how sensor windows become predictions in the [pipeline guide](docs/ml-hazard-pipeline.md), then inspect the [model evaluation](docs/ml-model-evaluation.md). To exercise the app, follow the [testing guide](docs/TESTING_GUIDE.md).

## Credits

The road-hazard model (`server/ml/modelArtifact.json`) is trained on **RoadSens-4M** — Khandakar et al., 2026, *Scientific Data*. Dataset: https://doi.org/10.6084/m9.figshare.30341143.v3, licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Labels were mapped `bump -> speed_breaker`; windows were resampled and turned into orientation-independent features (see `docs/ml-hazard-pipeline.md`, results in `docs/ml-model-evaluation.md`).
