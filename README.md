# GaitAnalysis Sim: gait analysis, joint range of motion and stability

**Try the demo:** https://valentin-auger-laboratoire.github.io/portfolio/demos/gaitanalysis/

![Stiff knee, gait templates and margin of stability](images/marche.png)

> **Simulated** gait built from simplified templates. Thresholds are indicative: this is **not a diagnostic tool**.

## The problem
In rehabilitation or when following up on ageing, a person's gait is measured to answer three questions:
- do the joints move enough? This is the **range of motion** (ROM);
- is the gait **symmetric** and **regular** from one step to the next?
- is the person **stable**, or does their centre of mass come close to the edge of their base of support?

## What the code does
- **Simulation** of gait in the sagittal plane: hip, knee and ankle angles on both sides, strides of variable duration, measurement noise, mediolateral sway of the centre of mass. Four scenarios: `normal`, `genou_raide_droit` (stiff right knee), `variabilite` (high variability), `instable` (unstable).
- **Heel-strike detection** from peak hip flexion: smoothing, threshold, minimum distance between two steps, position refined with a parabola.
- **Per-cycle ROM** for each joint and each side, compared with typical values for adult gait.
- **Robinson's symmetry index**: |R − L| / mean × 100.
- **Variability**: coefficient of variation of stride time. Above 4 %, it is flagged.
- **Margin of stability** (Hof, 2005): edge of the base of support − (centre of mass + velocity / ω₀), with ω₀ = √(g / l). A negative margin means the "extrapolated" centre of mass leaves the base of support.

## Usage
```bash
python analyse.py                      # all 4 scenarios
python analyse.py genou_raide_droit
```
Sample output (the command-line report is in French):
```
genou     droite  33.0 · gauche  58.9 · symétrie 56.4 % (repère 55–70°)  ⚠ réduite, asymétrique
...
Scénario : instable
Durée de foulée : 1.09 s · cadence 110 pas/min · variabilité 5.6 %  ⚠ élevée (> 4 %)
Marge de stabilité médio-latérale : min -3.9 cm  ⚠ négative : le centre de masse sort de la base d'appui
```
Here: the right knee only reaches 33° of ROM against 59° on the left (reduced and asymmetric), and in the unstable scenario stride-time variability is 5.6 % and the margin of stability drops to −3.9 cm.

## Files
| File | Content |
|---|---|
| `demo/` | web demo (copy of the one in the portfolio), with its tests: `node demo/tests/test.js` |
| `gaitanalysis/marche.py` | templates, simulation, step detection, ROM, symmetry, margin of stability |
| `analyse.py` | command-line report |
| `figures.py` | figure above (matplotlib) |
| `tests/test_marche.py` | 31 checks: `python tests/test_marche.py` |

Among other things, the tests check that detection finds every heel strike within 15 ms even with noise, that the measured ROM equals the template's, that the stiff knee is flagged at the knee only, and that the computed margin of stability matches its theoretical value.

## Limitations
- Simplified joint templates, sway in one dimension only (mediolateral).
- With real data, sensors would be needed (inertial measurement unit or camera), and step detection validated against a force plate.
- ROM reference values are indicative: they vary with age, walking speed and the individual.

Requires `numpy` (and `matplotlib` for the figure). Written in 2026.
