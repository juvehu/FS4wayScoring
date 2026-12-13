# FS4 Round Scorer

A single-file HTML tool for scoring 4-way formation skydiving rounds from video, with bust checking and an average over up to 10 rounds.

**Live:** https://juvehu.github.io/FS4wayScoring/

## Use

The same instructions are in the tool's **Instructions** tab.


1. Open `FS4wayScoring.html` in a desktop browser (Chrome or Edge recommended), or use the live link.
2. Optionally give the whole set of rounds a **Draw name** (e.g. the competition); it appears in the title, the Summary and the export file name.
3. Drag and drop up to 10 round videos onto the drop box (or anywhere on the page), or click the box to choose files. Videos play locally; nothing is uploaded.
4. Each round gets its draw from the file name when it starts with one, e.g. `1-Q-18 A.mp4` → `1-Q-18`. Otherwise type it. Randoms are A–Q (no I) and blocks 1–22, checked against the FAI 2025 4-way dive pool.
5. Pick a round in the list. Rounds can be graded in any order and reordered with ↑ ↓.
6. **Trim (optional):** under the video, drag the trim handles or press **I** / **O** to set the start and end at the playhead (Space plays and pauses, `,` and `.` step 0.1 s). The video file is not changed; trimming only limits playback for that round.
7. **Scoring:** set the trim start (or scrub) to just before exit and press **Start scoring**; with a trim set, scoring plays from the trim start and stops at the trim end. Press **Enter** at exit, then once at each scoring formation. A random gives one point and a block gives two (start and end); the draw repeats when it runs out. Exactly 35 s of working time after exit, the video freezes and scoring ends.
8. **Bust check:** press **Check busts**. The round replays from just before exit, and each **Enter** marks the point currently shown (the last one scored) as a bust. Pressing Enter again on the same point clears it. Bust marks can also be toggled by hand on the Round sheet.
9. **Replay scored:** plays the trimmed section of a scored round with a live score counter (score, points, busts, last formation, working time) in the top-right corner. It stops and freezes at 35.00 s of working time. Space pauses, F toggles full screen (the counter stays visible), Esc stops.
10. **Esc** cancels a run and restores the round as it was.
11. **Round sheet** lists every press with its event, formation, page, video time, working time, split, bust flag and running score. **Summary** shows each round's points, busts and score, plus the average score over all scored rounds.
12. **Block times** shows the average, fastest and slowest time per block, and a table with a fixed row for each block 1–22 and one column per completed block (round shown with each time). **Copy table** on the Summary and Block times tables copies them to the clipboard for Excel, Google Sheets or Word. Blocks and randoms are shown by number and letter only.

Times use the video's own clock, so scoring in slow motion (0.75×, 0.5×, 0.25×) gives the same times as real time.

Scoring results are kept in the browser (localStorage). After a page reload or an import, reattach each round's video: drop the files anywhere, drop one on its round in the list, or use the round's **attach video** button. Only the exact same file is accepted (checked by size and a fingerprint of its content); a renamed copy is fine, a different file with the same name is refused.

**Export results** saves the draws, trims, scores and busts of all rounds to a small .json file (no video). **Import results** (or dropping the .json onto the page, or pasting its text) loads them into any copy of the tool. Rounds with the same video file name are updated. Use it to move results between computers or browsers, or to share them with the team.
