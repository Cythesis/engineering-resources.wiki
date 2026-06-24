# Hydraulics Guide

## Terminology

| Term | Meaning |
|---|---|
| Hydraulic fluid / oil | The liquid that transfers power through the system. |
| Pressure | Force potential in the fluid. Usually measured in `bar` or `MPa`. |
| Flow rate | How much fluid moves per minute. Usually measured in `L/min`. |
| Pump | Creates hydraulic flow. Pressure happens when that flow meets resistance. |
| Reservoir | Tank that stores hydraulic oil. |
| Cylinder | Converts hydraulic pressure into linear motion. |
| Hydraulic motor | Converts hydraulic pressure and flow into rotation. |
| Valve | Controls where oil flows, how much flows, and at what pressure. |
| Relief valve | Safety valve that limits maximum pressure. |
| Filter | Removes contamination from the oil. |
| Accumulator | Stores hydraulic energy using compressed gas. |
| Oil cooler | Removes heat from the hydraulic oil. |

---

# Components

## Hydraulic Power Supply

| Component | Description | Function |
|---|---|---|
| 🛢️ Reservoir / Tank | Stores hydraulic oil. | Supplies oil to the pump and allows heat, air, and contamination to settle. |
| ⚙️ Hydraulic Pump | Converts mechanical power into hydraulic flow. | Moves oil through the system. |
| 🔌 Electric Motor / Engine | Drives the pump. | Provides mechanical input power. |
| 🛎️ Coupling / Bell Housing | Connects the motor to the pump. | Transfers rotation and keeps the pump aligned. |

---

## Fluid Conditioning

| Component | Description | Function |
|---|---|---|
| 🧹 Suction Strainer | Coarse filter before the pump. | Protects the pump from large debris. |
| 🧹 Return Filter | Filter on the return line. | Cleans oil before it returns to the tank. |
| 🧹 Pressure Filter | High-pressure filter after the pump. | Protects sensitive valves and actuators. |
| 🌬️ Breather | Filtered air vent on the tank. | Prevents dirty air entering the reservoir. |
| 👁️ Sight Glass | Visual oil level indicator. | Shows oil level and sometimes temperature. |
| 🧊 Oil Cooler | Heat exchanger for hydraulic oil. | Keeps oil temperature under control. |
| 🔥 Oil Heater | Warms hydraulic oil. | Used in cold environments to maintain oil viscosity. |

---

## Pressure Control Valves

| Component | Description | Function |
|---|---|---|
| 🚨 Relief Valve | Opens when pressure exceeds a set value. | Protects the system from overpressure. |
| 🎚️ Pressure Reducing Valve | Reduces pressure in part of the circuit. | Allows one branch to run at lower pressure. |
| 🔁 Sequence Valve | Opens after a set pressure is reached. | Forces hydraulic actions to happen in order. |
| ⚖️ Counterbalance Valve | Holds back pressure on a load. | Prevents vertical loads from falling or running away. |
| 🧱 Overcentre Valve | Load-holding valve. | Controls suspended or overrunning loads. |
| 🧯 Unloading Valve | Sends pump flow back to tank at low pressure. | Reduces heat and energy waste when no work is needed. |

---

## Directional Control Valves

| Component | Description | Function |
|---|---|---|
| 🔀 Directional Control Valve | Routes oil between pump, tank, and actuator. | Controls actuator direction. |
| ⚡ Solenoid Valve | Electrically actuated valve. | Allows PLC or switch control. |
| 🕹️ Manual Lever Valve | Hand-operated valve. | Used for manual control. |
| 🔘 4/2 Valve | Four-port, two-position valve. | Controls extend and retract. |
| 🔘 4/3 Valve | Four-port, three-position valve. | Provides extend, retract, and centre states. |
| 🧠 Proportional Valve | Electrically controlled variable valve. | Provides smoother control of speed, pressure, or position. |
| 🎯 Servo Valve | High-precision hydraulic valve. | Used for accurate motion control. |

---

## Flow Control

| Component | Description | Function |
|---|---|---|
| 🎛️ Needle Valve | Adjustable flow restriction. | Controls flow rate. |
| 🎛️ One-Way Flow Control Valve | Restricts flow in one direction and allows free flow in the other. | Controls cylinder speed in one direction. |
| ➡️ Check Valve | One-way valve. | Allows flow in one direction only. |
| 🔁 Flow Divider | Splits flow into fixed ratios. | Helps synchronise multiple actuators. |
| 🧮 Priority Flow Valve | Gives one branch priority flow. | Keeps an important function supplied first. |

---

## Actuators

| Component | Description | Function |
|---|---|---|
| 🏋️ Hydraulic Cylinder | Linear hydraulic actuator. | Converts pressure into push/pull force. |
| ↔️ Double-Acting Cylinder | Cylinder with extend and retract ports. | Produces force in both directions. |
| ↗️ Single-Acting Cylinder | Cylinder powered in one direction only. | Returns by spring, gravity, or external load. |
| 🧱 Telescopic Cylinder | Multi-stage cylinder. | Gives long stroke from a compact body. |
| 🔄 Hydraulic Motor | Rotary hydraulic actuator. | Produces continuous rotation. |
| 🧭 Rotary Actuator | Limited-angle rotary actuator. | Produces controlled angular movement. |

---

## Energy Storage

| Component | Description | Function |
|---|---|---|
| ⚡ Accumulator | Stores pressurised hydraulic energy. | Handles peak demand, absorbs shock, or provides emergency motion. |
| 🫧 Bladder Accumulator | Accumulator with gas bladder. | Common compact accumulator type. |
| 🧱 Piston Accumulator | Accumulator with separating piston. | Used for larger volumes or high-pressure applications. |
| 🔒 Accumulator Isolation Block | Valve block for accumulator safety. | Allows isolation, discharge, and pressure relief. |

---

## Sensors & Feedback

| Component | Description | Function |
|---|---|---|
| 📟 Pressure Gauge | Visual pressure indicator. | Shows hydraulic pressure. |
| 🔔 Pressure Switch | On/off switch triggered by pressure. | Sends a signal when pressure reaches a set point. |
| 📡 Pressure Transducer | Analog pressure sensor. | Sends continuous pressure feedback to a PLC or controller. |
| 🌡️ Temperature Sensor | Measures oil temperature. | Protects the system from overheating. |
| 🧪 Oil Level Sensor | Detects reservoir level. | Prevents the pump from running dry. |
| 📏 Linear Position Sensor | Measures cylinder position. | Used for position-controlled hydraulic motion. |
| 🔄 Speed Sensor | Measures motor or shaft speed. | Used for closed-loop speed control. |

---

## Hoses, Fittings & Distribution

| Component | Description | Function |
|---|---|---|
| 🧵 Hydraulic Hose | Flexible high-pressure hose. | Carries oil between moving or fixed parts. |
| 🧱 Steel Pipe | Rigid hydraulic line. | Used for fixed high-pressure plumbing. |
| 🔩 Hydraulic Fitting | Threaded or crimped connector. | Joins hoses, pipes, valves, and actuators. |
| 🧱 Manifold Block | Machined block with internal oil passages. | Combines multiple valves into a compact assembly. |
| 🔒 Ball Valve / Isolation Valve | Manual shut-off valve. | Isolates parts of the system for service. |

---

# Common Hydraulic Calculations

| Calculation | Used For | Formula / Rule | Short Description |
|---|---|---|---|
| Piston area | Cylinder force and speed | `A = π × D² / 4` | Converts cylinder bore diameter into piston area. |
| Rod area | Retract force | `Arod = π × d² / 4` | Calculates the area taken up by the rod. |
| Cylinder extend force | Push force | `F = P × A` | Calculates theoretical extend force. |
| Cylinder retract force | Pull force | `F = P × (A - Arod)` | Calculates retract force after subtracting rod area. |
| Usable cylinder force | Real-world force | `Usable force ≈ theoretical force × 0.8 to 0.9` | Allows for losses, friction, and pressure drop. |
| Quick hydraulic force | Fast estimate | `F(kN) = P(bar) × A(cm²) × 0.01` | Easy force estimate using bar and cm². |
| Load force | Lifting or pushing a mass | `F = m × g` | Converts mass into force. |
| Required force | Design margin | `Required force = working force × safety factor` | Adds safety margin for friction, shock, and unknowns. |
| Cylinder speed | Actuator speed | `v = Q / A` | More flow gives more speed. Larger bore gives slower speed. |
| Required flow | Pump and valve sizing | `Q = v × A` | Calculates flow needed for a target speed. |
| Cylinder movement time | Cycle timing | `Time = Stroke / Speed` | Estimates extend or retract time. |
| Cylinder oil volume | Oil used per stroke | `V = A × Stroke` | Calculates oil volume needed to fill the cylinder chamber. |
| Pump flow | Pump sizing | `Q = Displacement × RPM` | Calculates flow from pump size and speed. |
| Hydraulic power | Motor sizing | `Power(kW) = P(bar) × Q(L/min) / 600` | Calculates theoretical hydraulic power. |
| Input motor power | Real motor sizing | `Input power = hydraulic power / efficiency` | Allows for pump and motor losses. |
| Hydraulic motor torque | Motor sizing | `T = ΔP × Displacement / 2π` | Calculates theoretical motor torque. |
| Hydraulic motor speed | Motor speed | `RPM = Q / Displacement` | Flow controls motor speed. |
| Pressure drop | Checking restrictions | `ΔP = pressure before - pressure after` | High pressure drop wastes energy and creates heat. |
| Hose velocity | Hose sizing | `Velocity = Q / Area` | Checks if hose size is suitable. |
| Heat generation | Cooler sizing | `Heat ≈ input power - useful output power` | Lost energy becomes heat in the oil. |
| Reservoir sizing | Tank sizing | `Tank volume ≈ 2 to 4 × pump flow per minute` | Common rule of thumb for industrial systems. |
| Buckling check | Long push cylinders | `Actual push force < allowable buckling force` | Checks that the rod will not bend under compression. |

---

# Common Values

| Item | Common Range / Rule |
|---|---|
| Industrial hydraulic pressure | `50–250 bar` |
| High-pressure hydraulic systems | `300+ bar` |
| Small hydraulic power pack flow | `5–30 L/min` |
| Typical oil temperature target | `40–60°C` |
| Oil temperature warning range | Around `70°C+` |
| Common hydraulic oils | `ISO VG 32`, `ISO VG 46`, `ISO VG 68` |
| Reservoir sizing rule | `2–4 × pump L/min` |
| Lifting safety factor | Commonly `2:1` or higher |
| Fluid cleanliness | Very important; contamination damages pumps, valves, and seals. |

---

# Pneumatics vs Hydraulics

| Feature | Pneumatics | Hydraulics |
|---|---|---|
| Fluid | Air | Oil |
| Compressibility | Compressible | Almost incompressible |
| Typical pressure | `6–10 bar` | `50–250 bar` |
| Force output | Lower | Much higher |
| Motion feel | Springy | Stiff and controlled |
| Cleanliness risk | Exhaust air is usually clean | Oil leaks can be messy and hazardous |
| Speed | Often fast | Usually more controlled |
| Efficiency | Lower | Higher |
| Common uses | Pick-and-place, light clamps, grippers | Presses, lifts, heavy machinery, strong clamps |

---

# Minimum Working Hydraulic System

| Required? | Component | Why It Is Needed |
|---|---|---|
| ✅ Required | Reservoir | Stores hydraulic oil. |
| ✅ Required | Hydraulic fluid | Transfers power. |
| ✅ Required | Pump | Creates oil flow. |
| ✅ Required | Motor / engine | Drives the pump. |
| ✅ Required | Relief valve | Prevents overpressure. |
| ✅ Required | Directional valve | Sends oil to the actuator. |
| ✅ Required | Actuator | Converts hydraulic energy into motion. |
| ✅ Required | Hoses / pipes / fittings | Connects the system. |
| ✅ Required | Filter | Protects components from contamination. |
| ✅ Strongly recommended | Pressure gauge | Helps with setup and troubleshooting. |
| ✅ Strongly recommended | Level and temperature monitoring | Prevents overheating and pump damage. |

---

# Optional Add-Ons

| Add-On | What It Does | When To Use |
|---|---|---|
| ⚡ Accumulator | Stores hydraulic energy. | Peak flow, shock absorption, emergency movement. |
| 🧊 Oil Cooler | Removes heat. | Continuous-duty or high-power systems. |
| 🔥 Oil Heater | Warms oil. | Cold environments. |
| 🧠 Proportional Valve | Smooth electronic control. | Variable speed, pressure, or force control. |
| 🎯 Servo Valve | Very precise control. | High-accuracy motion systems. |
| ⚖️ Counterbalance Valve | Holds vertical loads. | Lifts, presses, and suspended cylinders. |
| 🔁 Flow Divider | Splits flow evenly. | Synchronising cylinders or motors. |
| 🧱 Manifold Block | Combines valves into one block. | Cleaner and more compact hydraulic design. |
| 📡 Pressure Transducer | Sends pressure feedback. | PLC monitoring or closed-loop control. |
| 📏 Linear Sensor | Measures cylinder position. | Position-controlled cylinders. |

---

# Practical Design Notes

| Topic | Rule of Thumb |
|---|---|
| Pressure gives force | Higher pressure or larger cylinder bore gives more force. |
| Flow gives speed | More flow gives faster actuator movement. |
| Bigger cylinder is stronger but slower | At the same flow rate, a larger bore moves slower. |
| Relief valve is mandatory | Never run a hydraulic pump without pressure protection. |
| Oil cleanliness matters | Contamination is one of the main causes of hydraulic failure. |
| Heat matters | Throttling, pressure drop, and inefficient circuits create heat. |
| Vertical loads need load-holding valves | Do not rely only on a directional valve to hold a suspended load. |
| Hose pressure rating matters | Hose working pressure must exceed system pressure with a safety margin. |
| Leaks are serious | Oil leaks can cause slipping, fire risk, pressure loss, and injection injury. |
| Never check leaks by hand | High-pressure oil injection can cause severe injury. |

---

# Simple Example

## Given

| Item | Value |
|---|---|
| Bore diameter | `50 mm` |
| Rod diameter | `25 mm` |
| Pressure | `100 bar` |
| Stroke | `300 mm` |

## Extend Force

```text
Piston area = π × 50² / 4
Piston area = 1963 mm²
Piston area = 19.63 cm²

Force = pressure × area
Force = 100 bar × 19.63 cm² × 0.01
Force = 19.63 kN