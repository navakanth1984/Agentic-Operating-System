## 2026-07-02 - React useMemo array operations
**Learning:** Historical averages for system metrics were being calculated on every render by doing full array `reduce` iterations inside `SystemResourcesView.tsx`.
**Action:** Use `useMemo` to cache calculations based on `activeMetrics` dependencies so they are only computed when actual new metrics arrive.
