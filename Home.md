# Call10 Real-Audio PTT Lab

An open push-to-talk (PTT) research lab: real WebRTC audio through a LiveKit SFU, a server that enforces one speaker at a time, and **AMRE**, a standalone Dart engine that forecasts network trouble and plans around it.

![The lab during a live talk burst](https://raw.githubusercontent.com/nomanfindit/real-audio-PTT/main/docs/assets/lab-talking.png)

> **Research preview.** This is a local laboratory, not a production or certified communications system. See [[Project Status and Roadmap]] for exactly what works and what does not.

## Start here

| I want to... | Go to |
| --- | --- |
| Run the lab in a minute | [[Getting Started]] |
| Understand the moving parts | [[Architecture]] |
| Use the forecasting and deadline engine | [[AMRE Engine]] |
| Understand how one-speaker-at-a-time is enforced | [[Floor Control]] |
| Call the HTTP API or change settings | [[Control API and Configuration]] |
| Run tests and smoke checks | [[Testing]] |
| Run a comparison experiment | [[Experiments and Research]] |
| See where this could be deployed | [[Use Cases]] |
| Fix a problem | [[Troubleshooting and FAQ]] |
| Help out | [[Contributing]] |

## The 30-second version

```sh
git clone https://github.com/nomanfindit/real-audio-PTT.git
cd real-audio-PTT
docker compose up
```

Open http://127.0.0.1:8080 in two tabs, join both, and hold the talk button in one.

## What is in the repository

| Path | Purpose |
| --- | --- |
| `packages/amre_core` | AMRE: forecast, deadlines, capability and mode planning, route scoring |
| `packages/nrm_core` | Reactive resilience state machine |
| `apps/reference_ptt` | Flutter lab client (web, Android scaffold) |
| `services/floor` | Node.js session issuer and floor authority |
| `experiments` | Workload runner, acoustic probe, NetEm helper, statistics |
| `docs` | In-repository reference documentation |

## Principles

- **Real over simulated.** Live audio and RTC statistics come from an actual SFU connection. The synthetic lab is a separate, clearly labelled tab.
- **Measured over claimed.** Unmeasured values stay empty. Unsupported capabilities are reported as unsupported.
- **Targets are hypotheses.** Latency and recovery targets are things to test, not results.
