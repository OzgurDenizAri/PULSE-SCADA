# PULSE — Industrial SCADA/HMI for Custody Transfer

PULSE is a desktop SCADA/HMI application for **batch loading operations at petroleum terminals**.
It reads Coriolis flowmeters in real time, controls the batch, and produces a legally valid ticket for every loading.

> **Source code is proprietary and not publicly available.** This repository documents the system's purpose, architecture and design decisions.

![PULSE running against a real Coriolis flowmeter](Screenshots/BENCH-TEST.jpg)

*Bench test with a real Coriolis flowmeter and transmitter*

![Main operator screen](Screenshots/PULSE%20MARINE.png)

*Main operator screen: live measurements, batch control, ticket and reporting actions*

![Process log](Screenshots/SCADA-PROSES.png)

*Process log: per-cycle readings, Modbus response times and read failures*

![Diagnostics](Screenshots/SCADA-DIAGNOSTIK.png)

*Diagnostics: live gauges, trends and event log*

## What is custody transfer?

Custody transfer is the point where a product changes hands — e.g. fuel loaded from a terminal tank into a tanker truck.
The measured quantity is the basis for invoicing, so the system must be **accurate, auditable and tamper-resistant**.
Those requirements drive most of PULSE's design.

## Architecture

```mermaid
flowchart LR
    M1[Coriolis flowmeter<br/>Skid 1] -- RS-485 / Modbus RTU --> W1[Port polling worker]
    M2[Coriolis flowmeter<br/>Skid 2] -- RS-485 / Modbus RTU --> W2[Port polling worker]
    W1 --> R[Skid runtime<br/>batch state machine]
    W2 --> R
    R --> UI[PyQt6 operator HMI<br/>live values & trends]
    R --> DB[(SQL Server)]
    DB --> T[PDF batch ticket]
    DB --> X[Excel export]
```

## Features

- **Multi-skid operation:** one polling worker per serial port, independent runtime per skid
- **Live monitoring:** mass flow, totalizers, density and temperature with real-time trends
- **Net mass calculation** from totalizer deltas at batch start and end
- **Regulation-compliant PDF tickets** following Turkish metering regulations, with full Turkish character support
- **Excel export** for batch history and reporting
- **Protected configuration:** device and skid definitions locked behind a service password

## Design decisions for data integrity

| Decision | Why |
|---|---|
| Measurement fields are immutable once written | A recorded quantity must never be silently edited |
| Batches are cancelled with a flag, never deleted | Every loading leaves an audit trail |
| Reference + snapshot write pattern | The ticket always reflects the exact values at the time of loading, even if master data changes later |
| Only whitelisted admin fields are editable | Corrections are possible without touching measured values |
| Correctness over speed | In custody transfer, a wrong number costs more than a slow screen |

## Tech stack

- **Language / UI:** Python, PyQt6, pyqtgraph
- **Field communication:** Modbus RTU over RS-485 (pymodbus)
- **Database:** Microsoft SQL Server
- **Documents:** ReportLab (PDF), openpyxl (Excel)

## Status

Core measurement, batch and ticketing features are complete and tested against real flowmeters.
