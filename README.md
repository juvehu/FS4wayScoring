# FS4 Round Scorer

A single-file HTML tool for scoring one round of 4-way formation skydiving from video.

## Use

1. Open `FS4wayScoring.html` in a desktop browser (Chrome, Edge, Firefox or Safari).
2. Drag and drop a round video onto the drop box (or anywhere on the page), or click the box to choose the file. It plays locally; nothing is uploaded.
3. Type the draw, e.g. `11-A-B-2`. Randoms are A–Q (no I), blocks 1–22, checked against the FAI 2025 4-way dive pool.
4. Pick the playback speed (1×, 0.75×, 0.5×, 0.25×).
5. Scrub the video to just before exit and press **Start scoring**.
6. Press **Enter** at exit (start of round), then once at each scoring formation.
   - A random gives one point. A block gives two: block start and block end.
   - The draw repeats when it runs out.
7. Exactly 35 s of working time after exit, the video freezes on that frame and scoring ends.
8. The **Score sheet** tab lists every press: event, formation, page, video time, working time, split and running points. Total = Enter presses − 1.

Working time and timestamps use the video's own clock, so scoring in slow motion gives the same times as real time. **Restart scoring** rewinds to the same start position and clears the score.
