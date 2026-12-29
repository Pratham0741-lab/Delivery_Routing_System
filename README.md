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

## Limits so far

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
