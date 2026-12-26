# Spring-Driven Deployable Solar Panel Hinge

**[Open the live 3D simulation](https://reva572.github.io/solar-panel-hinge/)**

## Run locally

Open a terminal in the folder containing `index.html` and run

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in a WebGL-capable browser. Windows users can substitute `py -m` for `python3 -m`. Stop the server with Ctrl+C. There is no build step. Internet access is needed to load Three.js 0.160.0 and OrbitControls from jsDelivr. Test the classroom connection before presenting.

## Inspect the mechanism

- Use **Overview**, **Hinge**, **Top**, **Front**, **Side** or **Latch** to aim the camera. Drag to orbit. **Part labels** and **Dimensions** switch between component names and sizes.
- Drag **Manual angle** to pause and position the panels. The preview shows spring torque and power at that angle. At 45° with the default Sun direction, each panel produces 8.66 W. The graphs retain the simulated motion.
- **Exploded view** separates the panels, pins and springs for inspection. The offsets are illustrative. Choose **Return to simulation** to restore the previous pose. If the run was moving, use **Resume**. The guided tour uses its own demonstration poses.

## A three-minute demonstration

1. Start **Guided tour**. Point out the orange restraint at the free edge, then the pin and gold spring. The tour pauses the run and uses illustrative poses. Readouts remain attached to the paused run. Exit returns to the simulation.
2. Choose **Normal**. The default **0.025×** speed stretches the opening motion to about 9.6 seconds. Press **Release panels** to clear the burn wires. The yellow arrow points toward the Sun. The cyan arc shows opening torque as a fraction of its starting value. Watch it shrink even as the panel gains speed.
3. Use the central **Release / Pause / Resume** button or press **Space** during motion. The angle gauge freezes at the current opening. Press **Resume** to continue. **Step** advances one millisecond and leaves playback paused. **How it works** substitutes current numbers into the equations. Resume and compare the saved impact speed with the zero speed after locking.
4. Choose **Top**. Tilt the Sun to 60°. Each deployed panel produces half its face-on power. Drag to orbit and scroll or pinch to zoom.
5. Compare **No damping** with **Normal**. Removing damping raises impact energy from about 20 to 45 mJ per panel. Then release **Weak spring**. Its starting torque is only 0.01178 N·m against 0.012 N·m of friction.
6. To show a *partway* stall, start from Normal, open **Hinge settings** and set friction to 0.021 N·m and damping to 0.006 N·m·s/rad. The panels open to about 74.85° before stopping.

Use **Replay** after a run to repeat it with the same settings. Open **Hinge settings** to change mass, stiffness, rest angle, friction or damping. Mechanical edits re-stow both panels. Sun tilt and playback speed can change during a run. Reset restores the Normal defaults, 0.025× playback, initial camera, graphs and readouts. On small screens use the bottom buttons to show or hide each side panel. Hover or focus a parameter or readout for help.

## What the model calculates

The fixed 3U frame measures 100 × 100 × 340.5 mm. Two identical rigid panels are mounted on opposite sides. Each is 0.300 m along the pin and extends L = 0.100 m from pin to tip. One solution drives mirrored rotations about the two pins. Outputs are **per panel**. Geometry is drawn in millimetres. Dynamics use SI units and radians.

| Symbol | Meaning | Normal value |
|---|---|---:|
| m | Mass | 0.15 kg |
| k | Torsional stiffness | 0.020 N·m/rad |
| θᵣ | Relaxed spring angle | 135° = 2.35619 rad |
| F | Dry friction torque limit | 0.003 N·m |
| c | Viscous damping coefficient | 0.002 N·m·s/rad |
| β | Sun tilt from the deployed normal | 0° |

The long hinge lies along X. Opening angle θ runs from 0 to π/2, and ω = dθ/dt. A uniform thin panel rotating about its edge has **I = mL²/3 = 0.0005 kg·m²**. The distance perpendicular to the hinge determines inertia.

The spring torque is **Tₛ = k(θᵣ − θ)**. At rest static friction balances it up to F. While opening, **I dω/dt = Tₛ − F − cω**. Dry friction opposes motion. The allowed rest angles keep Tₛ nonnegative, so a panel that stops before the latch cannot reverse under this model. A stall or an initial inability to move gives **Deployment failed**.

The minimum torque is at 90°. Static margin **M = k(θᵣ − π/2)/F − 1** is 4.24 by default. A negative margin permits a stall, though momentum may carry a moving panel to the latch. With zero friction the display shows ∞ for positive minimum torque and Undefined for 0/0.

### Timing and energy

The illustrative wire delay lasts 0.100 simulated seconds. It plays at a minimum of 0.25× so the wait before motion stays under half a second. The motion clock begins when the restraints clear. An accumulator converts elapsed frame time at the chosen playback speed into fixed 0.001 s steps. The dashed curves are a separate prediction from the same solver. The solid curves show the actual simulated history.

For each step h the implicit midpoint method solves for midpoint speed

```text
v = [ω + h(Tₛ − F)/(2I)] / [1 + hc/(2I) + h²k/(4I)]
θ_new = θ + hv
ω_new = 2v − ω
```

Bisection locates zero speed or 90° within the final step. For asymptotic stalls the numerical cutoffs are speed below 10⁻⁷ rad/s and absolute acceleration below 10⁻⁶ rad/s². At the latch, speed and **K = Iω²/2** are saved immediately before locking. The model then sets ω to zero. Latch shock and bounce are idealised. The removed energy does not determine peak latch force.

Check the energy budget before the latch absorbs K. Spring energy released is **ΔU = k[θᵣ² − (θᵣ − θ)²]/2**. Dry friction dissipates Fθ. Viscous loss accumulates as Σ c v² h. In the Normal run, per panel,

```text
0.04934802 J released
= 0.02038857 J kinetic + 0.00471239 J friction + 0.02424706 J damping
```

### Illumination

The Sun direction is (sin β, cos β, 0). Outward cell normals are (0, sin θ, ±cos θ). Their dot product gives cos φ = sin θ cos β, where φ is the incidence angle. With A = 0.030 m² and 30% efficiency, **P = 1361 W/m² × A × 0.30 × max(0, cos φ)**. Face-on power is 12.249 W per panel or 24.498 W total. Shadowing is ignored.

## Checks run

Times exclude wire release. Each variation changes only the listed Normal parameters.

| Case | Result | Impact speed |
|---|---:|---:|
| Normal | Latched in 0.23932 s | 9.031 rad/s |
| k = 0.030 N·m/rad | Latched in 0.18603 s | 12.271 rad/s |
| m = 0.25 kg | Latched in 0.29651 s | 7.707 rad/s |
| No damping | Latched in 0.20217 s | 13.362 rad/s |
| Weak spring / high friction | Failed at 0° | No impact |
| F = 0.021 N·m, c = 0.006 N·m·s/rad | Failed at 74.85° | No impact |

The relative Normal energy residual was below 0.000001% using unrounded values, within the 2% target. Midpoint integration preserves this quadratic energy balance to rounding precision. This checks numerical consistency only. Chrome tests covered release, pause, step, presets, camera selection, the tour, tabs and reset. Reset matched initial control values, selections, readouts, caption and all three graph images. The final browser checks recorded no console errors.

## Assumptions and limits

The numbers are assumed, not flight data. The body cannot recoil. Gravity, flexible panels, bearing compliance, separate hinge inertia, electrical release dynamics and thermal effects are neglected. The hardware illustrates function and is unsuitable for determining manufacturing clearances. The latch is an ideal stop. No structural loads or mission performance are predicted.

For background see [NASA, Small Spacecraft Technology: Structures, Materials, and Mechanisms](https://www.nasa.gov/smallsat-institute/sst-soa/structures-materials-and-mechanisms/).
