# When is replanning a delivery route worth it?

When a road closes, a delivery vehicle can keep its stop order and drive around the closure, or plan a new order. A new plan can be faster, but it changes many stops. This project measures how much time replanning really saves, and trains a model to predict that saving at the moment a road closes. It is tested on cities the model has not seen.

One recent paper suggests rules for deciding when to replan. We did not find a test of such rules.

**Claude Code helped write the code in this project.**

## Why I chose this problem

Pratham writes this.

## How to run

1. Install Python 3.11, then `pip install -r requirements.txt`.
2. Open the notebooks in order and run each from top to bottom.

| Notebook | What it does | Status |
|---|---|---|
| `00_helpers.ipynb` | Shared functions, each with a small test | done |
| `01_roads_and_one_closure.ipynb` | One city, one closure: how many travel times change | done |
| `02_three_choices.ipynb` | KEEP, REPAIR and REPLAN on 200 cases in one city, with all checks | done |
| `03_pilot.ipynb` | 500 cases each in Hubli and Lyon, go or no-go decision | done |
| `04_make_dataset.ipynb` | 33 cities, 500 cases each. Runs in 30-minute chunks: run it again to continue | done |
| `05_simple_models.ipynb` | Simple rule, linear regression and LightGBM, compared on the validation cities | done |
| `06_pytorch_model.ipynb` | A small PyTorch network that reads every remaining stop, compared with the simple models | done |
| `07_final_results.ipynb` | The 10 test cities, opened once: savings, errors, decisions, worst mistakes, limits | done |

## Main results

10 test cities, 2,655 cases where the closure caused a detour. Brackets are 95% intervals from resampling cities.

- Replanning saved nothing in 74.7% of these cases (72.5 to 77.2), and at least 1% of the remaining route time in 11.0% (9.5 to 12.7).
- The average saving was 10.4 s per case (7.8 to 13.3). 10% of the cases held 82% of all the saving.

Cut-offs were chosen on the validation cities, to keep 90% of the saving. On the test cities every method kept less than that.

| Method | Replans run | Plans changed | Saving kept | Typical error (RMSE) |
|---|---|---|---|---|
| Always repair | 0% | 15.8% | 58.4% | |
| Simple rule (detour of at least 60 s) | 24.7% | 13.1% | 82.9% | |
| Linear regression (share) | 21.9% | 13.6% | 83.8% | 26.3 s |
| LightGBM (share) | 24.8% | 14.9% | 85.6% | 23.4 s |
| PyTorch network | 24.9% | 14.8% | 86.3% | 20.5 s |

When every method has to keep the same 90% of the saving, the network needs fewer replans than the simple rule (29.2% against 35.0% of cases), but changes about as many plans (16.6% against 16.7%).

![Time lost against plans changed and replans run](figures/07_main_chart.png)

## Limits

- Travel time is free-flow, from road length and speed. There is no live traffic.
- Most roads have no speed tag, so their speed comes from our own table by road type. These speeds are assumptions.
- The map ends 5 km from the city centre in each direction, so detours outside it are not seen.
- With one vehicle and at most 50 stops, computing a new plan takes less than a second. So it is possible to compute it first and decide after. We did not test larger problems, where that is slower.

## Conclusion

Pratham writes this.

## What I would do next

Pratham writes this.

## Data

Road data: OpenStreetMap contributors, available under the Open Database License (ODbL). Downloaded with osmnx.
