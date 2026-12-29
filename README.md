# MarketLens

**Which city deserves the next store?** MarketLens ranks 22 cities in Ecuador from real supermarket sales, shows how each score was built, and lets you challenge the weights.

[**Open the live demo**](https://market-lens-livid-rho.vercel.app) · [How the score works](docs/METHODOLOGY.md) · [Development notes](docs/DEVELOPMENT.md)

![The MarketLens overview, with Quito leading the city ranking](docs/screenshots/overview.png)

> The demo's free server sleeps when nobody is using it, so the first load can take up to a minute.

## The idea

A ranking you can't question isn't much use to someone choosing where to spend money. So MarketLens keeps every part of the score visible:

| Part of the score | Default weight | What it tells you |
|---|---|---|
| Sales per store | 40% | How busy the existing stores are |
| Transactions per store | 30% | How many purchases they handle |
| Comparable-store growth | 20% | Whether the same stores are growing, ignoring new openings |
| Category breadth | 10% | Whether demand covers many product types |

With these weights Quito leads on 88 out of 100. Weight all four equally and Daule takes over. The winner depends on what you care about, so the app lets you decide that yourself.

![Changing the weights on the analysis page](docs/screenshots/expansion-analysis.png)

## Where the AI is, and isn't

**The AI never calculates a number.** Python works out every score. Gemini only explains those results, compares two cities and answers questions, using the figures it is given. If the data can't answer something, it is told to say so.

If the AI is down, the rankings, charts and comparisons still work.

![Quito and Cuenca compared side by side](docs/screenshots/quito-vs-cuenca.png)

## How it fits together

```mermaid
flowchart LR
    A[Store sales data] --> B[Pandas pipeline]
    B --> C[City metrics]
    C --> D[FastAPI]
    D --> E[React dashboard]
    D <--> F[Gemini]
```

**Built with** Python, Pandas, FastAPI, React, Vite, Tailwind CSS, Recharts and the Gemini API.

## Run it yourself

```bash
git clone https://github.com/AshmitThakur/MarketLens.git
cd MarketLens
python -m venv .venv
.venv\Scripts\activate          # macOS or Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn backend.api.main:app --reload
```

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Then open `http://127.0.0.1:5173`. The city metrics are included, so this works without the raw data. For the AI features, copy `.env.example` to `.env` and add a Gemini key.

Run the 37 tests with `python -m unittest discover -s tests`. None of them call the real Gemini API.

## What it can't tell you

- "Sales" here means units sold, not money. The data has no prices, costs or profit.
- It knows nothing about population, rent, competitors or delivery costs.
- Scores compare these 22 cities with each other. An 88 isn't "88% good".

So it helps you decide which cities to look into first, not where to sign a lease.

## Data

The sales figures come from Kaggle's [Store Sales competition](https://www.kaggle.com/competitions/store-sales-time-series-forecasting), covering 54 stores up to August 2017. Kaggle's rules don't allow sharing the raw files, so this repo holds only the city totals.
