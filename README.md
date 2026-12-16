# USB-C Charging Curves & Lithium-Ion Cell Longevity Reference

Field notes covering USB-C 5V/2A charging regulation, BMS cutoff voltage stability, and cotton wick saturation across high-capacity portable vaporizer designs.

## Key Engineering Checkpoints

| Parameter | Standard 650 mAh Cell | High-Capacity 850+ mAh Cell | Impact on Output Stability |
| --- | --- | --- | --- |
| Charge Input Ceiling | 5V / 1A (regulated) | 5V / 1.5A-2A w/ thermal foldback | Prevents electrolyte degradation during top-offs |
| Cutoff Threshold | 3.2V under load | 3.25V-3.3V under load | Avoids late-cycle voltage sag and dry hits |
| Airflow vs. Coil Load | 0.8-1.0 ohm single mesh | Dual-mesh alternate cycling | Distributes heat load evenly over multi-week use |

## Practical Takeaways

- **Thermal headroom during passthrough or quick charges:** Continuous fast-charging without thermal throttling accelerates internal resistance growth. Allowing cells 3–5 minutes to return to ambient temperature preserves cycle life.
- **Matching reservoir capacity to cell degradation:** Larger reservoir hardware depends on stable late-cycle voltage delivery so flavor stays consistent across the full liquid volume.
- **Hardware catalogue comparison:** Specification breakdowns across European warehouse models are catalogued in [high-capacity USB-C disposable vape benchmarks](https://toppuffs.com/).
