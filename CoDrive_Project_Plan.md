# CoDrive — Distributed Cooperative Autonomous Driving

**Project specification | Python-first, simulation-only | Working title**

## 1. Project objective and scope

Build a multi-agent autonomous driving simulator that evaluates whether nearby vehicles can improve safety and environmental awareness by exchanging driving intentions and detected objects. Each vehicle remains independently controlled; there is no central driving brain. The simulator is an experimental software system, not a real-world driving controller.

**Research question:** How do decentralized V2V communication and cooperative perception affect simulated collision risk, hazard detection time, driving comfort and communication cost under imperfect network conditions?

### Operating modes (use the same underlying planner and sensor model)

| Mode | Behavior | Purpose |
|---|---|---|
| Independent | Local sensing only; communication disabled | Fair baseline |
| Intent sharing | Broadcast own state and proposed future trajectory | Anticipate and coordinate maneuvers |
| Perception sharing | Exchange detected objects; fuse local and remote observations | Detect occluded hazards sooner |
| Hybrid | Combine intent and object messages | Evaluate joint benefits and trade-offs |

Implement intent sharing first: its messages are simple, low-bandwidth and easy to debug. Then implement object-level cooperative perception, which enables awareness beyond a vehicle's own field of view. Prefer object-level (late) fusion over streaming camera/LiDAR data or neural features; raw and intermediate fusion add significant bandwidth, synchronization and ML complexity. The hybrid mode is the target, not an assumed winner.

### Technology choices

| Stage | Technologies |
|---|---|
| MVP | Python 3, Pygame (rendering), NumPy (math), Shapely (geometry), pytest |
| Evaluation | Pandas, Matplotlib; optionally SciPy for object association/optimization |
| Networking extension | Protocol Buffers; UDP or ZeroMQ for separate agent processes |
| Optional extensions | CARLA (3D physics/sensors), HighwayEnv (alternative lightweight simulator), SUMO (large traffic networks), FastAPI + React + WebSockets (dashboard), Docker, ROS 2, C++, PyTorch/YOLO |

**Decision:** Start with a custom 2D Pygame simulation for full control over sensing, network behavior and experiments. Use a headless simulation core independent of the renderer. CARLA is a stretch goal, especially on a Mac without a supported GPU setup. Do not introduce ML, cloud services, real sockets or 3D graphics until the core experiment works.

## 2. Architecture and engineering requirements

### Component responsibilities

- **Simulation world:** ground-truth road geometry, obstacles, vehicle physics, collision events, deterministic clock and scenario seeds. Only the environment and evaluator may access unrestricted ground truth.
- **Vehicle agent:** local sensor adapter → perception/tracking → local world model → prediction → motion planner → controller. Incoming messages feed the world model; outgoing messages contain only the agent's own state, intended trajectory or observations.
- **V2V network:** simulated range-limited publish/subscribe delivery, message queue, latency, packet loss and message expiry. The network may use true positions for delivery eligibility, but must not expose them to planners.
- **Evaluation and rendering:** record ground-truth outcomes; display local FOV, remote detections, planned paths, network messages and collisions. Rendering never changes simulation state.

### Simulation and planning

Use meters, seconds and radians; fixed timestep (suggested starting point: 0.05 s). Begin with two same-direction lanes and a simplified longitudinal/lateral motion model, bounded acceleration and smooth lane changes. Extend to a kinematic bicycle model and PID control only if needed. Each agent evaluates maintain-lane, braking and feasible lane-change trajectories over a configurable horizon (e.g., 3 s). Check predicted swept vehicle footprints, road boundaries, safe gaps and time-to-collision. Prefer safe braking over an unsafe swerve; no assumption that another car can yield in time. Emergency fallback must act locally without waiting for an acknowledgement. Use deterministic priority/tie-breaking to avoid reciprocal maneuvers. Treat other vehicles, pedestrians and animals as obstacles with predicted motion and uncertainty.

### Perception and message protocol

Local sensors use range, FOV angle and line-of-sight occlusion; start with geometric detections rather than camera-based recognition. Share detected objects in a common road/world coordinate frame with timestamp, confidence, velocity and uncertainty. Transform local observations when necessary, associate duplicate objects (distance/velocity gating initially; Hungarian matching and Kalman filtering later), predict observations forward to the current tick, and expire stale tracks. Do not use simulator ground-truth IDs for associating independently observed objects.

| Message | Minimum fields |
|---|---|
| Envelope | sender_id, sequence, type, timestamp, expiry/TTL |
| STATE / INTENT | pose, velocity, acceleration, maneuver, time-indexed proposed trajectory, emergency flag |
| OBSERVATIONS | list of sender-local track IDs, object class, position, velocity, confidence, uncertainty |

Start with typed Python dataclasses and an in-memory priority queue. Broadcast at a configurable rate (e.g., 10 Hz); reject stale/out-of-order messages, track delivery and drops, and simulate latency/loss/range. Initial example range: 100 m. Use local observations and conservative uncertainty bounds when messages are missing or conflict; remote reports are advisory, never commands. Initially share only locally sensed objects to avoid rebroadcast loops. Physical separation of agent processes is a later enhancement, not a requirement for logical decentralization.

## 3. Implementation roadmap

| Phase / target | Build | Acceptance criteria |
|---|---|---|
| 1 — Week 1: Core simulator | Fixed-step world, two lanes, vehicles, obstacles, acceleration/braking, lane changes, collision checks, Pygame view and headless runner | Two vehicles drive independently; scripted obstacle and collision events are repeatable from a seed. |
| 2 — Week 2: Local perception | FOV/range, occlusion, local tracks, obstacle prediction and candidate trajectory planner | Hidden objects are not visible to the agent; feasible braking and lane-change decisions respect road and motion limits. |
| 3 — Week 3: V2V layer | Typed messages, scheduled delivery, range, latency, packet loss, expiry and event logs | Tests verify out-of-range, delayed, dropped and expired messages; agents cannot access other agents' internal state. |
| 4 — Week 4: Intent coordination | Own-state and trajectory broadcasts, conflict detection, deterministic yielding, emergency fallback | Original animal-crossing scenario runs with communication on/off; unsafe merges are rejected even if messages are absent. |
| 5 — Weeks 5–6: Cooperative perception | Object messages, coordinate transforms, time alignment, association/fusion, stale-track removal; enable hybrid mode | A remote observation reveals an occluded hazard; duplicate detections merge; stale data expires; all four modes run. |
| 6 — Week 7: Benchmarking | Scenario runner, seeded batches, network/noise sweeps, metrics export, charts | Repeatable CSV/JSON results compare all four modes across identical scenario seeds and inputs. |
| 7 — Week 8+: Polish | README, architecture diagram, demo videos, charts and optional dashboard or CARLA adapter | A fresh clone can install, run tests, reproduce a demo and regenerate benchmark results. |

### Algorithm priorities

- First: vector geometry, ray casting/line-of-sight, time-to-collision, constant-velocity prediction, candidate trajectory scoring, priority queues and spatial queries.
- Later: IDM (car following), MOBIL (lane-change decisions), kinematic bicycle model, PID, Kalman filtering, Hungarian assignment, spatial hashing/KD-trees and MPC (model predictive control).

### Implementation discipline

Keep the rendering layer separate from physics and policy; make configuration data-driven. At every fixed tick, deliver due messages, take a consistent sensor snapshot, update agent beliefs, compute decisions from those beliefs, schedule broadcasts and apply all controls together. Avoid iteration-order advantages. Seed random streams for scenario generation, sensing and networking separately. Unit-test geometry, physics, protocol and planning; add deterministic integration tests at each milestone. Do not deliberately weaken the independent baseline to make communication appear beneficial.

## 4. Scenarios, experiments and success criteria

### Required scenarios

| Scenario | What to test |
|---|---|
| Emergency obstacle avoidance | Animal crosses in front of Car A while Car B occupies the adjacent lane; compare safe braking, yielding and feasible evasive trajectories. |
| Blind intersection | A building blocks Car A's view of a pedestrian/vehicle that Car B detects; measure advance warning. |
| Chain braking | A lead car brakes suddenly; following cars receive advance state/intent information. |
| Highway merge | Nearby agents coordinate speed/spacing without relying on guaranteed cooperation. |
| Network degradation / failure | Latency, dropped/stale/conflicting messages, disconnects, inaccurate observations and non-connected traffic; ensure local fallback. |

### Experimental design

Run the same four modes using paired seeds, scenario initial states, sensor model, vehicle dynamics and comparable planner settings. Begin with deterministic demonstrations, then hundreds or thousands of randomized trials. Vary starting speeds, traffic density, obstacle timing, visibility and connected-vehicle penetration. Suggested initial network sweep: latency 0/50/100/200/300/500 ms; loss 0/5/10/25%; range 25/50/100/200 m; connected share 0/25/50/100%. These are proposed experimental settings, not validated real-world V2X parameters. Start with one-variable sweeps, then selected combinations to limit runtime. Record seeds and configurations; include failure cases, uncertainty intervals and per-scenario comparisons.

| Metric | Definition / reporting |
|---|---|
| Collision rate | Trials with at least one collision / total trials; separate obstacle and vehicle collisions |
| Near misses / min TTC | Predefine near-miss threshold; report minimum predicted time-to-collision or separation |
| Hazard detection lead time | Difference in first valid hazard detection time versus local-only baseline |
| Comfort | Peak deceleration and lateral acceleration; jerk (rate of change of acceleration) |
| Efficiency | Travel time, average speed and traffic throughput where applicable |
| Communication cost | Messages/bytes per second, delivery ratio, latency and stale-message count |
| Runtime | Simulation steps per second and per-agent planning time |

### Definition of done

A reproducible experiment compares independent, intent-only, perception-only and hybrid approaches; visual demos illustrate both original and occluded-hazard scenarios. Include adverse cases where cooperation does not help or makes outcomes worse. Report measured values only, with limitations (simplified sensors, dynamics, communication and non-certified planning). No requirement to achieve a predetermined safety improvement. The result is evidence about this simulation, not proof of real-world safety.

## 5. Repository, handoff and portfolio deliverables

### Suggested repository layout

```text
CoDrive/
  simulation/    environment.py, physics.py, renderer.py
  agents/        vehicle.py, perception.py, prediction.py,
                 planner.py, controller.py
  communication/ network.py, messages.py, protocol.py
  fusion/        object_tracker.py, coordinate_transform.py, world_model.py
  scenarios/     emergency_swerve.py, blind_intersection.py,
                 highway_merge.py, chain_braking.py, network_failure.py
  evaluation/    benchmark.py, metrics.py, visualization.py
  tests/         configs/         dashboard/ (optional)
  main.py        requirements.txt   README.md   CoDrive_Project_Plan.md
```

### Start in VS Code / Codex

From the CoDrive repository root, create a local Python virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pygame numpy shapely pytest
```

Proposed CLI contract (implement incrementally): `python main.py --scenario emergency_swerve --mode independent --seed 42`; add `--headless`, remaining modes and config flags later. Use `python -m pytest` for tests. Add evaluation dependencies when needed; document supported Python version and pin reproducible dependency versions.

**Initial Codex prompt:** Read CoDrive_Project_Plan.md and inspect the repository. Implement Phase 1 only. Propose a short implementation plan, create the minimal module structure and fixed-step headless simulator, add a simple Pygame renderer, and write deterministic tests for movement, braking and collision detection. Keep agents isolated from unrestricted world state and leave later phases unimplemented. Run tests, report changes and limitations, and document how to run the demo before proceeding to Phase 2.

### Portfolio outputs and target resume claims

Deliver a GitHub README with installation/CLI instructions, architecture diagram, side-by-side demo, benchmark plots, reproducible configs, tests and limitations. Target bullets (revise to reflect implemented features and measured results):

- Engineered a decentralized multi-agent driving simulator with range-limited V2V communication and independently controlled vehicle agents.
- Developed cooperative perception and trajectory coordination algorithms for occluded hazards and conflicting maneuvers; modeled latency, packet loss and stale observations.
- Benchmarked four driving architectures over [N] seeded trials; reported [measured collision-rate change], [detection lead time] and communication overhead.

### Reference projects and documentation

- OpenCDA (cooperative driving): https://opencda-documentation.readthedocs.io/en/latest/
- OpenCOOD (object detection/fusion): https://github.com/CAVISE/OpenCOOD
- V2X-Real (datasets): https://mobility-lab.seas.ucla.edu/v2x-real/
- ETSI Collective Perception Service: https://www.etsi.org/deliver/etsi_ts/103300_103399/103324/02.01.01_60/ts_103324v020101p.pdf
- Pygame: https://www.pygame.org/docs/ | HighwayEnv: https://highway-env.farama.org/
- CARLA: https://carla.org/ | SUMO: https://sumo.dlr.de/docs/

Use references to inform the design, not as substitutes for implementing and understanding the core algorithms. The name, schedule, parameters and file layout are proposed defaults that can be revised as the project evolves.
