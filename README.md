<div align="center">

# Embedded AI Validation Platform

**Follow a release decision back to the tests that support it.**

Run a validation mission, compare its firmware tests, TinyML benchmarks,
sensor replays, power traces, and timing budgets with a known-good baseline,
and inspect what blocks the release. EAIV keeps the evidence together for review.

Built by [Vers3Dynamics](https://vers3dynamics.com). Open source, hardware-aware,
and runnable entirely in simulation.

Python 3.12+ · Typed Python (mypy) · [MIT license](LICENSE) · [CI](https://github.com/topherchris420/embedded-ai-validation-platform/actions/workflows/ci.yml)

**[Run a simulated mission](#quick-start)** · [Understand the gate](#what-a-green-gate-means) · [Hardware status](#supported-hardware) · [Guide](docs/getting-started.md)

Application areas: robotics, autonomous systems, industrial automation,
medical devices, IoT, and edge-AI research.

<img src="docs/images/dashboard-preview.png" alt="EAIV Mission Control dashboard for reviewing release validation evidence" width="1000" />

*EAIV Mission Control — release verdict, run status, budget headroom, and
the prioritized diagnosis, over a guided workflow that goes from choosing a
target to deciding whether to ship.*

</div>

## Quick start

Three commands from clone to a diagnosed validation result — no hardware,
no model weights, no emulator:

```bash
git clone https://github.com/topherchris420/embedded-ai-validation-platform.git
cd embedded-ai-validation-platform
pip install -e ".[all]"

eaiv doctor      # is this machine ready? what's missing, and how to fix it
eaiv demo        # three real simulated runs: reference, candidate, and a failure
eaiv dashboard   # open EAIV Mission Control on the results
```

`eaiv demo`'s third run fails on purpose — its sensor stream is degraded
until the fusion filter genuinely leaves its error envelope — so there is a
real failure to diagnose. Every metric it produces is labelled
**simulated**, because none of it was measured on hardware.

Prefer the terminal?

```bash
# Every suite against the simulated device
eaiv run --config configs/sim.yaml --suite all

# The full recorded pipeline: validate -> telemetry -> gate -> promote
eaiv pipeline --config configs/sim.yaml --telemetry-duration 2 --save-baseline first
eaiv pipeline --config configs/sim.yaml --baseline first

# Inspect and compare what was recorded
eaiv runs list
eaiv runs show <run-id>
eaiv runs compare <baseline-run-id> <candidate-run-id>
```

See [docs/getting-started.md](docs/getting-started.md) for the guided
version, including moving from the simulator to real hardware.

## Capabilities

| Subsystem | Function |
|-----------|----------|
| Firmware testing | Flash, boot, and pattern-match firmware over serial, J-Link, QEMU, or an in-process simulated device |
| TinyML benchmarking | Latency distribution (p50/p90/p95/p99), throughput, startup time, output stability, model size, MAC estimate for `.tflite`/`.onnx` (mock fallback for dry runs) |
| Memory analysis | Static ELF ROM/RAM footprint, model flash cost, TFLite tensor-memory floor, budget gates |
| Power measurement | Mean/peak draw and energy per inference through the `power_monitor` plugin interface (simulated monitor plus INA226/PPK2 drivers; mock transports explicitly labelled) |
| Sensor fusion | Complementary, Mahony, Madgwick, 1-D Kalman, and 4-state EKF filters scored against ground-truth replay datasets (RMSE, drift) |
| Real-time profiling | WCET, jitter, and deadline-miss analysis from task telemetry |
| Hardware-in-the-loop | Deterministic fault injection (Gaussian noise, packet loss, timing jitter, sensor outages) over replayed or synthetic sensor streams |
| Telemetry | Typed serial protocol, per-board adapter plugins, capture to CSV, per-field statistics, sampling-rate and gap analysis |
| Evidence gates | Direction-aware comparisons that block failed suites, lost coverage, invalid numbers, target changes, and changed metric definitions; actionable CLI/dashboard explanations |
| Validation runs | Every run recorded with a manifest, event log, artifacts, and the resolved config that produced it; interrupted runs are detected, not left "running" |
| Diagnosis | Deterministic insight engine: evidence-backed findings with impact, confidence, and the next action — ordered by an explicit priority table |
| Measurement provenance | Every metric labelled measured, simulated, estimated, or mock, with its source (device, host, simulator, static analysis, dataset) |
| Release decision | Compatibility-checked run comparison (target, provenance, input hashes, suite coverage) with a recommendation and Markdown/JSON export |
| Mission Control | Guided Streamlit workflow: build a mission, launch it, watch it live, read the diagnosis, compare, promote a baseline |

## What a green gate means

A comparison passes only when the reports contain valid shared evidence,
the candidate preserves baseline coverage, and no eligible metric worsens
beyond the allowance. Each blocker names the affected suite or metric.

- **Missing is a failure:** removing a slow metric or skipping a previously
  executed suite cannot make a candidate look better.
- **Definitions travel with measurements:** declared units, directions,
  provenance, and sources must agree. Legacy reports remain readable.
- **Promotion preserves trust:** failed or malformed reports cannot replace
  a baseline; accepted snapshots are written atomically.
- **Device readiness needs device evidence:** host timings, mock transports,
  synthetic datasets, and unknown origins remain explicit. A passing
  simulation does not establish hardware readiness.

The verdict covers the executed workload and configured thresholds. It is
not a certification or a guarantee outside that scope. See the
[evidence-gate contract](docs/evidence-gates.md) for exact behavior and CI examples.

## Repository layout

```
embedded-ai-validation-platform/
├── firmware/           # PlatformIO validation firmware (C++ HAL + app)
│   ├── include/eaiv/   # Board/IMU/filter abstraction headers
│   └── src/main.cpp    # Serial test-protocol application
├── datasets/           # Committed replay datasets + metadata sidecars
│   └── imu/            # Seeded IMU logs with ground-truth orientation
├── benchmarks/suites/  # Benchmark definitions as config (YAML)
├── configs/            # Run profiles (default, sim, stm32h7, ...)
├── dashboard/          # Streamlit dashboard (UI layer only)
├── docs/               # Guides and reference documentation
├── examples/           # Runnable example scripts
└── src/eaiv/           # Python package
    ├── plugins/        # Plugin registry + base classes
    ├── core/           # Orchestrator, pipeline, reporter, regression,
    │                   #   baseline, comparison, metrics, report schema
    ├── runs/           # Run manifests, events, cancellation, run store
    ├── insights/       # Deterministic diagnosis + release verdict
    ├── configspec/     # Config schema, validation, presets, missions
    ├── diagnostics/    # `eaiv doctor` checks and the guided demo
    ├── targets/        # Hardware targets (qemu, serial, jlink, sim)
    ├── firmware/       # Flashing and firmware test execution
    ├── tinyml/         # Inference benchmarks
    ├── benchmarks/     # Memory footprint suite
    ├── power/          # Power monitor interface + simulated monitor
    ├── sensor_fusion/  # Fusion filters + replay experiments
    ├── datasets/       # Dataset generator, metadata schema, validation
    ├── telemetry/      # Protocol parser, adapters, providers, collector
    ├── sensors/        # Sensor abstractions and virtual/hardware drivers
    ├── hil/            # Fault models, simulator, HIL suite
    ├── dashboard/      # Typed data layer + Mission Control UI
    └── rt_perf/        # Real-time profiling
```

## Installation

```bash
pip install -e .              # core
pip install -e ".[all]"      # everything below
pip install -e ".[dev]"      # pytest, ruff, black, mypy
pip install -e ".[jlink]"    # pylink-square for J-Link targets
pip install -e ".[tinyml]"   # onnxruntime / tflite-runtime
pip install -e ".[dashboard]"# streamlit, plotly, pandas
```

Requires Python 3.12+. Firmware builds additionally require PlatformIO
(`pip install platformio`).

## CLI reference

```bash
# Suite execution (exit code 0 iff all suites pass)
eaiv run --config <cfg> --suite firmware|tinyml|fusion|hil|memory|rt|all
eaiv run --config <cfg> --suite firmware,rt   # several suites, comma-separated

# End-to-end pipeline with per-stage results and regression gate
eaiv pipeline --config <cfg> [--build-env esp32] [--baseline NAME]
              [--save-baseline NAME] [--telemetry-duration N]

# Hardware
eaiv flash build/firmware.elf --config <cfg>
eaiv monitor --config <cfg> --duration 10 [--summary] [--csv out.csv]

# Datasets (deterministic: same seed produces an identical file)
eaiv datasets generate --profile gentle --duration 20 --seed 42 -o log.csv
eaiv datasets validate datasets/

# Regression gating
eaiv baseline save reports/latest.json --name release-1
eaiv baseline list                      # list all stored baselines
eaiv baseline show release-1            # print payload for a named baseline
eaiv compare baselines/release-1.json reports/latest.json --max-regression-pct 10
eaiv compare baselines/release-1.json reports/latest.json --format json
eaiv compare baselines/release-1.json reports/latest.json --format markdown

# Recorded runs
eaiv runs list                          # every recorded run, newest first
eaiv runs show <run-id> [--logs]        # stages, artifacts, and the diagnosis
eaiv runs compare <base-id> <cur-id>    # [--format text|markdown|json]

# Configuration
eaiv config validate <cfg>    # field-by-field, with fixes and exit codes
eaiv config resolve  <cfg>    # after `inherit:` merging
eaiv config presets           # the built-in mission presets

# Operations
eaiv doctor                   # diagnose the environment, with fixes
eaiv demo                     # a complete simulated validation history
eaiv dashboard                # launch EAIV Mission Control

# Introspection
eaiv show --config <cfg>      # resolved configuration (after inherit)
eaiv plugins                  # all registered plugins
eaiv targets                  # target backends only
```

`eaiv run` is unchanged and writes report artifacts only. `eaiv pipeline`
additionally records the run under `reports/runs/<run-id>/`; pass
`--no-record` to opt out.

## Supported hardware

| Board | Architecture | Status |
|-------|--------------|--------|
| ESP32 | Xtensa LX6 dual-core, 240 MHz | Supported; firmware built in CI |
| ESP32-S3 | Xtensa LX7 dual-core, 240 MHz | Supported; firmware built in CI |
| STM32H743 (Nucleo) | Arm Cortex-M7, 480 MHz | Supported; firmware built in CI |
| Raspberry Pi Pico | RP2040, dual Cortex-M0+, 133 MHz | Supported; firmware built in CI |
| Raspberry Pi Zero 2 W | Quad Cortex-A53 (Linux) | Planned (requires SSH target backend) |

Adding a board requires a PlatformIO environment plus, if no existing
transport fits, a `target` plugin — no framework changes. See
[docs/hardware-support.md](docs/hardware-support.md).

## Benchmark metrics

| Metric | Source | Unit |
|--------|--------|------|
| Inference latency (mean, p50, p90, p95, p99, min, max, stdev) | `tinyml` suite | ms |
| Throughput / FPS | `tinyml` suite | inferences/s |
| Startup time (cold load to first inference) | `tinyml` suite | ms |
| Confidence stability (output variance across repeated fixed-input runs) | `tinyml` suite | output units |
| Model size | `tinyml` suite | bytes |
| Estimated MACs | `tinyml` suite | count |
| Mean/peak power, energy per inference | `power_monitor` plugin | mW, mJ |
| ROM, static RAM, model flash cost | `memory` suite (ELF analysis) | KB |
| TFLite tensor-memory floor | `tinyml` suite | KB |
| On-device fusion update time | firmware `bench` command | µs |
| Boot time, free heap | firmware protocol (`U`/`M` lines) | ms, bytes |
| WCET, jitter, deadline misses | `rt` suite | µs, count |

Reports embed everything needed to reproduce and compare a run: target
identity, resolved configuration, host and git revision, SHA-256 hashes of
the model/firmware/dataset, the thresholds applied, and each metric's unit,
direction, and provenance. Output formats: console, JSON, CSV (long
format), Markdown, HTML.

**Simulated results are never presented as hardware measurements.** Every
metric declares whether it was `measured`, `simulated`, `estimated`, or
`mock`, and where it came from. TinyML timings are host-side even with a
real runtime; QEMU counts as simulated because an emulator models timing
rather than exhibiting it; the RT profiler labels its synthetic-trace
fallback. Metrics labelled `mock` on either side are informational. A change in declared
provenance still blocks comparison; mock workload energy is also labelled `mock`.

Metric definitions and reproducibility rules:
[docs/benchmarking.md](docs/benchmarking.md). Schema, storage, and
provenance details: [docs/runs-and-reports.md](docs/runs-and-reports.md).

## Plugin system

Targets, fusion filters, fault models, power monitors, telemetry adapters,
and validation suites are plugins resolved through a single registry;
extending the platform requires no core changes:

```python
from eaiv.plugins import register_plugin
from eaiv.plugins.targets import Target, TargetInfo

@register_plugin("my_board", "target", "My custom board support")
class MyBoardTarget(Target):
    def flash(self, binary: str) -> None: ...
    def reset(self) -> None: ...
    def run_command(self, cmd: str, timeout_s: float = 5.0) -> str: ...
    def read_serial(self, duration_s: float) -> str: ...
    def info(self) -> TargetInfo: ...
```

External packages contribute plugins through the `eaiv.plugins`
entry-point group. `eaiv plugins` lists everything registered. Interface
contracts and packaging: [docs/plugin-development.md](docs/plugin-development.md).

## Datasets

Replay datasets in [`datasets/imu/`](datasets/) are generated by a seeded
synthetic trajectory generator and are bit-for-bit reproducible. Each CSV
carries a `metadata.json` sidecar (sensors, units, sampling rate,
ground-truth columns, version, license, generator parameters) validated in
CI by `eaiv datasets validate`.

```csv
t_s,gx,gy,gz,ax,ay,az,roll_ref_deg,pitch_ref_deg
0.000000,0.190483,0.014057,0.008969,0.006064,0.001517,1.002614,0.0000,0.0000
```

Gyroscope rates are rad/s; accelerometer values are in g; ground-truth
orientation enables exact RMSE scoring of fusion filters.

## Testing

```bash
python3 -m pytest tests/ -v                         # full suite, hardware-free
python3 -m pytest tests/ --cov=src/eaiv --cov-report=html # with coverage
mypy src/eaiv && ruff check . && black --check .   # static checks
```

Every subsystem has a hardware-free test path via the simulated target,
the mock inference runtime, and committed replay datasets. The suite covers
run-manifest serialization, report-schema migration, event ordering,
cancellation, config validation, insight generation, comparison
compatibility, path-safety guards, HTML escaping, and a full simulated
mission end to end — all deterministic.

## Continuous integration

GitHub Actions workflows run on every push and pull request:

- Lint and types: ruff (explicitly pinned rule set), black, mypy
  (`disallow_untyped_defs`, `check_untyped_defs`, `warn_return_any`,
  `no_implicit_optional`; not `strict` — see `[tool.mypy]` in
  `pyproject.toml` for the exact flags)
- Tests with coverage on Python 3.12
- Firmware builds for all four supported boards
- Documentation link validation and dataset validation
- Simulated benchmark run published to the job summary, with report
  artifacts uploaded

## Documentation

- [Getting Started](docs/getting-started.md)
- [Architecture](docs/architecture.md)
- [Runs, Reports, and Events](docs/runs-and-reports.md)
- [Evidence Gates and CI Exports](docs/evidence-gates.md)
- [Benchmarking Guide](docs/benchmarking.md)
- [Usage Guide](docs/usage.md)
- [Configuration Reference](docs/config-reference.md)
- [Supported Hardware](docs/hardware-support.md)
- [Developer Guide](docs/developer-guide.md)
- [Plugin Development](docs/plugin-development.md)
- [HIL Testing](hil/README.md)
- [Firmware](firmware/README.md)
- [Benchmarks](benchmarks/README.md)
- [Dashboard](dashboard/README.md)
- [Examples](examples/README.md)
- [Migration Plan / ADR](docs/migration-plan.md)
- [Roadmap](ROADMAP.md)
- [Contributing](CONTRIBUTING.md)

## License

MIT — see [LICENSE](LICENSE).

## Related projects

- [TensorFlow Lite Micro](https://www.tensorflow.org/lite/microcontrollers)
- [ONNX Runtime](https://onnxruntime.ai/)
- [PlatformIO](https://platformio.org/)
- [MLPerf Tiny](https://mlcommons.org/en/influence-tiny-benchmarks)
