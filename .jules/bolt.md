## 2023-10-27 - [Memoizing God Components with High Frequency Updates]
**Learning:** In a 'God Component' architecture, if there is high-frequency local state (like active polling or drag/drop), any child component (especially Canvas/WebGL or heavy charts) that doesn't explicitly need to update will cause massive UI jank if left un-memoized.
**Action:** Always wrap heavy data-viz or canvas components in React.memo() and ensure their callbacks are stabilized using useCallback() when using a top-level state controller.
