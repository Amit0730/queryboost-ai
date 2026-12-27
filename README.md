# QueryBoost AI

Checks SQL queries for common performance problems and explains them. The basic checks run in the browser and need no API key. With a Gemini key you also get an explanation and a rewritten query.

![A query with a score of 80 and the problems that were found](docs/screenshot.png)

## Features

**Without a key**
- A score from 0 to 100 with a reason for every deduction
- Finds `SELECT *`, a missing `WHERE`, `DISTINCT`, many `OR` conditions, `LIKE '%...'` and `ORDER BY RAND()`
- Formats queries for PostgreSQL, MySQL, SQLite and SQL Server
- An editor with SQL highlighting, example queries, and a light and dark theme

**With a Gemini key**
- An explanation of the query, in simpler words in Edu Mode
- Possible problems and suggestions
- An improved query, shown side by side with yours

The score comes from simple text rules. QueryBoost never connects to a database and does not measure real speed, so check important changes with `EXPLAIN`.

## Run it locally

You need Node.js 20.9 or newer.

```bash
git clone https://github.com/Amit0730/queryboost-ai.git
cd queryboost-ai
npm install
npm run dev
```

Open http://localhost:3000.

Create a file named `.env.local` to turn on the AI part:

```bash
GEMINI_API_KEY=your_key
```

Get a key from [Google AI Studio](https://aistudio.google.com/apikey). Never commit this file. With a key, your query is sent to Google when you click **Analyze SQL**.

Optional: `GEMINI_MODEL` picks another model. The default is `gemini-3.5-flash-lite`.

## Where to find things

| File | Contents |
| --- | --- |
| `src/lib/sqlAnalyzer.ts` | The rules, the score and the formatter |
| `src/app/api/analyze/route.ts` | The request to Gemini |
| `src/app/page.tsx` | The page |

## Built with

Next.js 16, React 19, TypeScript, Tailwind CSS, shadcn/ui, Monaco Editor, sql-formatter, Google Gen AI SDK
