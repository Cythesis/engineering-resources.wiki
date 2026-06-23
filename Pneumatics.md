# Terminology

* Air = your transport fluid.
* Pressure (bar) = how much “force potential” is stored.
* Flow rate (L/min) = throughput.
* Cylinder = assembler that converts air into linear motion.
* Valve = inserter or logic-controlled splitter.
* Sensor = circuit network signal.
* Regulator = constant combinator that caps pressure.
* Flow control valve = throughput limiter.

# Components
## Air Supply & Storage

| Component | Description | Function |
|---|---|---|
| 🏭 Air Compressor | Generates compressed air from atmospheric air. | Supplies the pneumatic system with pressurised air, typically 6–10 bar. |
| 🛢️ Air Reservoir | Storage vessel for compressed air. | Buffers demand spikes and stabilises pressure. |

## Air Preparation

| Component | Description | Function |
|---|---|---|
| 🧹 Filter | Removes dust, water, and contaminants from compressed air. | Protects downstream components from contamination. |
| 🎚️ Regulator | Adjustable pressure control device. | Maintains a constant downstream pressure. |
| 🛢️ Lubricator | Adds a fine oil mist to the air stream. | Lubricates components that require oil. |
| 🧰 FRL Unit | Combination of Filter, Regulator, and Lubricator. | Cleans, regulates, and optionally lubricates compressed air. |

## Directional Control Valves

| Component | Description | Function |
|---|---|---|
| 🔀 Directional Control Valve | Valve that routes air to different ports. | Controls actuator direction. |
| ⚡ Solenoid Valve | Electrically actuated directional valve. | Allows a PLC or switch to control airflow. |
| 🔘 3/2 Valve | Three-port, two-position valve. | Commonly used to control single-acting cylinders. |
| 🔘 5/2 Valve | Five-port, two-position valve. | Controls double-acting cylinders. |
| 🔘 5/3 Valve | Five-port, three-position valve. | Provides extend, retract, and centre states. |

## Flow Control & Exhaust

| Component | Description | Function |
|---|---|---|
| 🎛️ One-Way Flow Control Valve | Needle valve with built-in check valve. | Restricts flow in one direction and allows free flow in the other to control speed. |
| 🪡 Needle Valve | Adjustable restriction valve. | Controls airflow rate. |
| ➡️ Check Valve | One-way valve. | Allows flow in one direction only. |
| 💨 Quick Exhaust Valve | Exhaust valve mounted near the actuator. | Vents air directly to atmosphere to increase speed. |
| 🔇 Silencer / Muffler | Porous exhaust fitting. | Reduces exhaust noise. |

## Actuators

| Component | Description | Function |
|---|---|---|
| 🏹 Pneumatic Cylinder | Linear actuator using compressed air. | Converts air pressure into straight-line motion. |
| ↗️ Single-Acting Cylinder | Cylinder with one air port and spring return. | Produces force in one direction only. |
| ↔️ Double-Acting Cylinder | Cylinder with two air ports. | Produces force in both directions. |
| 🚄 Rodless Cylinder | Cylinder with external carriage. | Provides long-stroke linear motion without a protruding rod. |
| 🔄 Rotary Actuator | Air-driven rotary actuator. | Produces angular motion. |
| 🤏 Pneumatic Gripper | Actuator with gripping jaws. | Opens and closes to hold parts. |
| 🌀 Air Motor | Rotary motor powered by compressed air. | Produces continuous rotation. |

## Vacuum Components

| Component | Description | Function |
|---|---|---|
| 🧲 Vacuum Generator / Venturi | Uses compressed air to create vacuum. | Powers suction cups. |
| 🐙 Suction Cup | Flexible vacuum cup. | Picks up and holds objects using vacuum. |

## Sensors & Feedback

| Component | Description | Function |
|---|---|---|
| 📟 Pressure Gauge | Analog or digital pressure indicator. | Displays system pressure. |
| 🔔 Pressure Switch | Switch triggered at a set pressure. | Provides on/off pressure feedback. |
| 📡 Pressure Sensor | Analog pressure transducer. | Sends continuous pressure data to control systems. |
| 🧲 Reed Switch | Magnetic cylinder position sensor. | Detects piston location. |
| 📍 Proximity Sensor | Non-contact sensor. | Detects nearby objects. |

## Tubing, Fittings & Distribution

| Component | Description | Function |
|---|---|---|
| 🧵 Tubing | Flexible pneumatic hose. | Transports compressed air. |
| 🔩 Push-In Fitting | Quick-connect tube fitting. | Connects tubing to components. |
| 🔩 M5 Fitting | Small threaded pneumatic fitting. | Connects tubing to M5 threaded ports. |
| 🧱 Manifold | Multi-port distribution block. | Splits one air supply to several valves or outputs. |

## Safety & Isolation

| Component | Description | Function |
|---|---|---|
| 🔒 Shut-Off Valve | Manual isolation valve. | Turns air supply on or off. |
| 🌅 Soft Start Valve | Gradually increases system pressure. | Prevents sudden actuator movement at startup. |
| 🚨 Dump Valve | Rapid venting valve. | Removes air during emergency stops. |
| 🛡️ Safety Valve | Pressure relief valve. | Protects the system from overpressure. |

## Electrical & Control

| Component | Description | Function |
|---|---|---|
| 🧠 PLC | Programmable Logic Controller. | Executes automation logic. |
| 🖥️ HMI | Human-Machine Interface. | Allows operator monitoring and control. |
| 🧲 Solenoid Coil | Electromagnetic coil mounted on a valve. | Converts electrical energy into valve movement. |

## Common Pneumatic System Calculations

| Calculation | Used For | Formula / Rule | Short Description |
|---|---|---|---|
| Cylinder extend force | Checking cylinder push force | `F = P × A` | Calculates the theoretical force produced when the cylinder extends. |
| Cylinder retract force | Checking cylinder pull force | `F = P × (A - Arod)` | Calculates pull force after subtracting the rod area from the piston area. |
| Piston area | Cylinder force and air volume | `A = π × D² / 4` | Converts cylinder bore diameter into usable piston area. |
| Rod area | Retract force calculation | `Arod = π × d² / 4` | Calculates the area taken up by the cylinder rod. |
| Usable cylinder force | Real-world force allowance | `Usable force ≈ theoretical force × 0.7 to 0.85` | Allows for friction, pressure loss, seals, and mechanical inefficiency. |
| Cylinder speed | Estimating extend/retract speed | `v = Q / A` | Calculates actuator speed from airflow and cylinder area. |
| Cylinder movement time | Cycle timing | `Time = Stroke / Speed` | Estimates how long a cylinder takes to extend or retract. |
| Cylinder air volume | Air used per stroke | `V = A × Stroke` | Calculates the compressed air volume needed to fill the cylinder chamber. |
| Free air consumption | Compressor air demand | `Free air = Cylinder volume × Pressure ratio` | Converts compressed cylinder volume into normal/free air usage. |
| Pressure ratio | Air consumption conversion | `Pressure ratio = (Gauge pressure + 1) / 1` | Converts gauge pressure into approximate absolute pressure ratio. |
| Air consumption per cycle | Double-acting cylinder usage | `Air per cycle = extend air + retract air` | Adds the air used for both extend and retract strokes. |
| Air consumption per minute | Compressor and supply sizing | `Air/min = Air per cycle × Cycles/min` | Estimates total air demand based on cycle rate. |
| Compressor sizing | Selecting compressor capacity | `Required FAD ≥ total air demand + leakage + spare capacity` | Ensures the compressor can keep up with system demand. |
| Spare compressor capacity | Allowing design margin | `Required supply ≈ calculated demand × 1.3 to 2.0` | Adds extra capacity for leaks, future changes, and peak demand. |
| Reservoir sizing | Air buffer sizing | `Vtank = Q × t × Patm / (P1 - P2)` | Estimates tank size needed to supply air during pressure drops or demand spikes. |
| Valve flow sizing | Selecting valves and tubing | `Q = A × v` | Calculates required flow to achieve a target cylinder speed. |
| Free air flow through valve | Valve flow rating check | `Free air flow = compressed flow × pressure ratio` | Converts actuator flow demand into valve/compressor flow rating. |
| Pressure drop allowance | Checking supply restriction | `Pressure drop should usually be < 10%` | Helps prevent undersized tubing, valves, filters, or fittings from slowing actuators. |
| Vacuum suction force | Suction cup sizing | `F = ΔP × A` | Calculates theoretical holding force from vacuum pressure and cup area. |
| Suction cup area | Vacuum force calculation | `A = π × D² / 4` | Calculates the effective area of a suction cup. |
| Usable vacuum holding force | Safe vacuum lifting | `Usable force = theoretical force / safety factor` | Reduces theoretical suction force to allow for leaks, surface condition, and movement. |
| Mass supported by force | Converting force to kg | `Mass = Force / 9.81` | Converts holding force in newtons into approximate supported mass in kg. |
| Gripper holding force | Pneumatic gripper sizing | `Required force ≥ part weight × safety factor` | Checks that the gripper can hold the object securely. |
| Gripper force with acceleration | Moving part handling | `Required force = m × (g + a) × safety factor` | Includes part mass, gravity, acceleration, and safety factor. |
| Cylinder buckling check | Long-stroke push cylinders | `Actual push force < allowable buckling force` | Checks that a long cylinder rod will not bend under compression. |
| Kinetic energy | End-of-stroke impact | `E = 0.5 × m × v²` | Estimates impact energy to decide if cushioning or shock absorbers are needed. |
| Cycle time | Machine throughput | `Cycle time = extend time + dwell time + retract time + delays` | Calculates total time for one pneumatic cycle. |
| Cycles per minute | Production rate | `Cycles/min = 60 / cycle time` | Converts cycle time into approximate throughput. |
| Leak rate | Finding wasted air | `Leak rate = Vtank × (P1 - P2) / t` | Estimates air leakage from pressure drop over time. |
| Safety factor | Design margin | `Required force = working force × safety factor` | Adds margin for friction, wear, misalignment, pressure loss, and unknowns. |