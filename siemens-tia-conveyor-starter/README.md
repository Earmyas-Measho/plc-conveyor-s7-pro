# Conveyor cell — S7-1200 / TIA Portal

SCL sources for a five-state conveyor sequencer with diagnostics struct, HMI status struct, analog scaling FC, and E-stop handling. Source files are intended to be copied into a TIA Portal project on your machine.

## Contents

- **State machine:** `IDLE` → `STARTING` (3 s warning, motor off) → `RUNNING` → `STOPPING` → `FAULT`.
- **ST_Diagnostics:** `Stat_RunHours`, `Stat_CycleCount`, `Stat_LastFaultID`.
- **ST_HMI_Interface:** `Running`, `Fault`, `ManualMode`, `Warning`.
- **FC_Scale_Analog:** raw word 0..27648 → speed 0..100 %.
- **E-stop:** trip during `RUNNING` sets fault 101 and `qCriticalFault`; clear in `FAULT` with E-stop OK and reset edge.

## Fault IDs (`Stat_LastFaultID`)

| ID | Meaning |
|----|--------|
| 0 | None / cleared |
| 101 | E-stop during RUNNING |
| 102 | E-stop during STARTING |
| 103 | E-stop during STOPPING |
| 104 | Permissive lost during RUNNING (→ STOPPING) |

## Requirements

- TIA Portal with STEP 7 for S7-1200 (V17 or newer typical).
- CPU with sufficient I/O (e.g. S7-1214C DC/DC/DC); adjust addresses in `docs/io-mapping.md`.

## TIA setup

1. New project; add SIMATIC S7-1200 CPU.
2. PLC data types (add before FB): `ST_Diagnostics`, `ST_HMI_Interface` — copy from `types/*.scl`.
3. Add FC `FC_Scale_Analog` (SCL) from `scl/FC_Scale_Analog.scl`; compile.
4. Add FB `FB_ConveyorCell` (SCL) from `scl/FB_ConveyorCell.scl`; compile.
5. Instance DB for the FB: `DB_ConveyorCell`.
6. Import or create PLC tags (`tags/PLC_Tags.csv`, `docs/io-mapping.md`).
7. Map `OB1_PREV_CYCLE` (DInt, µs) to the previous scan time for your CPU; if `0`, run-hour integration is inactive.
8. Main OB1 (SCL): use `scl/OB1_Main.scl`; bind the FB call to `DB_ConveyorCell`.
9. Compile all; download to CPU or PLCSIM.

## Files

| Path | Description |
|------|-------------|
| `types/ST_Diagnostics.scl` | Diagnostics UDT |
| `types/ST_HMI_Interface.scl` | HMI status UDT |
| `scl/FC_Scale_Analog.scl` | Analog scaling |
| `scl/FB_ConveyorCell.scl` | Conveyor FB |
| `scl/OB1_Main.scl` | Cyclic OB |
| `docs/io-mapping.md` | I/O list |
| `tags/PLC_Tags.csv` | Tag table |

## Notes

- If `TON` does not compile, use the timer type your library provides (`IEC_TIMER` / multi-instance) with the same `IN`, `PT`, `Q`.
- Machine safety (E-stop, STO) requires hardware and application design per EN ISO 13849 / IEC 62061; this logic is application-level only.
