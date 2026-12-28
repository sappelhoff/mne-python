pyprep calls `notch_filter(method="spectrum_fit")` with fixed line frequencies, so I compared the rewrite from `#14310` with MNE 1.13.2.

**It removes steady line noise much better.** In the four of 15 EEGBCI recordings with the strongest 60 Hz line, the excess at 60 Hz over the neighboring frequencies drops from 15-19 dB to 2-6 dB.

**It is less accurate if the line noise changes within a window.** With simulated 50 Hz noise, the error goes from 0.12 to 0.50 µV if its amplitude varies by ±10 % over 10 s, and from 0.12 to 2.48 µV if it varies by ±50 %. If the frequency drifts between 49.95 and 50.05 Hz over 20 s, it goes from 0.65 to 1.24 µV. For steady noise it falls from 0.13-0.65 to 0.06 µV.

**It is also slower.** Median times for 64 channels of synthetic data, 10 s windows, `n_jobs=1`, on a laptop:

| | 1.13.2 | main (ed8dd59d) | prototype |
| --- | --- | --- | --- |
| 250 Hz, 60 s, 2 line frequencies | 0.46 s | 4.2 s | 0.59 s |
| 1000 Hz, 30 s, 9 line frequencies | 6.4 s | 33 s | 2.8 s |

At 1000 Hz, about 70 % of the time goes into the chirp-z refinement, which runs once per line, channel, and window.

The prototype computes the same fit faster if `freqs` is given. The tapered spectra are then only needed in narrow bands around the lines, where a small basis (71 to 88 functions here) describes them. One projection of all channels onto that basis replaces the zero-padded FFT, and a second one the chirp-z transform. The output differs from main by less than 1e-9 µV in 14 synthetic cases and 3 recordings.

It does not help with `freqs=None`, which needs the full spectrum. I have not run MNE's tests on it or measured its memory use.

Would you be interested in a pull request for the case with given `freqs`?

The prototype and the benchmarks were written with the help of an AI tool (Claude Code).
