# I/O mapping — conveyor cell

Hardware: S7-1214C DC/DC/DC (or similar) plus analog input for speed if used. Adjust addresses to match the device configuration.

## Digital inputs (`%I`)

| Tag | Address | Meaning |
|-----|---------|--------|
| `DI_EStopOK` | I0.0 | TRUE = E-stop chain OK for application logic |
| `DI_StartPB` | I0.1 | Start / jog |
| `DI_StopPB` | I0.2 | Stop (TRUE = stop active) |
| `DI_ResetPB` | I0.3 | Fault reset (rising edge in FAULT) |
| `DI_ModeAuto` | I0.4 | TRUE = Auto |
| `DI_SensorEntry` | I0.5 | Optional infeed sensor |
| `DI_SensorExit` | I0.6 | Optional exit sensor |

## Analog input — motor speed (`%IW`)

| Tag | Address | Meaning |
|-----|---------|--------|
| `IW_MotorSpeedRaw` | IW64 (example) | Raw 0..27648 → `FC_Scale_Analog` → `qMotorSpeedPct` [%] |

Scaling is linear raw-to-percent in the FC; drive telegram or module scaling may replace this on site.

## Digital outputs (`%Q`)

| Tag | Address | Meaning |
|-----|---------|--------|
| `DO_Motor` | Q0.0 | Motor / contactor |
| `DO_Running` | Q0.1 | Run lamp |
| `DO_Fault` | Q0.2 | Fault lamp |
| `DO_Warning` | Q0.3 | Warning / siren during STARTING |
| `DO_CriticalFault` | Q0.4 | Critical fault (E-stop in RUNNING) |

## System

| Tag | Source | Meaning |
|-----|--------|--------|
| `OB1_PREV_CYCLE` | OB1 cycle time (DInt, µs) | Previous scan time; `Stat_RunHours` integration in RUNNING |

## HMI

`DB_ConveyorCell.qstHMI.*` or global tags linked to the instance DB.

## Reset in FAULT

E-stop OK and rising edge on `DI_ResetPB` in state 4.

Machine safety (E-stop, STO) is defined in hardware and standards (e.g. ISO 13849); this table is application I/O only.
