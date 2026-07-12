# Bolt's Journal

## 2024-05-18 - App.tsx Re-renders
**Learning:** `App.tsx` is a "God Component" that manages global state and passes it down to child components. Frequent updates to states like `systemMetrics` (every 10 seconds or faster if simulated) cause `App.tsx` to re-render, which in turn causes expensive child components like `NetworkMesh3D` to re-render.
**Action:** Use `React.memo` for expensive child components (like `NetworkMesh3D`, `TerminalView`, `SystemResourcesView`, etc.) to prevent them from re-rendering unless their specific props change.
