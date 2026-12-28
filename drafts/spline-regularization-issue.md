# Expose the regularization (and stiffness) of spherical splines in `interpolate_bads`

### Describe the new feature or enhancement

For EEG, `interpolate_bads(method="spline")` uses fixed values for the regularization ([`alpha=1e-5`](https://github.com/mne-tools/mne-python/blob/ed8dd59d337f3cfe2dfe6d5599ff19e4a7ea57ed/mne/channels/interpolation.py#L65)) and the stiffness ([`m=4`](https://github.com/mne-tools/mne-python/blob/ed8dd59d337f3cfe2dfe6d5599ff19e4a7ea57ed/mne/channels/interpolation.py#L40)). Users can set neither.

Related functions already offer them:

| | Regularization | Stiffness |
| --- | --- | --- |
| `interpolate_bads` | fixed, `1e-5` | fixed, `4` |
| `interpolate_to` | [`reg=0.0`](https://github.com/mne-tools/mne-python/blob/ed8dd59d337f3cfe2dfe6d5599ff19e4a7ea57ed/mne/channels/channels.py#L1272), passed on as `alpha` | fixed, `4` |
| `compute_current_source_density` | [`lambda2=1e-5`](https://github.com/mne-tools/mne-python/blob/ed8dd59d337f3cfe2dfe6d5599ff19e4a7ea57ed/mne/preprocessing/_csd.py#L63) | `stiffness=4` |

I would like to be able to set at least the regularization in `interpolate_bads`. When I reconstructed held-out good channels, smoother splines often had lower errors than the current values (numbers below).

### Describe your proposed implementation

1. Add a keyword-only `reg=1e-5` to `interpolate_bads`, named as in `interpolate_to`. Results stay the same by default.
2. Optionally, add `stiffness=4`, named as in `compute_current_source_density`. `compute_interpolation_data` (new in 1.14) would need it too, because it stores the matrix `G`, which depends on the stiffness.
3. Reconsider the default `reg=0.0` of `interpolate_to`. The two methods currently differ, as already noted in `#14153`.

I do not suggest new defaults for `interpolate_bads` yet. That would need a broader evaluation.

### Describe possible alternatives

- **Change the defaults without new parameters:** simpler for users, but it changes existing results, and the best values differed between datasets.
- **Expose only the regularization:** the smallest change. It gives part of the improvement, but less consistently than changing both parameters (see the table).
- **Leave it as is:** users who want other values have to patch private functions.

### Additional context

**Test:** I held out good channels, reconstructed them from the remaining ones, and compared the errors with those of the current values (`m=4`, `alpha=1e-5`). The data are four datasets with 40, 8, 8, and 8 recordings (EEGBCI, OpenNeuro ds002718, ds003061, and ds005505; 64 to 128 channels) and the MNE sample recording.

Change in RMSE relative to the current values, for signals above 1 Hz. Each cell shows the range of the medians of the four datasets, with the single sample recording in parentheses. Negative values mean lower errors.

| | One channel | Eight neighboring channels | Average reference, 40% of channels missing at random |
| --- | --- | --- | --- |
| `m=4`, `alpha=1e-4` | −5.4% to +2.5% (−7.9%) | −14.5% to −2.8% (−20.0%) | −9.8% to −0.5% (−11.7%) |
| `m=4`, `alpha=1e-3` | −5.2% to +11.3% (−8.7%) | −16.8% to +2.8% (−24.6%) | −10.3% to +5.5% (−12.4%) |
| `m=2`, `alpha=1e-2` | −5.5% to −0.2% (−9.8%) | −17.1% to −7.2% (−26.1%) | −12.0% to −2.6% (−15.3%) |
| `m=4`, `alpha=0` | +42.2% to +62.4% (+51.8%) | +98.3% to +121.9% (+112.5%) | not evaluated |

- The gain is largest when neighboring channels are missing. For single channels it is small, and in ds005505 `m=2`, `alpha=1e-2` is a tie with the current values (−0.2%, lower in 4 of 8 recordings).
- The last row is relevant for `interpolate_to`, which builds the same matrix with `alpha=0` by default. I did not test `interpolate_to` itself.
- The effect of `alpha` depends on `m`, because it is added to the diagonal of `G`, which is 0.015 for `m=4` and 0.080 for `m=2`.

**Limits**

- I chose `m=2`, `alpha=1e-2` from 32 combinations on EEGBCI, so only the other datasets are independent of that choice.
- The held-out channels were good channels. Real bad channels may be in less favorable places.
- A held-out channel contains its own noise, which no method can predict.
- I used at most two minutes per recording, and only EEG. The spline for ECoG uses the same code but is not tested.
- Effects on later analyses, such as ERPs, are not tested.

**Earlier discussions:** I found none about these parameters in `interpolate_bads`. Related are `#1696` (added the interpolation), `#12486` and `#13044` (`interpolate_to` and its `reg`), `#6910` (parameters of the current source density), `#7863` (scale of `lambda2` relative to `G`), and `#14455` (`compute_interpolation_data`).

The comparison started in `sappelhoff/pyprep#236`. I can share the scripts and open a pull request if this is of interest.

The scripts for this comparison were written with the help of an AI tool (Claude Code).
