# FS4 Round Scorer

A single-file HTML tool for scoring 4-way formation skydiving rounds from video, with bust checking and an average over up to 10 rounds.

**Live:** https://juvehu.github.io/FS4wayScoring/

## Use

1. Open `FS4wayScoring.html` in a desktop browser (Chrome or Edge recommended), or use the live link.
2. Drag and drop up to 10 round videos onto the drop box (or anywhere on the page), or click the box to choose files. Videos play locally; nothing is uploaded.
3. Each round gets its draw from the file name when it starts with one, e.g. `1-Q-18 A.mp4` → `1-Q-18`. Otherwise type it. Randoms are A–Q (no I) and blocks 1–22, checked against the FAI 2025 4-way dive pool.
4. Pick a round in the list. Rounds can be graded in any order and reordered with ↑ ↓.
5. **Scoring:** scrub to just before exit and press **Start scoring**. Press **Enter** at exit, then once at each scoring formation. A random gives one point and a block gives two (start and end); the draw repeats when it runs out. Exactly 35 s of working time after exit, the video freezes and scoring ends.
6. **Bust check:** press **Check busts**. The round replays from just before exit, and each **Enter** marks the point currently shown (the last one scored) as a bust. Pressing Enter again on the same point clears it. Bust marks can also be toggled by hand on the Round sheet.
7. **Esc** cancels a run and restores the round as it was.
8. **Round sheet** lists every press with its event, formation, page, video time, working time, split, bust flag and running score. **Summary** shows each round's points, busts and score, plus the average score over all scored rounds.
9. **Block times** lists every block done in the scored rounds with its time from Block Start to Block End, and the average, fastest and slowest time per block (clean blocks only; busted ones are listed but not averaged).

Times use the video's own clock, so scoring in slow motion (0.75×, 0.5×, 0.25×) gives the same times as real time.

Scoring results are kept in the browser (localStorage). After a page reload, drop the same video files again to reattach them.
