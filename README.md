# GEODNET Global ROTI Map

Live global map of **ROTI** (Rate of TEC Index), an ionospheric disturbance indicator,
computed from dual-frequency GNSS observations across the [GEODNET](https://geodnet.com)
reference station network. The published page (`index.html`) is regenerated at a fixed
interval by [`publish_roti_map.py`](https://github.com/geodnet/caster-vrs/blob/master/tools/publish_roti_map.py)
from a running `caster-vrs` NTRIP caster instance and pushed here automatically.

## What is ROTI?

The ionosphere delays GNSS signals by an amount proportional to the **Total Electron
Content (TEC)** along the signal path. TEC is never perfectly stable -- it drifts with the
regular diurnal/solar cycle, but can also fluctuate rapidly and irregularly during
geomagnetic storms, at high latitudes, near the equatorial ionization anomaly, or ahead of
scintillation events. Those rapid fluctuations are the part that matters operationally:
they're what actually degrades GNSS positioning (extra ionospheric-residual noise, cycle
slips, and for RTK/PPP specifically, slower or failed ambiguity resolution).

**ROT** (Rate of TEC) is simply the epoch-to-epoch derivative of TEC:

```
ROT(t) = (TEC(t) - TEC(t - dt)) / dt        [TECU/min]
```

**ROTI** (Rate of TEC Index) is the standard deviation of ROT over a sliding time window --
a measure of how *choppy* the ionosphere is, not just how *thick* it is. A quiet, slowly
drifting ionosphere gives a small ROTI even if its absolute TEC is large; a disturbed,
rapidly fluctuating ionosphere gives a large ROTI even if the absolute TEC is unremarkable.
1 TECU = 10^16 electrons/m^2.

## How it's computed here

For every dual-frequency satellite tracked by every GEODNET reference station:

1. Each epoch's dual-frequency carrier-phase observations are combined into a
   **geometry-free** phase combination, which isolates the ionospheric delay term
   (dispersive, i.e. frequency-dependent) from the geometric range (non-dispersive) and
   converts it to slant TEC along that satellite's line of sight.
2. **ROT** is the TEC difference between consecutive epochs, scaled to TECU/min, computed
   independently per (station, satellite) pair and reset whenever a cycle slip or a new
   satellite pass is detected.
3. **ROTI** is accumulated online via [Welford's algorithm](https://en.wikipedia.org/wiki/Algorithms_for_calculating_variance#Welford's_online_algorithm)
   (running mean/variance of ROT, no stored sample window needed) over a bounded sliding
   time window, reported once enough samples have accumulated. A station/satellite pair
   simply has no ROTI value until then -- **absence on this map means "not enough data
   yet", never "quiet ionosphere."**
4. Each (station, satellite) ROTI value is located at that signal's own **ionospheric
   pierce point** (IPP) -- where the line of sight crosses a thin ionospheric shell at
   ~350 km altitude -- not at the receiving station's ground location. Two different
   satellites observed by the same station can land in very different grid cells.

## How the map is built

Individual pierce-point ROTI values are **binned onto a regular latitude/longitude grid and
averaged**, one value per cell -- deliberately **not** spatially interpolated (no IDW, no
Kriging). This follows the same design the operational IGS/UWM "ROTI Maps" product uses
(Cherniak, Krankowski & Zakharenkova, IGS Workshop 2017): averaging real observations per
cell avoids fabricating plausible-looking values over data gaps where no receiver actually
observed anything. A cell with zero contributing points is simply omitted from the map, not
filled in from its neighbors.

| Color | Range (TECU/min) | Meaning |
|---|---|---|
| 🟢 Green  | < 0.3   | Quiet |
| 🟡 Yellow | 0.3–0.6 | Moderate |
| 🟠 Orange | 0.6–1.2 | Disturbed |
| 🔴 Red    | > 1.2   | Severe |

These thresholds are an operator-facing severity grouping for a quick visual read, not a
universally standardized physical boundary -- the ROTI literature uses varying cutoffs
depending on region, latitude, and application.

## Base station markers

The map also shows GEODNET reference station locations. Coordinates are rounded to **2
decimal degrees** (roughly 1 km precision) before publication here -- close enough to see
network coverage and density, not precise enough to disclose each station's exact surveyed
position.

## Update cadence

This page is a static snapshot, regenerated and re-published on a fixed interval by the
publishing tool. Your browser will auto-refresh it periodically; if you're viewing an older
tab, reload to pick up the latest data.
