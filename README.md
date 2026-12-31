# TransportSense

**How much do our travel choices cost in emissions? A Haskell model and a web dashboard for comparing CO₂, NOₓ, PM10 and energy use from daily transport.**

**[Open the dashboard](https://ganath-avinash.github.io/Traffic_Emission_Haskell/scotty-web/static/)**

A team project for our Principles of Functional Languages course (February to April 2026).

## What it does

- **Haskell model:** reads transport data for 50 cities (2015–2024, eight ways of travelling) and works out emissions and energy per person per day.
- **What-if scenarios:** five ready-made policies show what changes when people switch, for example from cars to rail.
- **Trends and rankings:** linear regression written from scratch, correlations, and rankings by CO₂, low-carbon travel and energy.
- **Dashboard:** country-level figures by continent, a forecast page, and a chat assistant that answers from the loaded data. The chat needs your own free Groq key, which stays in your browser.

## How it fits together

```mermaid
flowchart LR
  A["data/eu_transport.csv"] --> B["Haskell library<br/>src/, 18 modules"]
  B --> C["Command line<br/>app/, cli/"]
  B --> D["JSON export"]
  E["scotty-web/static<br/>JSON and dashboard"] --> F["Scotty server<br/>or nginx in Docker"]
  F --> G["Browser"]
```

The model uses higher-order functions, so small emission formulas can be combined into bigger ones. See [`docs/formulas.md`](docs/formulas.md) and [`docs/architecture.md`](docs/architecture.md).

## Run it

**Dashboard with Docker**

```bash
git clone https://github.com/Ganath-Avinash/Traffic_Emission_Haskell.git
cd Traffic_Emission_Haskell
docker build -t transportsense .
docker run -p 8080:8080 transportsense     # http://localhost:8080
```

**Dashboard with Haskell** (needs [Stack](https://docs.haskellstack.org))

```bash
cd scotty-web
stack run                                  # http://localhost:3000
```

**Command-line model** (needs GHC and Cabal)

```bash
cabal run transport-emissions
```

## What is where

| Folder | Contents |
|---|---|
| `src/` | The Haskell library: loading, emissions, energy, scenarios, trends, ranking |
| `app/`, `cli/` | Command-line program and its menu |
| `csvtojson/` | Converts the CSV data to JSON |
| `scotty-web/` | Web server and the dashboard |
| `data/` | City transport data (4,000 rows) |
| `docs/`, `documentation/` | Formulas, architecture, the written paper and the slides |

## Limits

- The forecast is a straight line through past values. It shows direction, not a real prediction.
- The chat assistant is told to use only the loaded data, but a language model can still be wrong. Check numbers against the tables.

## Team

[Ganath Avinash](https://github.com/Ganath-Avinash), Kavin J S and Lohith Krishnan.

## Licence

[MIT](LICENSE)
