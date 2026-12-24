# Battery cooling layouts

[**Try the interactive demo**](https://omjambhale.github.io/battery-cooling/)

If you could cool four of 18 cells from above, which four would you choose?

In the default simulation, moving one cooling zone lowers the hottest cell’s peak by **5.93°C** during discharge and recharge. Switch to short bursts and those same placements tie.

This is a synthetic example for one fixed module. The results have not been tested on hardware.

## Try it in 30 seconds

1. Press **Reset**. A and B each have two blue cooling zones. Each zone covers a pair of cells.
2. Switch to **Short bursts**. Both layouts keep their positions and peak at **39.57°C**. The maximum temperature gap between cells is **12.62°C** in A and **11.50°C** in B.
3. Choose **Auto** on B. One zone moves. The burst peak drops by **0.11°C**.
4. Press **Keep layout** under B, then switch back to **Discharge & recharge**. The full-cycle peak for B has risen by **5.93°C**.

| Fixed placement | Discharge & recharge | Short bursts |
| --- | ---: | ---: |
| A at startup | 44.00°C | 39.57°C |
| B at startup | **38.07°C** | 39.57°C |
| B after Auto on short bursts | 44.00°C | **39.46°C** |

Each row uses the same placement under both loads. A small gain on one load can come at a much larger cost on the other.

## Explore the module

- **Cooling zones** changes the number of cooled pairs in both layouts, from zero to nine. Side cooling stays on.
- **Manual** lets you select a blue pair, then an uncooled pair in the same layout. Select the first pair again to cancel. On a phone, use the expand button for a larger view.
- **Auto** searches placements for the selected load and zone count. It picks the lowest simulated peak, breaking ties with the smallest maximum cell gap. Changing the load can move zones. **Keep layout** saves the current positions as Manual. Choosing **Manual** directly restores your previous manual placement.
- **Play** follows the hottest cell over time. Drag across the chart or use the arrow keys. **Gap now** is the hottest cell temperature minus the coolest at that instant.
- **Show peaks** returns each diagram to its own peak time. **Max gap** is the largest simultaneous difference over the whole run, which can occur at a different time.

## Find layouts

The nine pairs can each have top cooling on or off, giving **512 placements**. The search checks both loads against your limits for peak temperature, maximum gap and number of zones. Applying a match sets B’s placement and the zone count for both layouts.

With the default limits of 41°C, a 13°C gap and four zones, **29 layouts** qualify. Select **More heat · Less cooling** under **More options** and **none** qualify.

The optional 2°C filter requires a peak at least 2°C below side cooling alone on each load, without increasing the maximum gap. The strictest filter repeats the checks across eight variations in heat generation and cooling strength. The chart shows the typical case.

## Model and limits

The module has three columns of six cells. Each 280 Ah cell has a single temperature. Heat generation varies with current and state of charge. A blue zone increases heat exchange with the coolant for two cells. The model updates every five seconds from a starting temperature of 21°C with a fixed coolant inlet at 26°C.

| Load | Starting charge | Synthetic current profile |
| --- | ---: | --- |
| Discharge & recharge | 90% | 50 minutes discharging, then 50 minutes charging at 224 A |
| Short bursts | 100% | Three rounds of five minutes at 246.4 A and ten minutes at rest |

The model omits heat transfer between cells, gradients within a cell and coolant warming. A few cells determine the extremes, so moving a zone can change individual cell temperatures while leaving both headline values unchanged.

A separate calculation reproduced the peak, peak time, hottest cell and maximum gap across **16,384 simulated cases** (512 placements × 2 loads × 2 examples × 8 variations). This checks the arithmetic. It does not establish real-world performance.

## Run locally

Download [`index.html`](./index.html) and open it in a browser with JavaScript enabled. The simulation and graphics run offline in that single file.

## Module reference

The 18-cell module and side and top cooling concept draw on Robert Gray, Jack Tremlett, Edward Chappell and Christopher Vagg (2026), [*Stationary energy storage battery pack: CCCV and drive cycle data*](https://doi.org/10.5281/zenodo.20816912), University of Bath, Zenodo v1, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The demo uses its own synthetic loads, cooling patterns and temperatures. It includes no measured traces. The licence above applies to the reference dataset.
