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