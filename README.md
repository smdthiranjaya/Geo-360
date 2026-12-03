# Geo-360 Live

A single-page React application that shows live weather conditions for cities across Sri Lanka on an interactive map. It is the frontend client for the [`geo-360-Server`](https://github.com/smdthiranjaya/geo-360-Server) REST API.

![Geo-360 Live screenshot](https://github.com/smdthiranjaya/Geo-360/assets/37227365/ff3de2ce-1e39-40eb-b7cf-425e740eb201)

## Project Overview

Geo-360 Live fetches weather observations from the Geo-360 backend and plots them on a Leaflet map centred on Sri Lanka.

Core capabilities, as implemented in `src/`:

- **Interactive weather map.** One marker per city, using the weather icon URL returned by the API. Each marker's popup shows the city name, day or night, temperature (°C), humidity (%), air pressure (hPa), wind speed (km/h), weather description and observation time.
- **Automatic refresh.** Weather data is fetched when the page mounts and again every 5 minutes (`setInterval`, 300 000 ms).
- **Summary statistics panel.** Max, min and average of temperature, humidity, air pressure and wind speed, computed in the browser from the latest data set.
- **Email subscription form.** Users enter an email address and pick one of 15 predefined cities to subscribe to weather updates. The form posts to the backend's subscribe endpoint.

## System Architecture & Data Flow

```mermaid
flowchart LR
    user(["User's browser"])

    subgraph spa["Geo-360 React SPA"]
        direction TB
        app["App.js<br/>BrowserRouter, route '/'"]
        page["WeatherPage.js<br/>state, 5-min polling, stats"]
        stats["Stats panel<br/>max / min / avg"]
        map["MapComponent.js<br/>react-leaflet map"]
        form["Subscribe form<br/>email + city"]
        app --> page
        page --> stats
        page -->|"weatherData prop"| map
        page --> form
    end

    subgraph backend["geo-360-Server (separate repo)<br/>https://www.geo360live.tech"]
        weatherApi["GET /api/weather<br/>X-API-Key header"]
        subApi["POST /api/subscribe"]
    end

    osm[("OpenStreetMap<br/>tile servers")]
    icons[("Weather icon images<br/>URLs from weather_icons")]
    host["Azure Web App<br/>geo360live"]

    host -->|"serves static build/"| user
    user --> app
    page -->|"on mount + every 300000 ms"| weatherApi
    weatherApi -->|"JSON: data[ ].attributes"| page
    form -->|"JSON: email, city"| subApi
    map -->|"tile.openstreetmap.org/z/x/y.png"| osm
    map -->|"marker icons"| icons
```

The SPA talks only to `geo-360-Server`, OpenStreetMap tiles, and whatever image host the API names in `weather_icons`. It never calls a third-party weather API itself. Where the backend gets its weather data is defined in the `geo-360-Server` repository, not here.

### Weather data retrieval

1. When `WeatherPage` mounts, a `useEffect` hook calls `fetchWeatherData()` and starts a 5-minute interval. The interval is cleared when the component unmounts.
2. The request is `GET https://www.geo360live.tech/api/weather` with an `X-API-Key` header.
3. The response is expected to have the shape `{ data: [{ id, attributes: { ... } }] }`. Each item is mapped to a flat object:

   | API field (`attributes.*`) | Client field          |
   | -------------------------- | --------------------- |
   | `city`                     | `city`                |
   | `latitude` / `longitude`   | `lat` / `lng`         |
   | `temperature`              | `temperature`         |
   | `humidity`                 | `humidity`            |
   | `air_pressure`             | `airPressure`         |
   | `wind_speed`               | `wind_speed`          |
   | `weather_descriptions`     | `weatherDescriptions` |
   | `observation_time`         | `observationTime`     |
   | `weather_icons`            | `weatherIcons`        |
   | `is_day`                   | `isDay`               |

4. The mapped array is stored in React state (`weatherData`) and passed to `calculateStats()`, which reduces it to max/min/average values for the stats panel.
5. Errors from the request are logged to the console. On failure, the previously rendered data is kept.

### Map rendering

`src/components/MapComponent.js` renders a `react-leaflet` `MapContainer` (centre `[7.8731, 80.7718]`, zoom 8, fixed 700×700 px) with an OpenStreetMap `TileLayer`. Each record becomes a `Marker` with a custom `L.Icon` built from the API's `weather_icons` URL and a `Popup` showing that record's readings.

### Subscription

On submit, the form sends `POST https://www.geo360live.tech/api/subscribe` with the JSON body `{ "email": "...", "city": "..." }`. The result is reported to the user with a browser `alert()`, and the form is cleared on success.

### Backend dependency

All data comes from `geo-360-Server`, which is a separate repository. The backend URL and API key are **hard-coded** in `src/pages/WeatherPage.js` and are not read from environment variables. `package.json` also has a `proxy` field set to `https://www.geo360live.tech/`. Because the code calls absolute URLs, the CRA dev proxy is not used by the current requests.

## Tech Stack

| Area              | Technology                                                                                       |
| ----------------- | ------------------------------------------------------------------------------------------------ |
| UI framework      | React 18 (`react`, `react-dom` ^18.2.0); mounted with the legacy `ReactDOM.render` API            |
| Routing           | `react-router-dom` ^6.22.3 (single route: `/`)                                                   |
| Mapping           | `leaflet` ^1.9.4, `react-leaflet` ^4.2.1, OpenStreetMap tiles                                    |
| Build tooling     | Create React App, `react-scripts` ^5.0.1 (webpack, Babel, ESLint `react-app` config)              |
| Testing           | Jest via `react-scripts test`, `@testing-library/react`, `@testing-library/jest-dom`, `@testing-library/user-event` |
| Other             | `web-vitals` ^2.1.4 (`src/reportWebVitals.js` exists but is not called from `index.js`)           |
| Dev dependencies  | `@babel/core`, `@babel/preset-env`, `@babel/plugin-proposal-optional-chaining`, `webpack` ^4.42.0 |

## Deployment & CI/CD

The app is deployed as a static Create React App build (`build/`). The repository has two pipeline definitions.

```mermaid
flowchart LR
    push["git push to main"] --> gha["GitHub Actions<br/>main_bk_azure.yml"]
    push --> azp["Azure Pipelines<br/>azure-pipelines.yml"]
    gha --> b1["Node 20.x<br/>npm install, npm run build"] --> deploy["azure/webapps-deploy@v2<br/>app: geo360live, slot: production"]
    azp --> b2["Node 10.x<br/>npm install, npm run build"] --> nodeploy["Build only<br/>no deploy step"]
```

| Pipeline | File | Trigger | Steps | Deploys to |
| --- | --- | --- | --- | --- |
| GitHub Actions | `.github/workflows/main_bk_azure.yml` | Push to `main` | `actions/checkout@v2`, `actions/setup-node@v2` (Node `20.x`), `npm install`, `npm run build` with `NODE_OPTIONS=--openssl-legacy-provider` | Azure Web App `geo360live`, slot `production`, package `./build` |
| Azure Pipelines | `azure-pipelines.yml` | Push to `main` | `NodeTool@0` (Node `10.x`), `npm install`, `npm run build` on `ubuntu-latest` | None |

Notes:

- The GitHub Actions deploy step needs the repository secret `AZURE_WEBAPP_PUBLISH_PROFILE`, which is the Azure Web App publish profile.
- Neither pipeline runs `npm test`.
- The Azure Pipelines definition pins Node.js `10.x`, which `react-scripts` 5 does not support, so that build is expected to fail until the version is raised.
- The Render deployment and the `geo360live.tech` custom domain listed under [Related Links](#related-links) are configured outside this repository. No Render or DNS configuration is committed here.
- The backend (`geo-360-Server`) is deployed separately; see its repository.

## Project Structure

```
.
├── .github/workflows/
│   └── main_bk_azure.yml      # Build + deploy to Azure Web App on push to main
├── azure-pipelines.yml        # Azure DevOps build pipeline
├── public/                    # CRA static assets: index.html, manifest, icons, robots.txt
├── src/
│   ├── index.js               # Entry point; renders <App /> into #root
│   ├── App.js                 # Router with a single "/" route -> WeatherPage
│   ├── pages/
│   │   ├── WeatherPage.js     # Data fetching, polling, stats, subscription form
│   │   └── WeatherPage.css    # Page layout and styling
│   ├── components/
│   │   └── MapComponent.js    # Leaflet map, per-city markers and popups
│   ├── assets/                # logo.png, marker.gif, marker.png
│   ├── index.css, App.css     # Global styles
│   ├── setupTests.js          # Registers jest-dom matchers
│   ├── App.test.js            # Default CRA test (see note below)
│   └── reportWebVitals.js     # CRA web-vitals helper (not wired up)
└── package.json
```

## Local Development Setup

### Prerequisites

- Node.js 18 or 20 (CI builds with 20.x) and npm
- Network access to `https://www.geo360live.tech` (backend API) and OpenStreetMap tile servers

### 1. Clone and install

```bash
git clone https://github.com/smdthiranjaya/Geo-360.git
cd Geo-360
npm install
```

### 2. Environment variables

None. The application reads no `process.env` / `REACT_APP_*` variables, so no `.env` file is needed. The backend base URL and API key are constants in `src/pages/WeatherPage.js`. To point the app at a different backend (for example, a local `geo-360-Server` instance), change the URLs in that file.

### 3. Run the development server

```bash
npm start
```

Then open http://localhost:3000. The page reloads when you save changes.

If `npm start` or `npm run build` fails with `ERR_OSSL_EVP_UNSUPPORTED`, set the same flag that CI uses:

```bash
# bash / zsh
export NODE_OPTIONS=--openssl-legacy-provider
# PowerShell
$env:NODE_OPTIONS = "--openssl-legacy-provider"
```

### 4. Production build

```bash
npm run build
```

The optimized static output is written to `build/`.

### 5. Tests

```bash
npm test
```

Note: `src/App.test.js` is still the default Create React App test. It looks for a "learn react" link that the app does not render, so it fails as written.

## Related Links

| Resource                     | URL                                                    |
| ---------------------------- | ------------------------------------------------------ |
| Backend repository           | https://github.com/smdthiranjaya/geo-360-Server        |
| Backend API                  | https://www.geo360live.tech                            |
| Backend Swagger docs         | https://www.geo360live.tech/api-docs/#/                |
| Web app (custom domain)      | https://geo360live.tech/                               |
| Web app (Render)             | https://geo-360-1.onrender.com/                        |
| Demo video                   | https://www.youtube.com/watch?v=HyUKIbl_MlI            |

Student ID: COBSCCOMP4Y222P-033

## License

See [LICENSE](LICENSE).
