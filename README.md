# When is replanning a delivery route worth it?

When a road closes, a delivery vehicle can keep its stop order and drive around the closure, or make a new plan. A new plan can be faster, but it changes many stops. This project measures how much time replanning really saves on the real roads of 33 cities, and tests whether a model can predict that saving at the moment the road closes.

**The answer in four lines**

- In **74.7%** of the test cases where the closure slowed the vehicle down, a new plan saved **nothing**.
- The savings are rare but can be large: 10% of the cases hold 82% of all the time saved.
- For the same saving, a neural network needs fewer replans than a simple rule (29.2% against 35.0% of cases), but it changes about as many plans.
- Linear regression does almost as well as the network (29.4%).

**Claude Code helped write the code in this project.**

## One example

A road closes in Montreal with 16 stops left. Keeping the order takes 70.1 minutes. A new order takes 50.7 minutes, but 10 stops get a different previous stop. This is the largest saving in the test cities, not a typical case.

![Two maps of Montreal: the same stop order takes 70.1 minutes, the new order 50.7 minutes](figures/07_mistake_1.png)

## Why I chose this problem

Delivery companies such as Amazon, Swiggy, Zomato and Delhivery work in dense Indian cities like Mumbai and Pune. There, monsoon flooding or a blocked road can break a planned route while the vehicle is already on the way.

A solver such as Google OR-Tools can then make a new plan. But a new plan also changes the order of the stops, and it is not obvious that the time saved is worth it. I wanted to measure that saving first, and then test whether a model can predict it at the moment the road closes.

I also wanted the test to be realistic. So I used real OpenStreetMap roads instead of made-up maps, and tested the models on cities they had never seen.

## How it works

```mermaid
flowchart TD
    A["Real roads of a city<br/>from OpenStreetMap"] --> B["Pick 20 to 50 stops<br/>and find a good route"]
    B --> C["Drive part of the route,<br/>then close 1 to 5 road pieces"]
    C --> D["KEEP<br/>same order, drive around"]
    C --> E["REPAIR<br/>move at most 3 stops"]
    C --> F["REPLAN<br/>new order for all stops"]
    D --> G["Compare the travel times"]
    E --> G
    F --> G
    G --> H["Can a model predict the saving<br/>before replanning?"]
```

- **Detour**: the extra time if the vehicle keeps its order.
- **Saving**: the time REPLAN saves compared with KEEP.

There are 500 cases in each city, 16,500 in total. The cities were split before the main dataset was made, and the 10 test cities were opened only once, at the end.

| Group | Cities | Used for |
|---|---|---|
| Training | 18 | the models learn here |
| Validation | 5 | choosing the cut-offs |
| Test | 10 | the final results below |

## Result 1: most new plans save nothing

These are the 2,655 test cases where the closure caused a detour.

```mermaid
pie showData
    title What a new plan saves (percent of cases)
    "Nothing" : 74.7
    "Something, but under 1% of the route time" : 14.3
    "At least 1% of the route time" : 11.0
```

The average saving is 10.4 seconds per case (95% interval 7.8 to 13.3).

How often replanning helps depends on the city. This chart shows the training and validation cities:

![Share of cases where replanning saves at least 1%, from 3.6% in Osaka to 22.4% in Kuala Lumpur](figures/04_cities.png)

## Result 2: a simple rule is hard to beat

Every method had the same goal: keep 90% of the possible saving with as few replans as possible. The cut-offs were chosen on the validation cities. **On the test cities, every method missed that goal.**

| Method | Replans run | Plans changed | Saving kept | Typical error (RMSE) |
|---|---|---|---|---|
| Always repair | 0% | 15.8% | 58.4% | |
| Simple rule (detour of at least 60 s) | 24.7% | 13.1% | 82.9% | |
| Linear regression | 21.9% | 13.6% | 83.8% | 26.3 s |
| LightGBM | 24.8% | 14.9% | 85.6% | 23.4 s |
| PyTorch network | 24.9% | 14.8% | 86.3% | 20.5 s |

The table shows the version of each model that predicts the share of the detour that can be saved. Notebook 07 has all versions, with 95% intervals.

In the chart, lower and further left is better. On the left, all the methods are almost on the same line: none of them changes clearly fewer plans than the simple rule. On the right, the models run somewhat fewer replans.

![Time lost against plans changed, and against replans run, for every method](figures/07_main_chart.png)

The methods also work better in some cities than in others:

![Share of the saving kept in each test city, for the simple rule and the network](figures/07_cities.png)

## Limits

- **Replanning is already fast here.** With one vehicle and at most 50 stops, a new plan takes less than a second. So it is possible to compute it first and decide after. We did not test larger problems, where that is slower.
- **No traffic.** Travel time comes from road length and speed. Where a road has no speed tag, the speed comes from our own table by road type. These speeds are assumptions.
- **Not real deliveries.** Stops and closures are random. There are no time windows, loads or service times.
- **Cities chosen by hand**, and 10 test cities are few.
- **The map ends** 5 km from the city centre in each direction, so detours outside it are not seen.

One recent paper suggests rules for deciding when to replan. We did not find a test of such rules.

## Conclusion

In most cases, a new plan was not worth making. When a closure slowed the vehicle down, replanning saved nothing in 74.7% of the test cases. The savings that do exist are concentrated: 10% of the cases hold 82% of all the time saved.

The models helped a little in cities they had not seen. To keep 90% of the saving, the simple rule needed a new plan in 35.0% of cases and the network in 29.2%. Linear regression was almost as good, at 29.4%. The network did not clearly reduce how many plans changed, and with cut-offs fixed in advance every method missed the 90% goal.

The practical lesson is to start with the simple rule. With one vehicle, making a new plan takes less than a second, so a dispatcher can also just compute it and compare. A prediction would matter more where planning is slow, which this project did not test.

## What I would do next

- **Several vehicles.** Let vehicles share orders and take over stops from each other. Planning is harder there, so knowing when to replan could be worth more.
- **Real traffic.** Replace the fixed road speeds with speeds learned from past traffic data, so that the travel times change during the day.
- **Electric vehicles.** Add battery level and charging stops, which limit the detours a vehicle can take.
- **An interactive demo.** Build a map of Pune or Mumbai where a user clicks a road to close it, and sees KEEP, REPAIR and REPLAN side by side with the predicted saving.

## How to run

1. Install Python 3.11, then `pip install -r requirements.txt`. The project was built on Windows with an NVIDIA GPU.
2. Open the notebooks in order and run each from top to bottom. Slow results are saved in `data/`, so a second run is much quicker.

| Notebook | What it does |
|---|---|
| [`00_helpers.ipynb`](00_helpers.ipynb) | Shared functions, each with a small test |
| [`01_roads_and_one_closure.ipynb`](01_roads_and_one_closure.ipynb) | One city, one closure: how many travel times change |
| [`02_three_choices.ipynb`](02_three_choices.ipynb) | KEEP, REPAIR and REPLAN on 200 cases in one city, with all checks |
| [`03_pilot.ipynb`](03_pilot.ipynb) | 500 cases each in Hubli and Lyon, go or no-go decision |
| [`04_make_dataset.ipynb`](04_make_dataset.ipynb) | 33 cities, 500 cases each. Runs in 30-minute chunks: run it again to continue |
| [`05_simple_models.ipynb`](05_simple_models.ipynb) | Simple rule, linear regression and LightGBM |
| [`06_pytorch_model.ipynb`](06_pytorch_model.ipynb) | A small network that reads every remaining stop |
| [`07_final_results.ipynb`](07_final_results.ipynb) | The 10 test cities: savings, errors, decisions, worst mistakes, limits |

**Tools:** osmnx, OR-Tools, SciPy, pandas, scikit-learn, LightGBM, PyTorch, matplotlib.

## Data

Road data: OpenStreetMap contributors, available under the Open Database License (ODbL). Downloaded with osmnx.
