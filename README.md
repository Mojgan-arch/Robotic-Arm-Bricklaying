# Robotic Arm Bricklaying

![The simulated Franka Panda building a connected wave wall, course by course](assets/masonmind_connected_wave.gif)

A simulated Franka Panda arm that picks up bricks and builds walls in PyBullet. Each course is planned with RRT-Connect, placed with pick-and-place, and checked with RGB-D scans before the next course starts.

## What it does

- **Builds walls from a design.** A small JSON design describes the wall (number of courses, bond type, wave or straight pattern). A compiler turns it into brick poses and checks geometry, support and reachability before anything is built.
- **Plans motion.** RRT-Connect with collision checking plans each pick and place. The arm stops and replans if an obstacle moves into its path.
- **Checks its own work.** After each course, two RGB-D views are turned into a point cloud and matched to the expected bricks with ICP. Bricks that are out of tolerance are repositioned.
- **Uses LLM agents for decisions, not geometry.** Agents (a local Qwen model through Ollama, or OpenAI / Anthropic) turn a text request into a wall design and review progress during construction. All coordinates, joint angles and trajectories come from deterministic code, never from the language model.

## Results (simulation)

| Run | Outcome |
|---|---|
| Straight wall, 105 bricks | 105/105 placed, no collapse, max placement error 0.645 mm, 1 reposition |
| Wave wall, 80 bricks | 80/80 placed, max placement error 0.368 mm |
| Connected wave wall, 100 bricks | All 8 course scans accepted |
| Moving obstacle | Arm stopped, replanned and finished with zero obstacle contacts |
| Noisy placement | Mean error reduced from 7.3 mm to 0.44 mm after three repositions |

These are individual simulation runs, not statistical benchmarks, and the code has not been tested on a real robot.

### Benchmark: 36 simulated trials

Four system variants (B0 = baseline without supervision, up to B3 = full system with memory) were run across nine scenarios with mock agents.

<img src="assets/experiment_comparison.png" alt="Benchmark results for variants B0 to B3" width="600">

Completion without collapse or collision rose from 3/9 (B0) to 6/9 (B2, B3), and final displacement went down, at the cost of longer run times. B2 and B3 performed the same, so this run does not show a benefit from memory.

## Quick start

Requires Python 3.10+.

```bash
python -m venv .venv
.venv\Scripts\Activate.ps1          # Windows
pip install -e ".[dev,ifc,experiments]"
pytest
```

Run a demo:

```bash
python scripts/demo.py --milestone 4            # plan and build a wall with an obstacle
python scripts/demo.py --milestone 7 --scenario moving_obstacle
```

Or use the prepared Windows scripts:

```powershell
.\run.ps1 -Mode app      # web dashboard (Gradio) with the local LLM
.\run.ps1 -Mode test     # run the test suite
```

## Project structure

```
masonmind/     core package: design compiler, planner, perception, agents
configs/       YAML settings and example wall designs
scripts/       demos and inspection tools
experiments/   benchmark runs and plots
tests/         automated tests
```

## Tech

Python · PyBullet · RRT-Connect · Open3D (ICP) · RGB-D perception · Ollama / Qwen · Gradio · pytest

## More detail

The full technical notes, milestones and experiment logs are in [docs/DETAILS.md](docs/DETAILS.md). See also [PROJECT_SPEC.md](PROJECT_SPEC.md) and [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

---

*Simulation research software. Not a certified controller for real hardware.*
