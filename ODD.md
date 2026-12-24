# Heatwave fires, 1941 and 2021: a model description following OMF's ODD protocol

Author: Thomas Tuoti. Model version 1.0.0, revision 1, NetLogo 7.0.4. Model file: `heatwave-fires.nlogox`; its code is also in `src/code.nls` (the move tables are generated into the model file). Repository: <https://github.com/well-noted/heatwave-fires-abm>.

This model description follows the full level of OMF's ODD protocol, a standard format for describing models (the standard is a draft dated 1 November 2026 with no DOI yet; it builds on the ODD protocol of Grimm et al. 2020). The description is comprised of seven elements. The first three provide an Overview of the model's purpose, questions, validation criteria, state variables, processes, and scales. The 4th element, Design Concepts, lists important concepts underlying the model's design; it is meant to make sure these concepts are addressed explicitly. The remaining three elements include the Details about the model's initialization, input data representing external drivers, and the details of the submodels implementing the model's processes; they are meant to provide full transparency and enable replicability.

**Terms.** *Input data* means external files of drivers that change over time. *Parameters* means the settings on the Interface (sliders, choosers, switches, and one input box).

**This is a teaching and research model, not a fire forecast.** It is not for planning or for any decision about real fires.

## 1. Purpose and patterns

### Purpose

The model is for understanding and teaching, not prediction.

In July 1941 and in June 2021, record heatwaves struck southwest British Columbia. Lightning after the 1941 heat lit hundreds of fires around Vancouver, and a cool, wet turn put them out. After the 2021 heat the weather stayed hot and dry, and the Lytton Creek fire grew to more than 80,000 ha (Anderson and Chartrand 2026, pp. 4 and 9).

The model asks how much of that contrast the weather after the heat explains. It spreads fire on real ground under each summer's weather and under swaps (splices) of the two.

### Patterns and criteria

Each claim was fixed before its run. The outcomes below are those the model's Info tab reports; numbers marked "recomputed" can be recomputed from the run tables in `analysis/data/` by `analysis/heatwave-fires-analysis.ipynb`.

| Pattern or claim | Outcome |
|---|---|
| The spread code reproduces the 18 test grids of a separate reference program exactly, and 15 published test cases of the Fire Behavior Prediction System (GLC-X-10: net wind, buildup effect, and rate of spread) to the printed digits | Met. Of these, the repository holds one grid (flat ground, steady wind); the notebook rechecks its arrival times along the wind's line. |
| On the North Shore, 2021 weather burns at least 5 times as much as 1941 weather from the same 22 starts | **Failed, in the opposite direction.** Median 5798 ha under 1941 weather, 2356 ha under 2021 weather; median seed-by-seed ratio 0.40 (20 seeds, recomputed). |
| The same, with each window's own hottest day as day 0 | Failed: 3979 ha and 2806 ha, ratio 0.71 (recomputed). |
| The same, with temperatures and rain from the Vancouver airport's daily records | Failed: 9966 ha and 8362 ha, ratio 0.85 (recomputed). |
| A third check with NOAA's 20th Century Reanalysis | Not run: that series ends in 2015. |
| Splices of the two weathers, as a share of the full 2021 area | 1941 up to day 0, then 2021: 1.080. 2021 up to day 0, then 1941: 2.331 (recomputed). |
| The Lytton Creek fire's mapped perimeter (83,607 ha) | On the 2026 fuel grid the run burned 8887 ha, only 29 ha of it inside the perimeter (recomputed). **Does not fit.** These fuels record the ground after the fire, so they are not the fuels that burned: the origin can't burn on them, and 27% of the perimeter can't burn. Most of the perimeter is still mapped as fuel, so why the run stays so small is not established. On the 2014b pre-fire grid (not distributed) the Info reports 148,504 ha (1.78 times the mapped area), 71,297 ha of the perimeter burned (85%), an overlap of 0.61, and the village reached 1.4 hours after the start. |
| Initial attack catches less in 2021's weather than in 1941's | **Failed, in the opposite direction.** Under 1941 weather at least one fire was caught in every seed (median 14% of fires). Under 2021 weather every fire was caught in 13 of 20 seeds (median 100%) (recomputed). |

Further patterns:

- **The weather data.** ERA5 gives a warmer day 0 on the North Shore in 1941 (daily maximum 33.4 °C) than in 2021 (29.5 °C). It does not give the cool, wet coast that the newspapers describe for 1941: it has only about 1.4 mm of rain over days +2 to +4. Day 0 is set by Lytton's hottest day (June 29, 2021), while the coast's 2021 heat peaked June 26 to 28.
- **ERA5 against stations.** At Lytton, the station's daily mean temperature averages about 7 °C above ERA5's in 2021.
- **1941 fire sizes.** Anderson and Chartrand (2026, p. 9) give fire sizes on the scale of thousands of acres. In the 20 runs under 1941 weather, the median of the largest fire is 840 ha (about 2,100 acres) and the median of the median fire is 201 ha. The BC Wildfire Service's records hold six 1941 polygons in the North Shore window, of 3 to 434 ha (`data/north-shore/fires-1941.csv`), far less in total than the model burns. The reason for the difference is not established; the records and the model's lightning starts do not measure the same thing.
- **Determinism.** With `fixed-seed?` on, the same seed and settings give the same run.

The finding about the two summers concerns these weather series and this model. It is not a verdict on history.

## 2. Entities, state variables, and scales

### Entities

- **Patches:** cells of real ground, 100 m square.
- **Fires:** records in a list held by the observer, one per ignition. They are not agents.
- **Sparks:** turtles (breed `sparks`) that only mark an ignition on the view.
- **The observer:** the time line, the hourly weather and fire-weather codes, the spread's priority queue, and the tallies.

There are no decision-making agents.

### State variables: patches

"Static" means fixed after `setup`. Ranges for elevation and slope are those of the two shipped windows.

| Variable | Meaning | Units | Dynamic or static | Type | Range |
|---|---|---|---|---|---|
| `elev` | Mean elevation of the patch | m | static | real | -0.7 to 1838 (North Shore); 116 to 2609 (Lytton) |
| `zx`, `zy` | Terrain gradient east and north | m/m | static | real | slope 0 to 219% |
| `fuel-code` | Code of the national fuel grid | code | static | integer | 1 to 675 |
| `fbp-name` | Fire Behavior Prediction (FBP) fuel type | -- | static | string | C-1 to C-5, C-7, D-1, O-1a, M-1, M-2, non-fuel, water |
| `a-coef`, `b-coef`, `c-coef` | Constants of the rate-of-spread curve | m/min, --, -- | static | real | as in `load-fuel-table` |
| `q-coef`, `bui0` | Constants of the buildup effect | --, code | static | real | as in `load-fuel-table` |
| `pc-coef` | Percent conifer of mixedwood; -1 otherwise | % | static | integer | -1, 15 to 75 |
| `burns?` | Whether fire can enter or cross | -- | static, except that a caught fire's burned patches become false | boolean | true, false |
| `fire-1941` | Id of a mapped 1941 fire (display only) | id | static | integer | 0 (none) to 8 |
| `perimeter?` | Inside the mapped 2021 perimeter (display and measures) | -- | static | boolean | true, false |
| `lc` | ESA WorldCover class (measures only) | code | static | integer | 10 to 100 |
| `pnum` | Patch number, row by row from the northwest corner | -- | static | integer | 0 to cells - 1 |
| `best` | Earliest tentative arrival | min | dynamic | real | -1 (none) or 0 and up |
| `settled?` | Burned; its arrival time is final | -- | dynamic | boolean | true, false |
| `arrival` | Time fire arrived | min | dynamic | real | -1 (never) or 0 and up |
| `owner` | Fire that reached the patch | id | dynamic | integer | 0 (none) and up |
| `st-seg` | Hour for which the cached spread values hold | h | dynamic | integer | -1 to 359 |
| `st-ros`, `st-bros` | Head and back rate of spread that hour | m/min | dynamic | real | above 0 on fuel |
| `st-lb` | Length-to-breadth ratio of the ellipse | -- | dynamic | real | 1 and up |
| `st-hx`, `st-hy` | Unit vector of the head direction | -- | dynamic | real | -1 to 1 |
| `st-wsv` | Net wind speed, including the slope's equivalent | km/h | dynamic | real | 0 and up |
| `shade` | Declared; set to 0 and not used | -- | static | integer | 0 |

### State variables: fires

Each element of the list `fires` holds, in order:

| Field | Meaning | Units | Dynamic or static | Type | Range |
|---|---|---|---|---|---|
| start | Start time from the run's start | min | static | integer | 0 and up |
| patch number | Where it starts | -- | static | integer | 0 to cells - 1 |
| id | Fire number | -- | static | integer | 1 and up |
| held? | Whether it started burning | -- | static | boolean | true, false |
| label | Kind of ignition | -- | static | string | "1941 lightning", "2021 Lytton start", "clicked" |
| checked? | Crews have reached it | -- | dynamic | boolean | true, false |
| caught? | Crews have caught it | -- | dynamic | boolean | true, false |
| moved | Distance the start was moved to reach fuel | m | static | real | 0 and up |

The area each fire has burned is kept in `area-by-fire` (patches, which equal hectares).

### State variables: the observer

| Variable | Meaning | Units | Dynamic or static | Type | Range |
|---|---|---|---|---|---|
| `place-name`, `cell-size`, `world-w`, `world-h`, `n-cells` | The window and its grid | --, m, patches | static | string, integer | cell size 100 |
| `run-hours` | Length of a run | h | static | integer | 360 |
| `year-a`, `year-b` | Weather year up to day 0 and after it | year | static | integer | 1941, 2021 |
| `h-temp`, `h-rh` | Temperature and relative humidity, one value per run hour | °C, % | static after `setup` | list of real | RH up to 100 |
| `h-u`, `h-v`, `h-wind` | Wind toward the east, toward the north, and speed | km/h | static after `setup` | list of real | -- |
| `h-rain` | Rain in the hour | mm | static after `setup` | list of real | 0 and up |
| `h-ffmc`, `h-dmc`, `h-dc` | Fuel moisture codes | code | static after `setup` | list of real | FFMC up to 101; DMC and DC 0 and up |
| `h-isi`, `h-bui`, `h-fwi` | Spread, buildup, and fire weather indices | index | static after `setup` | list of real | 0 and up |
| `h-ff` | Fine fuel moisture function of FFMC | -- | static after `setup` | list of real | above 0 |
| `fwi-1941`, `fwi-2021` | Each summer's fire weather index, for the plot | index | static after `setup` | list of real | 0 and up |
| `heap` | Priority queue of (arrival time, patch number) | min | dynamic | list | -- |
| `moves` | The step directions in use | m, -- | static | list | 8, 16, or 32 entries |
| `fires`, `next-fire-id`, `area-by-fire` | Fire records, next id, burned area per fire | --, ha | dynamic | list, integer | up to 999 fires |
| `buckets`, `burned-count` | Patches burned in each hour; total burned | patches | dynamic | list, integer | 0 and up |
| `burned-ha`, `active-fires`, `largest-fire-ha`, `held-count`, `caught-count` | Tallies for monitors and plots | ha, fires | dynamic | integer | 0 and up |
| `now-text`, `now-day`, `now-temp`, `now-rh`, `now-wind`, `now-rain`, `now-ffmc`, `now-dmc`, `now-dc`, `now-isi`, `now-bui`, `now-fwi` | The current hour, for the monitors | as above | dynamic | string, real | day -2 to +13 |
| `fuel-source-used` | Which fuel grid was read | -- | static | string | 2026 or 2014b grid |
| `cf-grass` | Grass curing factor | -- | static | real | 0 and up |

Other globals declared in the code are `day0-text`, `bui-branch-hours` (run hours in which DMC was above 0.4 DC, the second branch of the buildup index, summed over the three weather passes of `setup`), `seg-mode` and `seg-starts` (how time is cut into weather segments; `seg-mode` is "hourly" except in tests), and `fixture-out` (test output).

### Scales

- **Space.** North Shore: 438 by 269 patches, 43.8 by 26.9 km, the mountains above Vancouver from Howe Sound to Indian Arm. Lytton: 652 by 427 patches, 65.2 by 42.7 km, the canyon around the village. Both use WGS 84 / UTM zone 10N. The world does not wrap. It takes the size of the place's files.
- **Time.** One tick is one hour. A run is 360 ticks: 15 days, from 00:00 on day -2 to the end of day +12, in local standard time (UTC - 8). Day 0 is the hottest day.
- **Within a tick,** fire arrival is continuous in minutes.
- **Before the run,** the fire-weather codes are computed hour by hour from April 1.

## 3. Process overview and scheduling

### `setup`

`setup` runs these in order:

1. If `fixed-seed?` is on, set the random seed to `seed`.
2. `load-world`: read elevation, then fuels (`read-fuels`), the 1941 fire grid, land cover, and, at Lytton, the 2021 perimeter; then `horn-gradient`.
3. `load-fuel-table`.
4. `build-fire-weather`.
5. `reset-spread`.
6. `place-ignitions`, which calls `add-fire`.
7. `draw-place`.
8. `reset-ticks`, then `update-tallies`.

### `go`

Each call advances one hour and does nothing once 360 ticks have passed.

1. `check-initial-attack`, only if `suppression?` is on. After a catch it calls `rebuild-frontier`.
2. `advance-to`, up to the end of the hour. It takes entries from the priority queue in order of arrival time, ties broken by patch number. Each patch not yet settled is settled, and `relax-from` then finds the arrival times at its neighbors, using `arrival-through`, `move-time`, `fbp-state`, and `rate-toward`.
3. `tick`.
4. `update-tallies`.
5. `paint-fire`.

Updating is asynchronous: each patch's arrival is used at once by later patches in the queue. Initial attack comes first so that a caught fire spreads no further in that hour.

### Other buttons

`go 1 hour` calls `go` once, and `go 1 day` calls it 24 times. The `light a fire by clicking` button calls `light-by-click`, which starts a fire at the current hour where the mouse is pressed.

## 4. Design concepts

- **Basic principles.** The Canadian FBP System's surface rate of spread (ST-X-3, with the revisions of GLC-X-10), driven by the codes of the Fire Weather Index (FWI) System; the elliptical fire shape of GLC-X-10 eq. 94; and minimum travel time on the grid (Finney 2002): fire reaches each patch by whichever route gets there first.
- **Emergence.** Fire shapes, sizes, and total burned area emerge from local fuels, terrain, and weather. Nothing imposes them.
- **Adaptation, objectives, learning, prediction, and sensing.** Not used. No entity makes decisions.
- **Interaction.** Fires interact only through the ground: a patch burns once, by whichever fire reaches it first. A patch passes fire to patches up to a few cells away along the chosen directions.
- **Stochasticity.** Only the places of the 1941 lightning starts affect the results. They are drawn at `setup`. With `fixed-seed?` off, the default, each `setup` uses a new seed. Spread is deterministic. NetLogo's random order of `ask` and the random color and heading of new turtles do not change any result; `lytton-metrics` is wrapped so that it leaves the random stream untouched.
- **Collectives.** None.
- **Observation.** Monitors: time, temperature, relative humidity, wind, rain, FFMC, ISI, DMC, DC, BUI, FWI, burned area (ha), active fires (fires that reached a new patch in about the last five hours), largest fire (ha), fires that held, and fires caught. Plots: the fire weather index of both summers lined up on day 0; temperature and humidity; and burned area. The view shows fuels, elevation, or the mapped fires, with burning ground in orange (this hour) and red (the last six hours) and burned ground in charcoal brown. The BehaviorSpace experiments record, at the end of a run, `rng-probe`, `burned-ha`, `held-count`, `caught-count`, `largest-fire-ha`, `median-fire-ha`, `stopped-share`, `fire-sizes`, `grid-digest`, `bui-branch-hours`, `lytton-metrics`, the highest FWI of each summer, and `fuel-source-used`.

## 5. Initialization

### The ground

The world is resized to the place's grids. Fuel codes are mapped to FBP fuel types by `load-fuel-table`. Codes 625, 650, and 675 are green (summer) mixedwood, M-2, with 25, 50, and 75% conifer. Codes 11 and 13 are D-1; code 13 burns only if `code-13-burns?` is on. All patches start unburned.

### Fire-weather codes

The codes start with the first weather row of April 1 (00:00 UTC) at FFMC 85, DMC 6, and DC 15, the standard start of Van Wagner and Pickett (1985, p. 9). They run hourly to the end of the run on the chosen summer's weather. In a splice, the first year's weather is used to the end of day 0 and the second year's after it, matched by run hour; the codes carry over.

Day 0 is July 16, 1941 and June 29, 2021 by default. With `day-0` set to each window's own peak, it is July 17, 1941 and June 28, 2021 on the North Shore, and July 17, 1941 and June 29, 2021 at Lytton.

### Ignitions

- **1941 lightning:** `lightning-count` different patches drawn at random from the burnable patches, all starting at 20:00 local on day +1. The same count applies in either window. With each window's own day 0, the 1941 starts move a day later, to the evening of July 18.
- **2021 Lytton start** (Lytton only): the recorded origin (`data/lytton/ignition-2021.csv`), at 16:00 local on day +1 (June 30). The record gives the date only; the hour is an assumption.
- **None:** the user lights fires by clicking.

A start on ground that can't burn moves to the nearest patch that can. On the 2026 grid the Lytton origin moves 300 m. A fire holds only if the FFMC of its starting hour is at least `hold-ffmc`; a fire that does not hold never starts.

### Parameters

"Modeler's choice" means no record gives a reason for the value.

| Name | Definition | Unit | Default | Range | How selected |
|---|---|---|---|---|---|
| `place` | Which window | -- | North Shore (1941 fires) | North Shore (1941 fires), Lytton (2021 fire) | the two places of the question; default is modeler's choice |
| `weather` | Which summer's weather, or a splice | -- | 2021 | 2021, 1941, 1941 then 2021, 2021 then 1941 | the question's comparisons; default is modeler's choice |
| `weather-source` | Reanalysis, or station-scaled weather | -- | ERA5 | ERA5, station records | ERA5 covers both years on one basis; station records are a check |
| `day-0` | How the hottest day is set | -- | the design's (Lytton's peak) | that, or each window's own peak | default is modeler's choice; the other is a check |
| `ignitions` | Which starts | -- | 1941 lightning | 1941 lightning, 2021 Lytton start, both, none (click your own) | the question's cases |
| `lightning-count` | Number of 1941 lightning starts | fires | 22 | 0 to 120 | flare-ups counted on the North Shore by the newspapers (Anderson and Chartrand 2026, Fig. 4) |
| `hold-ffmc` | FFMC needed for a start to hold | code | 80 | 0 to 100 | assumption; modeler's choice |
| `fuel-source` | Which national fuel grid | -- | 2026 grid | 2026 grid, 2014b pre-fire grid (internal) | only the 2026 grid can be distributed |
| `internal-data-folder` | Folder holding a user's own 2014b grid | -- | internal-data | any path | modeler's choice |
| `code-13-burns?` | Treat code 13 as D-1 | -- | on | on, off | modeler's choice |
| `grass-curing` | Degree of grass curing | % | 80 | 0 to 100, step 5 | assumption; modeler's choice |
| `neighborhood` | Number of step directions | -- | 16 | 8, 16, 32 | modeler's choice |
| `suppression?` | Initial attack | -- | off | on, off | off unless firefighting is being studied |
| `attack-hours` | Hours from start until crews arrive | h | 4 | 1 to 24 | assumption; modeler's choice |
| `catch-ha` | Largest fire crews can catch | ha | 4 | 0 to 100 | assumption; modeler's choice |
| `seed` | Random seed, used when `fixed-seed?` is on | -- | 1 | 1 to 1000 | modeler's choice |
| `fixed-seed?` | Repeat the same draws | -- | off | on, off | modeler's choice |
| `no-slope?` | Remove the effect of slope | -- | off | on, off | for taking the model apart |
| `no-wind?` | Remove the wind from spread | -- | off | on, off | for taking the model apart |
| `no-drought-memory?` | Fix the buildup index at its April 1 value | -- | off | on, off | for taking the model apart |
| `background` | What the view shows; no effect on results | -- | fuels | fuels, elevation, 1941 fires and the 2021 perimeter | modeler's choice |

The fuel constants (`fuel-table`) and the FWI System's constants are those of the reports cited in element 7.

### Experiments

The model file holds 29 BehaviorSpace experiments. The North Shore experiments use seeds 1 to 20; the Lytton ones are single deterministic runs. Run tables are shipped for `h5b-lytton`, `h6-1941` (1941 weather), `h7-2021` (2021 weather), `h7b-1941`, `h7b-2021`, `h7c-1941`, `h7c-2021`, `h8-1941-then-2021`, `h8-2021-then-1941`, `h11-supp-1941`, and `h11-supp-2021`. No results are reported here for the three `sens13-` experiments (code 13 not burning) or the `determinism-` experiments. The experiments beginning `r14-` need the 2014b grid.

## 6. Input data

The only driver that changes over time is the hourly weather. The other files set the initial state or are used to judge the model. Each data file in `data/` has a `.dictionary.toml` giving its source, license, and known error.

**Driver**

- `data/weather/era5-north-shore-1941-hourly.csv`, `data/weather/era5-north-shore-2021-hourly.csv`, `data/weather/era5-lytton-1941-hourly.csv`, `data/weather/era5-lytton-2021-hourly.csv`: ERA5 reanalysis (Hersbach et al. 2020), April 1 to August 31 in UTC hours: temperature, dewpoint, relative humidity, wind, and rain, as area-weighted means over each window. CC BY 4.0; contains modified Copernicus Climate Change Service information.
- `data/weather/stations-north-shore-1941-hourly.csv`, `data/weather/stations-north-shore-2021-hourly.csv`, `data/weather/stations-lytton-1941-hourly.csv`, `data/weather/stations-lytton-2021-hourly.csv`: used with `weather-source` "station records". ERA5's hourly temperatures are rescaled to a station's daily minimum and maximum, and the station's daily rain is shared over ERA5's rainy hours. Wind stays ERA5's. North Shore uses the Vancouver airport; Lytton uses stations at Lytton. Days missing at a station keep ERA5's values. Environment and Climate Change Canada data.

**Initial state** (one folder per place)

- `elevation.asc`: Copernicus DEM GLO-30, mean per patch. It is a surface model, so in forest it follows the canopy.
- `fuels.asc`: Natural Resources Canada's national FBP fuel type layer, 2026 edition, majority per patch. It includes burned areas to 2025.
- `landcover.asc`: ESA WorldCover 2021.
- `fires-1941.asc` and `fires-1941.csv`: BC Wildfire Service historical perimeters.
- `data/lytton/perimeter-2021.asc` and `data/lytton/ignition-2021.csv`: BC Wildfire Service.

**The 2014b pre-fire grid** (Canadian Forest Service, 250 m) is under an agreement that allows internal use only and is **not in the repository**; only its description is (`data/north-shore/fuels-2014b.dictionary.toml`, `data/lytton/fuels-2014b.dictionary.toml`). If it is chosen and not found, the model reads the 2026 grid and `fuel-source-used` says so.

**Judging only:** `data/weather/stations-daily.csv` (station observations).

### Data and the CARE Principles

The model uses data about Indigenous lands: the fuel, elevation, weather, and fire-perimeter data cover reserve lands and traditional territories of the Nlaka’pamux around Lytton, and of the Sḵwx̱wú7mesh (Squamish), Tsleil-Waututh, and xʷməθkʷəy̓əm (Musqueam) on the North Shore and Burrard Inlet. Indigenous Services Canada's First Nations Location points are used only to name communities in the model's Info; they do not enter the simulation. The grids only place and spread fire. No community-specific or traditional knowledge is used, no territory or boundary is drawn, nothing in the model speaks for any nation, and its results are not findings about any community. The Info section "Indigenous data and the land" gives the full statement and sources. It follows the CARE Principles for Indigenous Data Governance (Carroll et al. 2020, *Data Science Journal* 19: 43, doi:10.5334/dsj-2020-043).

## 7. Submodels

### `load-world` and `read-fuels`

Read the grids described in element 6 into the patches, then call `horn-gradient`.

### `horn-gradient`

Horn's (1981) weighted differences over the eight neighbors give the gradient. With neighbors named by compass direction and *s* = 100 m:

- `zx` = ((NE + 2E + SE) - (NW + 2W + SW)) / 8*s*
- `zy` = ((NW + 2N + NE) - (SW + 2S + SE)) / 8*s*

A neighbor outside the window takes the center patch's elevation.

### `load-fuel-table`

Gives each patch its fuel type and constants from `fuel-table` (ST-X-3, p. 60).

| Type | a | b | c | q | BUI0 |
|---|---|---|---|---|---|
| C-1 | 90 | 0.0649 | 4.5 | 0.90 | 72 |
| C-2 | 110 | 0.0282 | 1.5 | 0.70 | 64 |
| C-3 | 110 | 0.0444 | 3.0 | 0.75 | 62 |
| C-4 | 110 | 0.0293 | 1.5 | 0.80 | 66 |
| C-5 | 30 | 0.0697 | 4.0 | 0.80 | 56 |
| C-7 | 45 | 0.0305 | 2.0 | 0.85 | 106 |
| D-1 | 30 | 0.0232 | 1.6 | 0.90 | 32 |
| O-1a | 190 | 0.0310 | 1.4 | 1.00 | 1 |
| M-1, M-2 | from C-2 and D-1 | | | 0.80 | 50 |

Water and non-fuel do not burn. When the 2014b grid is used, its one mixedwood class is run as M-2 with 50% conifer; urban ground and wetland do not burn.

### `build-fire-weather`

`fwi-series` computes the FWI System hour by hour (`hourly-ffmc`, `dmc-of`, `dc-of`, `bui-of`, `fwi-of`, `ff-of`).

- **FFMC, hourly:** Van Wagner (1977, PS-X-69), eqs. 1 to 6.
- **Rain on FFMC:** Van Wagner (1987, FTR 35), eqs. 12 and 13 on the moisture content, each hour. The first 0.5 mm of each local day is taken as caught by the canopy. Applying that threshold to hourly data is the model's assumption.
- **At noon local standard time:** DMC by FTR 35 eqs. 16 to 19 with the day-length values of Table 2; DC by eqs. 22 to 26 with Table 3. Both use the rain since the previous noon. Van Wagner and Pickett's (1985, FTR 33) restrictions apply: temperature at least -1.1 °C for DMC and -2.8 °C for DC, and no negative values.
- **BUI:** FTR 33 eqs. 27a and 27b.
- **ISI:** 0.208 · exp(0.05039 W) · f(F), where W is the wind speed in km/h, f(F) = 91.9 exp(-0.1386 m) (1 + m^5.31 / 4.93×10⁷), and m = 147.2 (101 - F) / (59.5 + F), with F the FFMC.
- **FWI:** FTR 35 eqs. 38a, 38b, 39, and 40.

`run-start-row` finds the weather row of 00:00 local on day -2. With `no-drought-memory?` on, the buildup index used for spread is fixed at its value for DMC 6 and DC 15. With `no-wind?` on, the wind used for spread is zero.

### `reset-spread`

Clears the queue, the fire list, the tallies, and every patch's burn state.

### `place-ignitions` and `add-fire`

Place the starts as described in element 5. `add-fire` uses `burnable-near` (nearest patch that can burn; ties to the lowest patch number), puts a fire that holds into the queue, and adds a spark as a marker.

### `draw-place`

Colors the view by `background`.

### `check-initial-attack` and `rebuild-frontier`

Each fire that held is checked once, `attack-hours` after it starts. If its burned area is then at most `catch-ha`, it is caught: its burned patches no longer pass fire and block other fires too. `rebuild-frontier` drops every unsettled patch's tentative arrival and recomputes it from the settled patches of the remaining fires, in patch-number order, and from fires not yet started.

### `advance-to`

Settles, in order of (arrival time, patch number), every patch whose tentative arrival is earlier than the end of the hour. The queue is a binary heap (`heap-push`, `heap-pop`).

### `relax-from`

From a newly settled patch, looks along each direction. A step is allowed if the target is inside the window, not yet burned, and every cell the step crosses can burn. If the arrival by this step is earlier than the target's best so far, the target takes that time and the same fire.

With 8 directions the steps go to the eight neighbors. 16 adds the knight's moves (such as 1 cell east and 2 north). 32 adds steps such as (1, 3) and (2, 3). Each step has a length in meters, a unit direction, and a list of the cells it crosses, with weights (`moves-8`, `moves-16`, `moves-32` in the model file). For the 8- and 16-direction sets all weights are equal.

### `arrival-through` and `move-time`

For a step in weather hour *k*, the time in minutes is

*τ* = (Σ *wᵢ* / *Rᵢ*) / *D* × *L*

where *Rᵢ* is the rate of spread in crossed cell *i* in the step's direction, *wᵢ* its weight, *D* the sum of the weights, and *L* the step's length. If the step is not finished when the hour ends, the fraction left is timed at the next hour's rates, and so on. After the last hour, its rates continue.

### `fbp-state`

Computes a patch's head rate, back rate, and ellipse for one hour, once per patch per hour.

1. **Rate at a given ISI** (`rsi-patch`): RSI = a (1 - e^(-b·ISI))^c. Grass is multiplied by the curing factor (`curing-factor`; GLC-X-10 eqs. 35a and 35b): 0.005 (e^(0.061C) - 1) for curing C below 58.8%, else 0.176 + 0.02 (C - 58.8). Mixedwood blends C-2 and D-1 by percent conifer, *p*: (p/100) RSI(C-2) + (1 - p/100) RSI(D-1) for M-1, with the D-1 term multiplied by 0.2 for M-2 (ST-X-3 eqs. 27 and 28).
2. **Slope** (skipped with `no-slope?` on or on flat ground). The slope factor is SF = exp(3.533 (G/100)^1.2) for percent slope G below 70, and 10 from 70 up. The zero-wind rate is multiplied by SF and inverted to an equivalent ISI, then to a wind speed blowing uphill (GLC-X-10 eqs. 39, 41, 42a, and 44; `isf-of`, `wse-of`). That vector is added to the wind vector.
3. **Head rate:** ISI from the net wind speed W, using exp(0.05039 W) up to 40 km/h and 12 (1 - e^(-0.0818 (W - 28))) above (`f-wind`). The rate is RSI × BE, with the buildup effect BE = exp(50 ln q (1/BUI - 1/BUI0)) (`be-of`), and BE = 1 when BUI is 0.
4. **Back rate:** the same with ISI = 0.208 exp(-0.05039 W) f(F).
5. **Length-to-breadth ratio:** 1 + 8.729 (1 - e^(-0.030 W))^2.155; for grass, 1.1 W^0.464 when W is at least 1 km/h, else 1. With no wind and no slope effect, the back rate equals the head rate and the ratio is 1.

Only surface spread is computed: no crown fire.

### `rate-toward`

The rate in direction (ux, uy), from GLC-X-10 eq. 94 written without trigonometry. With (hx, hy) the head direction, *p* = ux·hx + uy·hy, *q* = ux·hy - uy·hx, *k* = p² + q²·LB², and *c* = (HROS - BROS)/2:

*R* = (*c p* + √(*c*² *p*² + *k* · HROS · BROS)) / *k*

With no net wind, *R* is the head rate in every direction.

### `tick`

NetLogo's tick counter; one tick is one hour.

### `update-tallies`

Fills the monitor values: burned area (one patch is 1 ha), active fires, largest fire, fires held and caught, and the current hour's weather and codes.

### `paint-fire`

Colors patches that burned in the last hour orange, then red, then charcoal brown from the seventh hour.

### `light-by-click`

Calls `add-fire` at the current hour on the clicked patch.

### Measures used in experiments

- `median-fire-ha` and `fire-sizes`: burned area of each fire that held.
- `stopped-share`: share of held fires that gain no patch between 00:00 on day +5 and 00:00 on day +6.
- `lytton-metrics`: burned area, perimeter area, their overlap (Sørensen), hours until the fire reaches the village (built-up patches within 1.5 km of the origin; -1 if never), share of the perimeter that can't burn, and the distance the start was moved.
- `grid-digest` and `rng-probe`: checks that two runs are identical.
- `run-fixture` and `fbp-test-case`: run the test grids and the FBP test cases.

### Limits

- No crown fire, spotting, or fire-made wind.
- With `grass-curing` above 0, rates never reach exactly zero, so a fire "stops" only in the sense that it grows very little.
- `grass-curing` 0 gives grass no rate of spread, and the run stops with a "Division by zero" error when fire reaches grass. Use 5 or more.
- The weather is the same over a whole window. ERA5 has cells about 30 km across, so it has no valley winds and runs several degrees cooler than valley floors.
- Both fuel grids are later than 1941, so more recent fuels stand in for 1941's. The 2014b grid is coarser (250 m) and has no slash and no C-6.
- The 1941 lightning falls at random places; the newspapers counted fires by area, not by point.
- The hour of the 2021 start, grass curing, the daily canopy catch of rain, and both firefighting settings are assumptions.
- Results at Lytton are one run on one fuel grid each.

## Summary ODD

A complete, detailed model description, following OMF's ODD (Overview, Design concepts, Details) protocol (Reference: Grimm et al. 2020; the OMF draft has no DOI yet) is provided at https://github.com/well-noted/heatwave-fires-abm/blob/main/ODD.md (this file).

The basic idea underlying the model is that the area burned after a heatwave depends on the weather that follows it, which can be tested by putting the same ignitions on the same ground under different summers' weather.

The overall purpose of our model is to understand and to teach the contrast between the record heatwaves of July 1941 and June 2021 in southwest British Columbia. Specifically, we are addressing the following questions: how much of the difference between the two summers' fires the weather after the heat explains, and how large the 1941 lightning fires around Vancouver would have grown under 2021's weather.

To consider our model realistic enough for its purpose, we use the following patterns:

- the test grids of a reference program and the published FBP test cases (met);
- the 2021 Lytton Creek perimeter (not reproduced on the distributed 2026 fuels, which record the ground after the fire);
- the 1941 fire sizes reported by Anderson and Chartrand (2026);
- ERA5 against station records (ERA5 runs cold at Lytton).

The model includes the following entities: 100 m patches of real ground, fire records, marker turtles, and the observer with the hourly weather. They are characterized by elevation, slope, fuel type, and arrival time, and by hourly fire-weather codes. The spatial and temporal resolution and extent are 100 m patches; windows of 65 by 43 km (Lytton) and 44 by 27 km (North Shore); and hourly ticks over 15 days, after an hourly fire-weather spin-up from April 1.

The most important processes of the model, which are repeated every time step, are initial attack, when it is on (`check-initial-attack`), and settling every patch that fire reaches within the hour, in order of arrival time (`advance-to`), by minimum travel time over 16 directions, with rates from the FBP System (`fbp-state`).

The most important design concepts of the model are the Canadian FBP and FWI Systems and minimum travel time as basic principles; emergence of fire size and shape; and stochasticity only in where the lightning falls.

The model is initialized with the ground's elevation and fuels, fire-weather codes run from April 1, and ignitions that are either random lightning at the 1941 count or the recorded 2021 origin. Model dynamics are driven by input data representing each summer's hourly weather.

The main result is that the claim made in advance failed: in this model, with ERA5's weather, the 22 North Shore starts burned about two and a half times as much under 1941's weather as under 2021's.

## References

- Grimm, V., Railsback, S. F., Vincenot, C. E., et al. (2020). The ODD protocol for describing agent-based and other simulation models: A second update to improve clarity, replication, and structural realism. *Journal of Artificial Societies and Social Simulation* 23(2): 7. doi:10.18564/jasss.4259
- Anderson, S. and Chartrand, S. M. (2026). Extreme North American heatwaves in 1941 and 2021 drove widespread but contrasting impacts. *Communications Earth & Environment* 7:856. doi:10.1038/s43247-026-04055-0
- Carroll, S. R. et al. (2020). The CARE Principles for Indigenous Data Governance. *Data Science Journal* 19: 43. doi:10.5334/dsj-2020-043
- Finney, M. A. (2002). Fire growth using minimum travel time methods. *Canadian Journal of Forest Research* 32: 1420-1424.
- Forestry Canada Fire Danger Group (1992). *Development and Structure of the Canadian Forest Fire Behavior Prediction System*. Information Report ST-X-3.
- Hersbach, H. et al. (2020). The ERA5 global reanalysis. *Quarterly Journal of the Royal Meteorological Society* 146: 1999-2049. doi:10.1002/qj.3803
- Horn, B. K. P. (1981). Hill shading and the reflectance map. *Proceedings of the IEEE* 69: 14-47.
- Van Wagner, C. E. (1977). *A Method of Computing Fine Fuel Moisture Content Throughout the Diurnal Cycle*. Information Report PS-X-69.
- Van Wagner, C. E. (1987). *Development and Structure of the Canadian Forest Fire Weather Index System*. Forestry Technical Report 35.
- Van Wagner, C. E. and Pickett, T. L. (1985). *Equations and FORTRAN Program for the Canadian Forest Fire Weather Index System*. Forestry Technical Report 33.
- Wotton, B. M., Alexander, M. E., and Taylor, S. W. (2009). *Updates and Revisions to the 1992 Canadian Forest Fire Behavior Prediction System*. Information Report GLC-X-10.

The model is free software under the GNU General Public License, version 3 or later (see `LICENSE`). The data sets keep their own licenses.
