# CLAUDE.md

## What this is
`force_push`: a robot pushes an object along a path with a single contact point and only a force sensor as feedback.
Code of Heins and Schoellig, "Force Push: Robust Single-Point Pushing With Force Feedback", RA-L 2024 (arXiv
2401.17517). The tag `ral-revisions` (30 April 2024) holds the code of the published paper; `main` differs from it in the
README only. Older tags: `initial-ral-submission`, `icra23`.

## Layout
- `src/force_push/`: `control.py` (`PushController`, `AdmittanceController`, base inverse kinematics `RobotController`,
  dipole baseline), `path.py` (line and arc segments), `pyb_simulation.py` (PyBullet pusher, sliders, walls),
  `quasi_simulation.py` and `motion.py` (quasistatic model), `analysis.py` (metrics and plots of the simulations).
- `scripts/simulation/pyb_simulation_many.py`: the simulations of the paper. 243 scenarios for `--slider box|circle` and
  `--environment straight|corner|corridor`; gains, friction and initial states are constants at the top of the file.
- `scripts/simulation/process_sim_results.py`: maximum deviation and completion of a saved run.
- `scripts/experiment/`: controller node, calibration and plots for the real robot.
- `config/`: calibration of the real robot. `urdf/xacro/`: pusher of the simulation. `test/`: pytest.

## Build and run without Docker
ROS Noetic (the Python packages import `rospy`, `rospkg` and messages, also for the simulation),
`mobile_manipulation_central` in the same catkin workspace, and the patched PyBullet of `adamheins/bullet3` on
`PYTHONPATH` (see README). Then `python3 scripts/simulation/pyb_simulation_many.py --no-gui --save out.pkl`.
When a scenario fails the script opens an IPython shell.

## Docker (replication)
- `Dockerfile`: Noetic, CPU only, patched PyBullet built from source; the PyBullet of pip stays installed for comparison.
- `docker/run_demo.sh`: runs the cases and the evaluation; prints `[demo] RESULT: PASS|FAIL`.
- `docker/run_sim.py`: runs the unchanged `pyb_simulation_many.py` for one case without display, one file per scenario.
- `docker/evaluate.py`: compares with the curves of Fig. 6 and 7 (`paper_fig6_fig7.npz`: points and number of points of
  243 curves per panel, in metres, in the loop order of the script) and the poses of Fig. 8 and 9 (`paper_fig8_fig9.csv`),
  all read from the vector graphics of arXiv 2401.17517v2.
```
docker build -t osrr/utiasdsl__force_push:demo .
docker run --rm --cpus=3 --memory=24g osrr/utiasdsl__force_push:demo                # 96 scenarios, about 9 min
docker run --rm --cpus=3 --memory=24g -e FULL=1 osrr/utiasdsl__force_push:demo      # all 1458, about 2 h
docker run --rm --cpus=3 --memory=24g -e PYBULLET=stock osrr/utiasdsl__force_push:demo   # unpatched PyBullet
docker run --rm --cpus=3 --memory=24g -e SIM_ARGS="--surface-mu 0.5" osrr/utiasdsl__force_push:demo
```
Scenario number = 81 inertia + 27 contact friction + 9 y0 + 3 theta0 + s0, each 0 to 2 (`SELECT` takes these positions).

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/utiasdsl__force_push:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/utiasdsl__force_push:demo osrr/utiasdsl__force_push:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
