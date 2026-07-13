## 2024-07-13 - NetworkMesh3D Expensive Re-renders
**Learning:** The `NetworkMesh3D` component is an expensive `<canvas>` animation that re-renders every time `App.tsx` state changes (which happens frequently due to tasks updates via polling). This is a textbook example of a "God Component" performance bottleneck, causing idle-state cascading re-renders.
**Action:** Always wrap expensive, complex visualization components in `React.memo` (or similar) when they rely on few props but are children of frequently-updating parents. This cuts down render loop overhead significantly.
