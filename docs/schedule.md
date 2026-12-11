# Weekly schedule: depth-study

8 weeks at **30–60 minutes a day** (about 5 study days a week; weekends optional for catch-up).
GPU jobs run in the background on Kaggle ("Save Version → Run All"), so they don't eat your study time.

How to use this file: tick a box by changing `[ ]` to `[x]`, then commit. At the end of each week, update the "Current status" section in `CLAUDE.md`.
Tip for Claude Code: *"Read docs/schedule.md. What's my next unchecked task? Explain the idea behind it first, then give me a hint."*

---

## Week 1: setup and first model (Depth Anything V2)

Goal: run Depth Anything V2 Small and Large on a few KITTI frames on a Kaggle GPU, from code you wrote yourself. Details in the [Week 1 guide](https://claude.ai/artifact/EKe4sD9cDCikJh9UnTTuzb).

- [x] Day 1: Python, Git, VS Code, `.venv`, first commit, push to GitHub
- [x] Day 2: repo structure, `.gitignore`, README, `CLAUDE.md`
- [x] Day 3: Kaggle notebook with GPU, clone repo, KITTI drive saved as a Kaggle Dataset
- [ ] Day 4: `data.py`: `list_frames`, `load_image`, `load_frames`
- [ ] Day 5: `models.py`: `load_model`, `predict` for DA V2 Small (CPU) and Large (Kaggle GPU); time both
- [ ] Day 6: `viz.py`: `colorize`, `side_by_side`; `scripts/run_week1.py` saves 5 figures
- [ ] Day 7: fresh Kaggle run end to end, pin `requirements.txt`, 3 observations in README

**Done when** you can explain array vs tensor shapes, preprocess → forward → postprocess, and why DA V2's output has no unit.

## Week 2: all six models + showcase video

Goal: every model behind one common `predict()` interface, and a side-by-side video.

- [ ] Download a Cityscapes Stuttgart demo sequence (free registration) into a Kaggle Dataset
- [ ] Add Depth Pro to `models.py`; check its output is in meters
- [ ] Add UniDepth V2 and MoGe-2 (note: their packages may install from GitHub, not pip)
- [ ] Add Video Depth Anything and VGGT; run them on 8–16 frame clips to fit 16 GB
- [ ] `viz.py`: write frames → MP4 video (same colour range per model across frames)
- [ ] Render a 20–40 s side-by-side video of all six models
- [ ] **LinkedIn post 1**: the video, credit and link the original blog

**Done when** you can say in one sentence what each model's output means (relative vs meters vs 3D points vs poses).

## Week 3: clean accuracy (experiment 2)

Goal: honest accuracy numbers on clean KITTI.

- [ ] `data.py`: load KITTI LiDAR and project it to a sparse depth map for `image_02` (uses calibration files)
- [ ] Pick 300 test frames and save the list in the repo so results are reproducible
- [ ] `metrics.py`: valid-pixel mask, AbsRel, δ1
- [ ] `metrics.py`: scale (and shift) fit for relative models; know if it fits depth or inverse depth
- [ ] Run all six models on the 300 frames (background Kaggle run), save predictions or metrics to CSV
- [ ] Results table: with fit for all models, without fit for metric models
- [ ] Optional: DIODE outdoor as a second dataset

**Done when** you can explain why a relative model needs a scale fit and why "no fit" is the fair test for metric models.

## Week 4: error by distance (experiment 3)

Goal: the chart an ADAS engineer would look at first.

- [ ] Split errors into 0–10, 10–20, 20–40, 40–80 m bins
- [ ] Report mean absolute error in meters per bin (for metric models, no fit)
- [ ] Make one clear chart: distance bin on x, meters off on y, one line per model
- [ ] Write 3 findings in the README
- [ ] **LinkedIn post 2**: the meters-off-by-distance chart

## Week 5: corruption pipeline (experiment 4, part 1)

Goal: the main new experiment, built and run.

- [ ] Install `imagecorruptions`; try fog, motion blur, Gaussian noise, JPEG at severities 1, 3, 5
- [ ] Write your own low-light corruption (darken + noise) in `corrupt.py`
- [ ] Look at corrupted examples by eye; check they look realistic, not broken
- [ ] Generate corrupted copies of the 300 frames (5 effects × 3 strengths) in a Kaggle Dataset
- [ ] Run all six models on them (background Kaggle run; split across sessions if needed)

**Done when** you can explain why the LiDAR ground truth is still valid for a corrupted image.

## Week 6: bad-conditions analysis (experiment 4, part 2)

Goal: answer "does it hold up in bad conditions?"

- [ ] Compute AbsRel / δ1 / meters-off-by-distance for every effect and strength
- [ ] Chart: error growth vs severity, one panel per effect
- [ ] Find the most and least robust model per effect; look at example images to explain why
- [ ] Optional: a few nuScenes night/rain scenes to check synthetic vs real
- [ ] **LinkedIn post 3**: bad-conditions results

## Week 7: speed, memory, flicker (experiment 5) + clean-up

Goal: can it run in real time on modest hardware?

- [ ] Benchmark FPS on T4 in FP16 (warm-up, `torch.cuda.synchronize()`), and peak GPU memory
- [ ] DA V2 Small vs Large: what does the small model give up?
- [ ] Flicker on one KITTI sequence (frame-to-frame error change)
- [ ] Clean up the repo: README with figures and "how to run", pinned requirements, no dead code
- [ ] Optional: Hugging Face Space demo with DA V2 Small

## Week 8: decision table + report

Goal: ship it.

- [ ] Fill the "which model for which constraint" table from experiments 2–5
- [ ] Write the arXiv report (6–8 pages): intro, models, data, experiments, results, table, limitations
- [ ] Ask a professor for arXiv endorsement (**do this earlier, around week 4**)
- [ ] Submit to arXiv (cs.CV)
- [ ] **LinkedIn post 4**: decision table, links to the report and repo

---

## Weekly habit (every week)

- [ ] Commit and push at least every study day
- [ ] Update "Current status" in `CLAUDE.md`
- [ ] Ask Claude Code: *"Quiz me with 3 questions on what I built this week."*
