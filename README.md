# PRISM Engine

PRISM helps Indian school and college students and their parents compare careers against the student's interests, family priorities and education budget.

## Try the live demo

[Open PRISM](https://prism-engine-3d2t.onrender.com). The first visit after a period of inactivity can take a minute while the free server starts.

1. Under **Try a demo family**, select **Ananya**.
2. Compare two careers and open the score breakdown for each.
3. Select **Try a what-if** and lower the education budget from ₹5 lakh to ₹3 lakh. Check what changes in the rankings.

[Share feedback in GitHub Issues](https://github.com/mahanthdu2007-hue/VIT-ZSH/issues). Tell us what helped you compare the careers, what was unclear, and what you expected at that step. Use the sample family and leave personal or financial details out of public issues.

![PRISM career recommendations and score breakdown](docs/screenshot.png)

## What it does

- Ranks up to 10 affordable careers from a catalog of 55 and shows how each earns its score out of 100.
- Shows the funding gap and potential scholarships for promising careers beyond the family's budget.
- Highlights where student and parent preferences differ and suggests a **middle path** both can consider.
- Lets families change the budget, borrowing plans or willingness to relocate in **What-If** and see why rankings change.
- Maps recommended careers to entrance exams, skill gaps and a year-by-year learning plan.

## How it works

**Affordability comes first.** The [solver](backend/app/engine/solver.py) filters study routes by education stage and estimates costs after scholarships. One SciPy mixed-integer optimization selects a route for each feasible career, balancing quality against cost within the family's budget and borrowing limit.

**Five factors add up to 100.** The [scoring code](backend/app/engine/scoring.py) assigns up to 30 points for student fit, 20 for financial fit, 20 for market demand, 15 for growth and 15 for parent alignment. The [pipeline](backend/app/engine/pipeline.py) records intermediate values so each ranking can be traced back to the inputs.

**The compromise has its own calculation.** The [middle path](backend/app/engine/conflict.py) uses Nash bargaining. Among affordable careers that beat both sides' median scores, it picks the largest product of their gains. If none qualify, it maximizes the lower of the two scores.

A text classifier estimates student interests and parent concerns. What-If reuses those estimates when rerunning the calculations. An optional language model explains the results. A [numeric check](backend/app/rag/explain.py) replaces or drops sentences containing unsupported numbers.

## Built with

Python, FastAPI, Pydantic, SciPy, React, TypeScript and Vite.

## Run it locally

From the repository root, run the [Docker build](Dockerfile). It installs the [lite dependencies](backend/requirements-lite.txt), builds the frontend and serves both the app and API on port 10000. No API keys or environment setup are required.

```sh
docker build -t prism .
docker run --rm -p 10000:10000 prism
```

Open `http://localhost:10000`, choose **Ananya** under **Try a demo family**, then lower the What-If budget from ₹5 lakh to ₹3 lakh. Compare the rankings and financial fit scores.

## Status and limitations

- The Docker demo uses keyword matching and template explanations. Rankings can differ from runs using the zero-shot classifier.
- Costs and city demand come from the bundled [data](backend/app/data). Scholarship deductions are estimates capped at 60% of the route's midpoint cost. Awards are not guaranteed.
- The [recorded benchmark](docs/BENCHMARK.md) passed 30/30 engine scenarios with fixed classifier inputs, 7/7 property checks and 3/5 full-pipeline scenarios. Ananya's What-If run missed the latency target, and Rahul's top career returned no learning steps.
