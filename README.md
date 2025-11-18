# Scale Converter

A tiny, minimalistic web app to convert between drawing / floorplan measurements and real-world dimensions using scales like `1:50`, `1:100`, etc.

🌐 **Live site:** https://p-ict0.github.io/ScaleConverter/

---

## Features

- Convert between **drawing length** and **real length** using a scale `1:N`.
- Supports **mm, cm, m, km** for both drawing and real-world values.
- **Infer scale** from a pair of drawing + real measurements.
- Warns when the inferred scale is only an approximation (e.g. `closest 1:50 (exact ≈ 1:49.7)`).