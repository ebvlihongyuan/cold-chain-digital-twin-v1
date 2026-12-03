# Release Notes — V1.0

**Tag suggestion:** `v1.0`  
**Date:** 2026-12-03

---

## Cold Chain Quality Digital Twin V1.0

Physics-based digital twin for post-harvest citrus and strawberry cold chains: temperature evolution → quality decay → mass loss → remaining shelf life, with **scenario-driven packaging recommendations**.

### Key features
- Multi-region thermal model (surface Ts + core Tc)
- Packaging ventilation rate → h / τ mapping
- Respiration heat, quality kinetics (Q10), mass loss, RSL
- CSV temperature-log replay
- Smart packaging suggestions by transport scenario (one-click apply)

### Files
- `cold_chain_digital_twin.html` — interactive Web app (open in browser)
- `cold_chain_dt_prototype.py` — Python prototype
- `cold_chain_digital_twin_equations.md` — equations & parameters
- `OPERATION_MANUAL.md` — user guide
- `example_temp_log.csv` — sample log
- `dt_*.png` — example plots

### Quick start
Open `cold_chain_digital_twin.html` in a browser, or run:

```bash
python cold_chain_dt_prototype.py
```

**Version:** V1.0 (2026-12-03)  
Research/demo prototype. Calibrate parameters for production use.

---

### How to publish this as a GitHub Release

1. Open https://github.com/ebvlihongyuan/cold-chain-digital-twin-v1/releases/new  
2. Tag: `v1.0`  
3. Title: `V1.0 — Cold Chain Quality Digital Twin (Citrus & Strawberry)`  
4. Paste the content above (from “Cold Chain Quality Digital Twin V1.0” downward) into the description  
5. Optionally attach `cold_chain_digital_twin.html` and `cold_chain_dt_prototype.py` as assets  
6. Publish release
