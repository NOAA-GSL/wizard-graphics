# Wizard Graphics

📊 **[View Live Demo](https://noaa-gsl.github.io/wizard-graphics/)**

An extension of of deck.gl along with other mapping tools for numerical weather data.

## Getting Started

This is a monorepo setup using NPM Workspaces. The `/library` directory contains the `@noaa-gsl/wizard-graphics` package and the `/demo` directory contains the examples, which can be run with [Vite](https://vitejs.dev/).

In order for the basemaps to load in the examples, you need an [ESRI API key](https://developers.arcgis.com/documentation/security-and-authentication/api-key-authentication/tutorials/migrate-to-api-key-credentials/). You can either set an environment variable:

```bash
export mapToken=<ESRI_API_KEY>
```

Or set `mapToken` directly in `main.jsx`. However, this is not recommended.

### To install dependencies:

_**Note:** Following commands are all from the root directory_

1. Install `npm` packages

    ```bash
    npm install
    ```

2. Build the `@noaa-gsl/wizard-graphics` package

    ```bash
    npm run build
    ```

    - This only needs to be done once after cloning the repo. But if any changes are made to files in `/library` that need to be reflected in the demo project, a new build must be created. Alternatively, run the command below to build after every save

    ```bash
    npm run build:dev
    ```

### To run the Vite dev server with examples:

```bash
# root directory or /demo
npm run dev
```

### Dependency security updates

Run `npm audit` from the repository root. Avoid `npm audit fix --force`

## Layer Documentation

- [ShadedLayer](docs/shaded-layer.md)

      <img src="docs/images/shadedLayer.png" alt="ShadedLayer" style="max-width: 300px;" />

- [ParticleLayer](docs/particle-layer.md)

      <img src="docs/images/particleLayer.png" alt="ParticleLayer" style="max-width: 300px;" />

- [ContourLayer](docs/contour-layer.md)

      <img src="docs/images/contourLayer.png" alt="ContourLayer" style="max-width: 300px;" />

- [GpuContourLayer](docs/gpu-contour-layer.md): WebGL2 visual contours with sparse CPU labels.

- [VectorLayer](docs/vector-layer.md)

      <img src="docs/images/vectorLayer.png" alt="VectorLayer" style="max-width: 300px;" />

- [CitiesLayer](docs/cities-layer.md)

      <img src="docs/images/cityLayer.png" alt="CitiesLayer" style="max-width: 300px;" />

- [Readout](docs/readout.md)

      <img src="docs/images/readout.png" alt="Readout" style="max-width: 300px;" />

## Tests

Run the shaded-layer, particle-layer, and contour-layer regressions from the repository root:

```bash
npm run test
```

The tests use the real layer code with in-memory buffers and textures, so they
do not require a browser or GPU. Contour tests cover cache reuse/invalidation
and coordinate equivalence with the previous marching-squares merge logic,
plus GPU-mesh scalar alignment, label placement, threshold-crossing masks,
multi-level segment scheduling, and resource reuse.

## Lint

Lint both the library and demo from the repository root:

```bash
npm run lint
```

Or lint either workspace individually:

```bash
npm run lint --workspace=library
npm run lint --workspace=demo
```

The demo lint configuration mirrors Vite's `demo-data` alias, including its
extensionless JSON imports.

## Releasing / Publishing to npm

Publishing `@noaa-gsl/wizard-graphics` to npm is handled by the
[`publish-npm.yml`](.github/workflows/publish-npm.yml) GitHub Actions workflow.
It runs whenever a tag matching `v*.*.*` (e.g. `v1.0.4`) is pushed to the repo.

### To cut a new release:

1. Tag the commit you want to release and push the tag (no need to touch
   `library/package.json`):

    ```bash
    git tag v1.0.4
    git push origin v1.0.4
    ```
