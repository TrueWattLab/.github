# TrueWattLab

**Independent, physics-based calculators & open U.S. energy datasets** backed by official **U.S. EIA**, **EPA FuelEconomy.gov**, **U.S. DOE**, and **NREL NSRDB / PVWatts** sources.

No fluff, no double-counted efficiency shortcuts, and zero cookies in our embeddable widgets.

---

## Live Tools & Open Data

| Resource | Description | Link |
| :--- | :--- | :--- |
| **Power Station & Solar Calculator** | Real AC/DC runtime modeling inverter efficiency, continuous idle draw, EnergyGuide kWh/yr, and 3-level inductive motor surges (LRA) | [truewattlab.com](https://truewattlab.com/) |
| **2027 U.S. State Energy & EV Index** | Sortable 50-state + DC benchmark of EIA Table 5.6.A electricity rates, YoY inflation, gas vs. EV savings, NREL Peak Sun Hours & EIA Form 861 SAIDI | [Interactive Study](https://truewattlab.com/studies/us-state-energy-backup-ev-index/) |
| **Open Dataset Repository (CC BY 4.0)** | Clean CSV/JSON files, column dictionary, Python/JS snippets & `CITATION.cff` | [us-state-energy-solar-ev-dataset](https://github.com/TrueWattLab/us-state-energy-solar-ev-dataset) |
| **EV Home Charging & NEC 625 Lab** | Level 1 (80%) vs. Level 2 (90%) wall losses, onboard AC kW bottlenecks, and NEC 625 breaker/wire sizing across 12 EVs | [EV Charging Lab](https://truewattlab.com/ev-charging/) |
| **Free Embeddable Widgets (`<iframe>`)** | Zero-cookie, lazy-loaded Power Station Runtime and EV Cost calculators for blogs, newsletters & electrician sites | [Embed Builder](https://truewattlab.com/embed/) |

---

## Engineering Guardrails
- **Real AC Runtime Formula:** `(Capacity_Wh × Conversion_Eff × Temp_Factor) / (Avg_Appliance_W + Continuous_AC_Idle_W)`
- **Honest Nulls:** Where manufacturers omit verified inductive surge ratings or lab AC efficiency, TrueWattLab displays `N/V` or `N/D` rather than guessing.
- **Data Contact:** `editorial@truewattlab.com` · **Website:** [truewattlab.com](https://truewattlab.com)
