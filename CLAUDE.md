# CLAUDE.md

ROS 2 Humble demos of the AGIMUS project: torque control of a Franka arm (and TIAGo Pro) with
`linear_feedback_controller` and the Crocoddyl/mim_solvers MPC of `agimus_controller`. Demo 07 is the code
of "Learning-Guided Force-Feedback Model Predictive Control with Obstacle Avoidance for Robotic Deburring"
(ICRA 2026, arXiv 2604.06133).

## Architecture

- `agimus_demos_common`: launch files (`launch/franka/franka_common*.launch.py`), controllers' parameters.
- `agimus_demos_controllers`: `FTCalibrationFilter`, a chained ros2_control controller (bias, tool weight, filter).
- `agimus_demo_02_simple_pd_plus`, `_03_mpc_dummy_traj`, `_08_collision_avoidance`: LFC at 1 kHz with a node
  that sends feed-forward torques and gains.
- `agimus_demo_07_deburring`: the MPC runs in Python inside ros2_control (`agimus_pytroller`), 500 Hz;
  `controller/deburring_controller.py` is the controller, `planner/deburring_path_planner.py` the node that
  plans (HPP or the diffusion model in `weights/`), inserts, ramps the force and generates the circular motion.
  `sequencer_node.py` sends the holes one by one. `config/plastic`, `config/metal`: OCP, weights, set points.
- `*.repos`: dependencies, all built into the authors' image `agimus_dev_container:humble-devel-control`.

## Docker (replication)

```bash
docker build -t osrr/agimus-project__agimus-demos:demo .
docker run --rm --cpus=3 --memory=24g osrr/agimus-project__agimus-demos:demo            # all stages
docker run --rm ... osrr/agimus-project__agimus-demos:demo bash -c '$DEMO/run_demo.sh pd'  # one stage
```

Stages: `pd` (demo 02), `mpc` (03), `collision` (08), `deburring` (07 with HPP), `diffusion` (the released
prior, inference only). Set `OUT` to a mounted folder to keep recordings and logs.

- `docker/demo/make_world.py`: the authors' `empty.sdf` with a lower real-time factor and, for demo 07, the workpiece.
- `docker/demo/run_motion.sh`, `run_deburring.sh`: start the authors' launch files headless and record.
- `docker/demo/recorder.py`, `evaluate.py`, `diffusion_check.py`: recording and scoring.
- `docker/demo/cpu_torch/sitecustomize.py`: makes `.cuda()` a no-op in the planner process.
