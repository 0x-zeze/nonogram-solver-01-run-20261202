# BP-guided nonogram search: exact-DP loopy belief propagation + guided backtracking, 10/10 practice, 1,000,000

Unified scaled-Float64 forward-backward line DP runs damped loopy BP at the root (with capped refreshes) to guide deterministic exact-propagation DFS.
Run: `MAKEFUN_INPUT_DIR=/input MAKEFUN_OUTPUT_DIR=/output node main.ts`
Practice: 10/10, 1,000,000 in ~6s.
