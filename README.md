# Solar Charger Project

A personal electronics project: a small solar charger that I am building to learn electrical engineering by practice.

**Status: in progress.** The charger is assembled but not finished. Solar tracking and telemetry are planned and have not been built.

## Current state

| Part | Status |
|---|---|
| Solar charger | Assembled, not finished |
| Telemetry (voltage and current) | Planned |
| Two-axis solar tracker | Planned |

## Charger hardware

- 6 V / 5 W solar panel
- TP4056 charging module
- 18650 lithium-ion cell
- 5 V boost converter

The panel feeds the TP4056, which charges the cell. The boost converter raises the cell voltage to 5 V for the output.

## How I work

1. **Start with a practical challenge.** Each phase has something to build.
2. **Study the theory when I get stuck.** For the charger, that means semiconductors and battery charging.
3. **Record the real state.** Work is listed as done only after it has been built and tested.

## Repository structure

| Folder | Purpose |
|---|---|
| [`solar_project/docs`](solar_project/docs) | Project guide, schematics and pinout |
| [`solar_project/hardware`](solar_project/hardware) | Bill of materials and hardware schematics |
| `solar_project/media` | Reserved for photos and videos (empty for now) |

The documents also cover later phases, and some describe Phase 1 as completed. The status table above is the current one.

## Next steps

- [ ] Finish and test the charger
- [ ] Measure voltage and current with an INA219 sensor
- [ ] Log the measurements with Python
- [ ] Review the design of the two-axis tracker

## Safety

This is a learning project, not a finished product. Lithium-ion cells can be dangerous if they are charged or wired incorrectly.
