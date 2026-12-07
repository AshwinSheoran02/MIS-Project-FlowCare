# FlowCare

Live: https://flowcare-twin.vercel.app

FlowCare is an AI patient-flow platform for hospitals: a live 3D digital twin that uses IoT data to find blocked beds, predict bottlenecks and clear them with an AI agent. It is the prototype for an MIS group project (Section F, Group 7) that proposes FlowCare as a new digital venture for Sanjeevani Health, an illustrative hospital chain in Delhi.

![Operations view](docs/screenshots/flowcare_operations_tps.png)

## Three levels, one data source

| View | Who | Sees | Withheld |
|---|---|---|---|
| Leadership (EIS) | CEO, CFO, board | Hospital-wide KPIs, targets, 12-month trend, revenue, exceptions | Patient names, bed-level events, family messages |
| Unit managers (DSS) | Heads of unit | Bottleneck root cause, recommended actions, 24-hour forecast, what-if | Patient identities, clinical details, revenue |
| Operations (TPS) | Shift supervisor | Every bed, patient, transaction, vital-sign alert and AI task | Revenue, targets, long-term trends |

## What the prototype shows

- A 3D twin of Sanjeevani Heart Hospital, New Delhi: emergency, theatres, ICU, step-down, general ward, radiology, lab, discharge lounge and reception
- Bed and machine status: available, in use, not available, out of service
- Doctors, nurses and technicians with free or busy status; crowding in waiting areas
- An IoT layer: bed sensors, wearables, staff badges and machine telemetry sending data to room gateways and an edge data hub
- An AI agent that drafts discharge summaries, insurance claims and family WhatsApp messages (English and Hindi) for a doctor to sign, suggests early transfers and pages the on-call doctor
- A 24-hour occupancy forecast with a what-if planner and a with-AI vs without-AI comparison
- Alerts limited to roughly one a minute, filtered by level

All patients, staff and figures are simulated. Patient flow runs at demo pace (1 second equals 1 minute); the clock shows real time.

## Run it

It is a single static page with no build step. Open `index.html` in a browser, or serve the folder:

```
npx serve .
```

three.js 0.147 and IBM Plex Sans load from public CDNs.

## Deploy

Import this repository in Vercel as a static project (framework preset: Other, no build command, output directory `.`).
