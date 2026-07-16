## 2024-05-15 - Top-Level State Triggers Cascade
**Learning:** The frontend relies on a top-level God Component (`App.tsx`) to manage global state (like active tasks polled every 10s). Any change here triggers cascading re-renders down to heavy child components like `NetworkMesh3D` (a large canvas component).
**Action:** Always wrap expensive, visually complex child components (e.g., 3D/canvas visualizations) with `React.memo` and use deep equality checks where necessary to insulate them from frequent unrelated global state updates.
