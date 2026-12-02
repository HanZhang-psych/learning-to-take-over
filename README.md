# Learning to Take Over

Analysis code and data for:

> Zhang, H., Done, B., Schneider, S., Rajan, N., Johnson, D., & Stevens, G. *Learning to Take Over:
> Modeling Gaze Strategy and Performance Across Repeated Takeovers.* Manuscript in preparation.

Sixty drivers completed six emergency takeovers from SAE Level 3 automation in a mixed-reality
driving simulator while playing a visual–manual game. The notebook here reproduces every number,
table, and figure reported in the manuscript from two trial-level tables.

## Contents

| path | what it is |
|---|---|
| `analysis/02_analysis.ipynb` | The full analysis: learning curves for takeover speed, takeover quality, game performance and gaze allocation; timing of gaze transitions within the game cycle; and regressions of takeover outcomes on gaze switching. Writes figures to `outputs/figures/`. |
| `data/trials.csv` | One row per driver and trial (60 drivers × 6 trials, 359 rows). Takeover speed (gaze RT, control RT), takeover quality (steering variability, maximum brake force, crash), game performance, and gaze allocation during the game (time on tablet, time on road, switch rate). |
| `data/glance_timing.csv` | Every tablet-to-road and road-to-tablet gaze transition during active play, with its time in seconds after the bird cleared the last pair of pipes. |
| `requirements.txt` | Pinned package versions used for the reported results (Python 3.10). |

Raw simulator recordings and the per-run scoring code are not included.

## Running the analysis

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace analysis/02_analysis.ipynb
```

The notebook can be run from the repository root or from `analysis/`. The Bayesian learning
models are fit with PyMC using a fixed seed; posterior summaries should reproduce to the
reported precision on the pinned versions, with small platform-dependent differences possible in
the third decimal.

On macOS with Xcode 26, PyTensor's C backend may fail with a `-ld64` linker error; see the
PyTensor issue tracker for the workaround.

## Columns in `data/trials.csv`

| column | definition |
|---|---|
| `subject_id` | Driver identifier |
| `trial_index` | Experimental trial, 1–6 |
| `scenario` | Scenario name |
| `gaze_rt_s` | Time from the takeover alert to the first glance at the road (s); 0 if already on the road |
| `control_rt_s` | Time from the alert to the first steering or brake input (s) |
| `steering_sd` | SD of the steering wheel angle from steering onset to 8 s after the alert |
| `max_brake_pedal_force` | Maximum brake pedal command (0–100) within 8 s of the alert; 0 if no braking |
| `crash` | 1 if the vehicle left the roadway or came within 5 m longitudinally and 1.8 m laterally of any object |
| `flappy_pipes_per_min` | Pipes passed per minute of active play |
| `flappy_collisions_per_min` | Game collisions per minute of active play |
| `pct_time_on_tablet` | Percentage of active play spent looking at the tablet |
| `pct_time_on_road` | Percentage of active play spent looking at the road |
| `flappy_switches_per_min` | Tablet-to-road plus road-to-tablet gaze transitions per minute of active play |

## License

Code and data are released under [CC BY 4.0](LICENSE).
