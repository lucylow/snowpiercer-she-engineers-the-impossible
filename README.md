# ❄️ SNOWPIERCER — She Engineers the Impossible

### Extreme Environment Engineering | Systems Design | Energy Resilience | Women in STEM

> **What happens when the environment becomes hostile, resources become finite, and an entire civilization depends on engineering?**

Snowpiercer — She Engineers the Impossible is an engineering-focused project inspired by the extreme environmental and infrastructure challenges depicted in *Snowpiercer*.

The project explores how engineers might design, model, analyze, and maintain a self-contained transportation and survival system operating under severe environmental constraints.

It brings together concepts from:

- Mechanical engineering
- Thermal engineering
- Electrical engineering
- Energy systems
- Control systems
- Environmental engineering
- Materials science
- Systems engineering
- Computational modeling
- Infrastructure resilience

Its central theme is that engineering is not simply about designing machines. It is about understanding interconnected systems, anticipating failure, managing limited resources, and building solutions that keep people alive.

**The project also celebrates women in engineering and challenges the idea that extreme technical problems are beyond the reach of the next generation of women scientists and engineers.**

![](https://github.com/lucylow/snowpiercer-she-engineers-the-impossible/blob/main/654.png?raw=true)

![](https://github.com/lucylow/snowpiercer-she-engineers-the-impossible/blob/main/53.png?raw=true)

![](https://github.com/lucylow/snowpiercer-she-engineers-the-impossible/blob/main/543.png?raw=true)

---

# Table of Contents

1. [Project Vision](#1-project-vision)
2. [Engineering Inspiration](#2-engineering-inspiration)
3. [The Engineering Challenge](#3-the-engineering-challenge)
4. [System Architecture](#4-system-architecture)
5. [The Train as an Interconnected Engineering System](#5-the-train-as-an-interconnected-engineering-system)
6. [Mechanical Engineering](#6-mechanical-engineering)
7. [Thermal Engineering and Heat Management](#7-thermal-engineering-and-heat-management)
8. [Energy Generation and Distribution](#8-energy-generation-and-distribution)
9. [Environmental Control and Life Support](#9-environmental-control-and-life-support)
10. [Propulsion and Mechanical Systems](#10-propulsion-and-mechanical-systems)
11. [Control Systems and Automation](#11-control-systems-and-automation)
12. [Materials Science and Extreme Environments](#12-materials-science-and-extreme-environments)
13. [Infrastructure Reliability and Failure Analysis](#13-infrastructure-reliability-and-failure-analysis)
14. [Engineering Simulation Architecture](#14-engineering-simulation-architecture)
15. [Technical Diagrams](#15-technical-diagrams)
16. [Mathematical Engineering Models](#16-mathematical-engineering-models)
17. [Engineering Data Architecture](#17-engineering-data-architecture)
18. [Failure Scenarios and Stress Testing](#18-failure-scenarios-and-stress-testing)
19. [Women in Engineering](#19-women-in-engineering)
20. [Educational Experience](#20-educational-experience)
21. [Suggested Technology Architecture](#21-suggested-technology-architecture)
22. [Testing and Validation](#22-testing-and-validation)
23. [Installation and Development](#23-installation-and-development)
24. [Project Structure](#24-project-structure)
25. [Future Roadmap](#25-future-roadmap)
26. [Scientific Limitations](#26-scientific-limitations)
27. [References](#27-references)

---

# 1. Project Vision

## 1.1 Engineering the impossible

Imagine a transportation system that must continue operating in an environment where:

- Temperatures are dangerously low.
- External infrastructure is unavailable.
- Energy resources are limited.
- Mechanical components experience continuous stress.
- Heating must remain operational.
- Air quality must be monitored.
- Water must be recovered and recycled.
- Equipment failures can threaten the entire system.

This is a systems engineering challenge.

A train is no longer simply a vehicle. It becomes an interconnected infrastructure system containing power generation, propulsion, heating, cooling, environmental controls, water management, communications, and safety systems.

Snowpiercer uses this fictional setting to explore real engineering disciplines.

## 1.2 Project objectives

The project aims to:

1. Introduce complex engineering systems through an engaging scenario.
2. Demonstrate how mechanical, electrical, thermal, and environmental systems interact.
3. Explore engineering calculations through computational models.
4. Teach failure analysis and engineering trade-offs.
5. Encourage women and girls to explore STEM careers.
6. Connect scientific theory with practical engineering problems.
7. Make systems engineering accessible through visualization and interactive learning.

## 1.3 Core philosophy

**Every subsystem depends on another subsystem.**

The heating system requires energy.

The energy system requires generation and distribution.

The propulsion system requires mechanical and electrical power.

The environmental system requires reliable circulation, filtration, and monitoring.

A failure in one subsystem can propagate into another.

Understanding these dependencies is the foundation of systems engineering.

---

# 2. Engineering Inspiration

The project takes inspiration from the fictional world of <a href="https://www.imdb.com/title/tt6156584/" target="_blank">Snowpiercer</a>, particularly its depiction of an enclosed transportation environment operating under extreme climatic conditions.

The fictional train provides a framework for exploring real engineering questions.

| Fictional challenge | Real engineering discipline |
|---|---|
| Keeping passengers warm | Thermodynamics and heat transfer |
| Maintaining continuous movement | Mechanical and propulsion engineering |
| Generating electricity | Electrical power systems |
| Maintaining breathable air | Environmental engineering |
| Recycling water | Chemical and environmental engineering |
| Preventing equipment failures | Reliability engineering |
| Managing limited resources | Operations research |
| Maintaining structural integrity | Materials and mechanical engineering |
| Coordinating subsystems | Systems engineering |

The project deliberately separates fictional assumptions from scientifically supported engineering models.

For example, a fictional perpetual engine is not treated as a physically established technology. Instead, the project uses the idea to investigate energy balance, efficiency, storage, and power demand.

---

# 3. The Engineering Challenge

## 3.1 A closed transportation ecosystem

A self-contained train can be modeled as a collection of interconnected engineering subsystems.

```mermaid
flowchart TB
    TRAIN["Self-Contained Train System"]

    TRAIN --> ENERGY["Energy Generation"]
    TRAIN --> PROP["Propulsion"]
    TRAIN --> THERMAL["Thermal Management"]
    TRAIN --> AIR["Environmental Control"]
    TRAIN --> WATER["Water Management"]
    TRAIN --> STRUCT["Structural Integrity"]
    TRAIN --> CONTROL["Control and Monitoring"]

    ENERGY --> PROP
    ENERGY --> THERMAL
    ENERGY --> AIR
    ENERGY --> WATER
    ENERGY --> CONTROL

    CONTROL --> ENERGY
    CONTROL --> PROP
    CONTROL --> THERMAL
    CONTROL --> AIR
    CONTROL --> WATER
```

The architecture illustrates an important engineering principle:

Subsystems cannot be designed independently without considering their interactions.

## 3.2 System requirements

A conceptual engineering specification might include:

| System | Requirement |
|---|---|
| Power | Supply sufficient electrical energy for critical loads |
| Propulsion | Maintain required operating conditions |
| Thermal | Maintain acceptable internal temperatures |
| Air | Maintain safe atmospheric conditions |
| Water | Support storage, treatment, and recycling |
| Structure | Withstand defined mechanical and environmental loads |
| Monitoring | Detect abnormal operating conditions |
| Safety | Provide fault detection and safe response procedures |

These requirements would need numerical targets before an actual design could be validated.

## 3.3 Engineering constraints

The project explores competing design objectives:

- Energy consumption versus available generation.
- Thermal insulation versus material mass.
- Redundancy versus system weight.
- Storage capacity versus available space.
- Efficiency versus maintenance complexity.
- Performance versus reliability.
- Automation versus human oversight.

The engineering problem is therefore a constrained optimization problem.

---

# 4. System Architecture

## 4.1 Overall architecture

The proposed software architecture separates the educational interface, engineering models, simulation engine, and data layer.

```mermaid
flowchart TB
    USER["Student / Engineer"]

    subgraph PRESENTATION["Presentation Layer"]
        UI["Interactive Engineering Interface"]
        DASH["Systems Dashboard"]
        VIS["Technical Visualizations"]
        LEARN["Learning Modules"]
    end

    subgraph APPLICATION["Application Layer"]
        API["Application Services"]
        SCENARIO["Scenario Manager"]
        MODEL["Engineering Model Manager"]
        RESULTS["Results Manager"]
    end

    subgraph ENGINE["Engineering Simulation Layer"]
        THERM["Thermal Model"]
        POWER["Energy Model"]
        MECH["Mechanical Model"]
        ENV["Environmental Model"]
        CONTROL["Control System Model"]
    end

    subgraph DATA["Data Layer"]
        INPUT["Engineering Parameters"]
        CONFIG["Simulation Configuration"]
        STORE["Simulation Results"]
        HISTORY["Scenario History"]
    end

    USER --> UI
    UI --> API
    API --> SCENARIO
    API --> MODEL

    SCENARIO --> THERM
    SCENARIO --> POWER
    SCENARIO --> MECH
    SCENARIO --> ENV
    SCENARIO --> CONTROL

    INPUT --> MODEL
    CONFIG --> MODEL
    MODEL --> ENGINE
    ENGINE --> RESULTS
    RESULTS --> STORE
    RESULTS --> HISTORY

    RESULTS --> DASH
    RESULTS --> VIS
    RESULTS --> LEARN
```

This is a reference design. Individual simulation modules can be implemented incrementally.

## 4.2 Engineering architecture layers

| Layer | Function |
|---|---|
| Interface | Presents engineering scenarios |
| Application | Coordinates user actions and simulations |
| Model | Defines physical and mathematical systems |
| Solver | Performs numerical calculations |
| Results | Stores and interprets simulation outputs |
| Visualization | Communicates engineering outcomes |

---

# 5. The Train as an Interconnected Engineering System

## 5.1 Functional decomposition

A complex train can be decomposed into engineering subsystems.

```mermaid
flowchart TD
    ROOT["Snowpiercer Engineering System"]

    ROOT --> A["Energy and Electrical"]
    ROOT --> B["Mechanical and Propulsion"]
    ROOT --> C["Thermal Management"]
    ROOT --> D["Environmental Systems"]
    ROOT --> E["Water and Waste"]
    ROOT --> F["Structure and Materials"]
    ROOT --> G["Control and Safety"]

    A --> A1["Generation"]
    A --> A2["Storage"]
    A --> A3["Distribution"]

    B --> B1["Traction"]
    B --> B2["Transmission"]
    B --> B3["Braking"]

    C --> C1["Heating"]
    C --> C2["Insulation"]
    C --> C3["Heat Recovery"]

    D --> D1["Air Circulation"]
    D --> D2["Filtration"]
    D --> D3["Atmospheric Monitoring"]

    E --> E1["Water Treatment"]
    E --> E2["Storage"]
    E --> E3["Recycling"]

    F --> F1["Structural Loads"]
    F --> F2["Fatigue"]
    F --> F3["Thermal Stress"]

    G --> G1["Sensors"]
    G --> G2["Fault Detection"]
    G --> G3["Emergency Response"]
```

## 5.2 System dependency analysis

A dependency graph can help engineers understand how failures propagate.

For example:

```text
Electrical power failure
        |
        +----> Heating unavailable
        |
        +----> Air circulation affected
        |
        +----> Water treatment affected
        |
        +----> Monitoring unavailable
        |
        +----> Propulsion affected
```

This is why critical infrastructure systems require redundancy, monitoring, and contingency planning.

---

# 6. Mechanical Engineering

## 6.1 Mechanical system design

Mechanical engineering examines the physical components responsible for movement, structural integrity, and mechanical performance.

Potential topics include:

- Rotating machinery.
- Bearings.
- Shafts.
- Gear systems.
- Mechanical transmission.
- Braking systems.
- Suspension.
- Vibration.
- Structural loading.
- Fatigue.

## 6.2 Propulsion fundamentals

For a moving vehicle:

\[
P=Fv
\]

Where:

- \(P\) is mechanical power.
- \(F\) is tractive force.
- \(v\) is vehicle velocity.

The required force depends on several contributions:

\[
F_{total}=F_{rolling}+F_{aero}+F_{grade}+F_{acceleration}
\]

For an idealized vehicle:

\[
F_{acceleration}=ma
\]

Where:

- \(m\) is vehicle mass.
- \(a\) is acceleration.

An engineering model must account for the actual vehicle configuration and operating conditions.

## 6.3 Mechanical subsystem diagram

```mermaid
flowchart LR
    MOTOR["Traction Motor"]
    DRIVE["Drive System"]
    AXLE["Axle"]
    WHEEL["Wheel"]
    TRACK["Rail Interface"]

    MOTOR --> DRIVE
    DRIVE --> AXLE
    AXLE --> WHEEL
    WHEEL --> TRACK

    TRACK --> FORCE["Tractive Force"]
    FORCE --> MOTION["Train Motion"]
```

## 6.4 Mechanical failure analysis

Potential mechanical failure modes include:

| Component | Failure mode | Engineering concern |
|---|---|---|
| Bearing | Wear or overheating | Friction and vibration |
| Shaft | Fatigue | Loss of mechanical integrity |
| Gear | Tooth damage | Transmission reliability |
| Wheel | Wear | Contact conditions |
| Brake | Thermal overload | Braking performance |
| Suspension | Fatigue | Dynamic loading |

A real engineering assessment requires component-specific design data and appropriate standards.

---

# 7. Thermal Engineering and Heat Management

## 7.1 The thermal challenge

Maintaining internal temperatures in an extreme cold environment requires a continuous understanding of heat transfer.

Three fundamental heat-transfer mechanisms are:

1. Conduction.
2. Convection.
3. Radiation.

## 7.2 Conduction

Fourier's law:

\[
\dot Q=-kA\frac{dT}{dx}
\]

Where:

- \(\dot Q\) is heat-transfer rate.
- \(k\) is thermal conductivity.
- \(A\) is cross-sectional area.
- \(dT/dx\) is the temperature gradient.

For a simple planar wall:

\[
\dot Q=\frac{kA(T_{inside}-T_{outside})}{L}
\]

Where \(L\) is insulation thickness.

## 7.3 Convection

Newton's law of cooling:

\[
\dot Q=hA(T_s-T_\infty)
\]

Where:

- \(h\) is the convective heat-transfer coefficient.
- \(T_s\) is the surface temperature.
- \(T_\infty\) is the surrounding fluid temperature.

## 7.4 Radiation

The Stefan–Boltzmann relationship:

\[
\dot Q=\epsilon\sigma A(T_s^4-T_{sur}^4)
\]

Where:

- \(\epsilon\) is emissivity.
- \(\sigma\) is the Stefan–Boltzmann constant.
- \(T_s\) and \(T_{sur}\) are absolute temperatures.

## 7.5 Thermal balance

A simplified internal thermal balance:

\[
C_{th}\frac{dT}{dt}
=
Q_{heating}
+
Q_{internal}
-
Q_{loss}
\]

Where:

- \(C_{th}\) is effective thermal capacitance.
- \(Q_{heating}\) is supplied heat.
- \(Q_{internal}\) is internal heat generation.
- \(Q_{loss}\) is heat lost to the environment.

This equation provides a foundation for a temperature simulation.

## 7.6 Thermal management architecture

```mermaid
flowchart TD
    OUTSIDE["External Environment"]
    WALL["Train Exterior and Insulation"]
    INTERIOR["Passenger Compartment"]
    HEAT["Heating System"]
    SENSORS["Temperature Sensors"]
    CONTROL["Thermal Controller"]
    POWER["Electrical Power"]

    OUTSIDE --> WALL
    WALL --> INTERIOR

    POWER --> HEAT
    HEAT --> INTERIOR

    INTERIOR --> SENSORS
    SENSORS --> CONTROL
    CONTROL --> HEAT
```

## 7.7 Thermal engineering questions

- How much heat is lost through the train exterior?
- How does insulation thickness affect energy demand?
- How does passenger occupancy change internal heat generation?
- What happens if heating capacity decreases?
- How quickly does the compartment cool?
- What is the energy penalty associated with opening external doors?

These questions can be investigated with numerical models.

---

# 8. Energy Generation and Distribution

## 8.1 Energy architecture

A self-contained infrastructure system needs a dependable energy supply.

The project can investigate hypothetical combinations of:

- Electrical generation.
- Battery storage.
- Power conversion.
- Distribution networks.
- Load management.
- Backup generation.
- Energy recovery.

The fictional engine can serve as a conceptual starting point for studying energy generation and thermodynamic constraints.

It should not be represented as a physically validated perpetual-motion system.

## 8.2 Power balance

A simplified electrical power balance:

\[
P_{generation}
=
P_{traction}
+
P_{heating}
+
P_{environment}
+
P_{auxiliary}
+
P_{losses}
\]

The balance must hold over the relevant operating interval, accounting for storage and conversion losses.

## 8.3 Energy storage

The energy stored in an idealized battery can be represented as:

\[
E=VIt
\]

Where:

- \(V\) is voltage.
- \(I\) is current.
- \(t\) is time.

For practical battery systems, state of charge and usable energy depend on chemistry, temperature, discharge rate, age, and operating limits.

## 8.4 Energy distribution architecture

```mermaid
flowchart TD
    GEN["Energy Generation"]
    CONV["Power Conversion"]
    BUS["Electrical Distribution Bus"]

    GEN --> CONV
    CONV --> BUS

    BUS --> TRACTION["Traction Loads"]
    BUS --> HEAT["Heating Loads"]
    BUS --> AIR["Environmental Loads"]
    BUS --> WATER["Water Treatment"]
    BUS --> CONTROL["Control and Sensors"]
    BUS --> STORAGE["Energy Storage"]

    STORAGE --> BUS
```

## 8.5 Load prioritization

A potential engineering exercise is to classify loads by criticality.

| Priority | Example system |
|---|---|
| Critical | Essential control and monitoring |
| Critical | Required environmental support |
| High | Heating and water processing |
| High | Propulsion and braking support |
| Medium | General lighting |
| Flexible | Nonessential comfort loads |

Actual priorities require a safety analysis and system-specific requirements.

## 8.6 Energy management

An energy management controller can:

1. Monitor generation.
2. Monitor storage state.
3. Estimate demand.
4. Identify available power.
5. Apply approved load-management rules.
6. Record operating conditions.

---

# 9. Environmental Control and Life Support

## 9.1 Environmental engineering

A self-contained environment must manage air quality, temperature, humidity, and water.

Potential environmental engineering topics:

- Air circulation.
- Filtration.
- Carbon dioxide removal.
- Oxygen monitoring.
- Humidity management.
- Water treatment.
- Waste handling.
- Contamination monitoring.

## 9.2 Air quality

A simplified well-mixed room model for a contaminant concentration \(C\) is:

\[
V\frac{dC}{dt}
=
G+Q(C_{in}-C)-kVC
\]

Where:

- \(V\) is compartment volume.
- \(G\) is contaminant generation rate.
- \(Q\) is ventilation flow rate.
- \(C_{in}\) is incoming concentration.
- \(k\) is a removal coefficient.

This simplified model assumes ideal mixing. Real systems may require spatially resolved fluid-flow and contaminant models.

## 9.3 Environmental system architecture

```mermaid
flowchart TB
    AIRIN["Incoming Air"]
    FILTER["Filtration"]
    CONDITION["Temperature and Humidity Control"]
    DISTRIBUTE["Air Distribution"]
    OCCUPANTS["Occupied Compartments"]
    SENSORS["Environmental Sensors"]
    CONTROLLER["Environmental Controller"]
    EXHAUST["Exhaust and Treatment"]

    AIRIN --> FILTER
    FILTER --> CONDITION
    CONDITION --> DISTRIBUTE
    DISTRIBUTE --> OCCUPANTS
    OCCUPANTS --> EXHAUST

    OCCUPANTS --> SENSORS
    SENSORS --> CONTROLLER
    CONTROLLER --> FILTER
    CONTROLLER --> CONDITION
```

## 9.4 Water management

A conceptual water system includes:

- Collection.
- Filtration.
- Treatment.
- Storage.
- Distribution.
- Wastewater processing.
- Quality monitoring.

The system should account for water losses and treatment requirements.

A simple water balance is:

\[
\frac{dV_w}{dt}
=
Q_{in}
-
Q_{use}
-
Q_{loss}
\]

Where:

- \(V_w\) is stored water volume.
- \(Q_{in}\) is incoming or recovered water.
- \(Q_{use}\) is consumption.
- \(Q_{loss}\) is water lost through leakage or processing.

---

# 10. Propulsion and Mechanical Systems

## 10.1 Vehicle dynamics

A train's motion can be modeled using Newton's second law:

\[
m\frac{dv}{dt}
=
F_{traction}
-
F_{resistance}
\]

The resistance term may include:

\[
F_{resistance}
=
F_{rolling}
+
F_{aerodynamic}
+
F_{gradient}
\]

A more detailed model would consider:
- Train length.
- Distributed mass.
- Wheel-rail interaction.
- Track geometry.
- Speed-dependent resistance.
- Braking characteristics.
- Traction motor efficiency.

## 10.2 Mechanical energy

Kinetic energy is:

\[
E_k=\frac{1}{2}mv^2
\]

Gravitational potential energy is:

\[
E_p=mgh
\]

These relationships help illustrate why mass, speed, and track gradient affect the mechanical energy requirements.

## 10.3 Propulsion subsystem

```mermaid
flowchart LR
    ENERGY["Electrical Supply"]
    DRIVE["Traction Drive"]
    MOTOR["Electric Motor"]
    TRANSMISSION["Mechanical Transmission"]
    WHEELS["Wheelsets"]
    TRAIN["Train Movement"]

    ENERGY --> DRIVE
    DRIVE --> MOTOR
    MOTOR --> TRANSMISSION
    TRANSMISSION --> WHEELS
    WHEELS --> TRAIN
```

---

# 11. Control Systems and Automation

## 11.1 Why control systems matter

An interconnected engineering system requires continuous monitoring and feedback.

Control systems regulate variables such as:

- Temperature.
- Pressure.
- Voltage.
- Current.
- Motor speed.
- Airflow.
- Humidity.
- Water level.
- Equipment vibration.

## 11.2 Feedback control

A simplified closed-loop controller:

```mermaid
flowchart LR
    TARGET["Setpoint"]
    COMPARE["Error Calculation"]
    CONTROL["Controller"]
    PLANT["Engineering System"]
    SENSOR["Sensor"]
    OUTPUT["Measured Output"]

    TARGET --> COMPARE
    OUTPUT --> COMPARE
    COMPARE --> CONTROL
    CONTROL --> PLANT
    PLANT --> SENSOR
    SENSOR --> OUTPUT
```

The control error is:

\[
e(t)=r(t)-y(t)
\]

Where:

- \(r(t)\) is the reference setpoint.
- \(y(t)\) is the measured output.

## 11.3 PID control

A proportional-integral-derivative controller can be written as:

\[
u(t)=K_pe(t)+K_i\int_0^t e(\tau)d\tau+K_d\frac{de(t)}{dt}
\]

Where:

- \(K_p\) is proportional gain.
- \(K_i\) is integral gain.
- \(K_d\) is derivative gain.

A thermal control example could regulate heating output to maintain a defined temperature.

The controller must be tuned and validated for the actual plant dynamics.

---

# 12. Materials Science and Extreme Environments

## 12.1 Materials engineering challenges

Extreme cold can affect the mechanical behavior of materials.

Potential engineering concerns include:

- Reduced ductility in some materials.
- Thermal contraction.
- Differential expansion.
- Fatigue.
- Fracture toughness.
- Seal performance.
- Lubricant behavior.
- Corrosion and environmental degradation.

## 12.2 Thermal expansion

For a simple uniform temperature change:

\[
\Delta L=\alpha L_0\Delta T
\]

Where:

- \(\Delta L\) is change in length.
- \(\alpha\) is the coefficient of thermal expansion.
- \(L_0\) is initial length.
- \(\Delta T\) is temperature change.

Different materials can contract at different rates, creating mechanical stresses at joints and interfaces.

## 12.3 Material selection matrix

| Material property | Engineering importance |
|---|---|
| Thermal conductivity | Heat transfer |
| Specific heat capacity | Thermal storage |
| Young's modulus | Structural stiffness |
| Yield strength | Resistance to permanent deformation |
| Fracture toughness | Resistance to crack propagation |
| Fatigue strength | Cyclic loading resistance |
| Corrosion resistance | Environmental durability |
| Density | Weight and energy demand |

Material selection must be based on validated material data and operating conditions.

---

# 13. Infrastructure Reliability and Failure Analysis

## 13.1 Reliability engineering

Reliability engineering asks whether a system can continue performing its required function over time.

A simple series system has reliability:

\[
R_{system}=\prod_{i=1}^{n}R_i
\]

For independent components in a series configuration, every component must work for the system to work.

For independent parallel redundant components:

\[
R_{parallel}=1-\prod_{i=1}^{n}(1-R_i)
\]

These formulas assume independence and idealized component behavior.

Real infrastructure requires more detailed failure and dependency models.

## 13.2 Failure Mode and Effects Analysis

FMEA is a structured approach for identifying potential failures.

| Subsystem | Failure | Possible consequence | Detection |
|---|---|---|---|
| Heating | Reduced output | Internal temperature decreases | Temperature sensors |
| Power | Distribution fault | Multiple loads affected | Electrical monitoring |
| Propulsion | Drive fault | Reduced movement capability | Motor diagnostics |
| Air system | Fan failure | Reduced circulation | Airflow monitoring |
| Water | Pump failure | Reduced water availability | Flow sensors |
| Structure | Material fatigue | Structural integrity concern | Inspection and monitoring |

## 13.3 Fault tree analysis

```mermaid
flowchart TD
    TOP["Loss of Critical Environmental Support"]

    A["Power Supply Failure"]
    B["Distribution Failure"]
    C["Heating Equipment Failure"]
    D["Control Failure"]

    TOP --> OR{"OR"}

    OR --> A
    OR --> B
    OR --> C
    OR --> D
```

The diagram illustrates a simplified fault tree. A real fault tree requires defined failure events, logic gates, dependencies, and probability assumptions.

## 13.4 Failure propagation

```mermaid
flowchart TD
    FAILURE["Initial Equipment Failure"]
    POWER["Power Availability Changes"]
    HEAT["Heating Performance Changes"]
    TEMP["Temperature Deviation"]
    ENV["Environmental Conditions Change"]
    RESPONSE["Protective Response"]

    FAILURE --> POWER
    POWER --> HEAT
    HEAT --> TEMP
    TEMP --> ENV
    ENV --> RESPONSE
```

This is a conceptual dependency chain, not a prediction of a real train failure.

---

# 14. Engineering Simulation Architecture

## 14.1 Simulation objectives

The proposed simulation layer allows students and engineers to explore how system parameters influence performance.

Example variables:

| Model | Variables |
|---|---|
| Thermal | Internal temperature, external temperature, insulation |
| Energy | Generation, demand, storage, conversion efficiency |
| Propulsion | Mass, velocity, acceleration, resistance |
| Environmental | Ventilation, contaminant generation, removal |
| Reliability | Failure rate, repair time, redundancy |
| Control | Setpoint, response time, controller gains |

## 14.2 Simulation workflow

```mermaid
flowchart TD
    USER["User Defines Scenario"]
    INPUT["Load Engineering Parameters"]
    VALIDATE["Validate Inputs"]
    MODEL["Select Engineering Models"]
    SOLVE["Execute Numerical Simulation"]
    ANALYZE["Analyze Outputs"]
    VIS["Visualize Results"]
    REPORT["Generate Engineering Summary"]

    USER --> INPUT
    INPUT --> VALIDATE
    VALIDATE --> MODEL
    MODEL --> SOLVE
    SOLVE --> ANALYZE
    ANALYZE --> VIS
    VIS --> REPORT
```

## 14.3 Simulation integrity

Every simulation should preserve:

- Input parameters.
- Model version.
- Solver version.
- Initial conditions.
- Boundary conditions.
- Numerical settings.
- Output measurements.
- Execution status.

This makes experiments reproducible.

---

# 15. Technical Diagrams

## 15.1 Complete engineering ecosystem

```mermaid
flowchart TB
    subgraph ENERGY["Energy System"]
        GEN["Generation"]
        STORAGE["Storage"]
        DIST["Distribution"]
    end

    subgraph MECHANICAL["Mechanical System"]
        PROP["Propulsion"]
        BRAKE["Braking"]
        STRUCT["Structure"]
    end

    subgraph ENVIRONMENT["Environmental System"]
        AIR["Air Management"]
        WATER["Water Management"]
        TEMP["Temperature"]
    end

    subgraph CONTROL["Control System"]
        SENSORS["Sensors"]
        PLC["Control Logic"]
        MONITOR["Monitoring"]
    end

    GEN --> DIST
    STORAGE --> DIST

    DIST --> PROP
    DIST --> BRAKE
    DIST --> AIR
    DIST --> WATER
    DIST --> TEMP

    SENSORS --> PLC
    PLC --> MONITOR

    PROP --> SENSORS
    BRAKE --> SENSORS
    STRUCT --> SENSORS
    AIR --> SENSORS
    WATER --> SENSORS
    TEMP --> SENSORS
```

## 15.2 Thermal-energy coupling

```mermaid
flowchart LR
    POWER["Available Electrical Power"]
    HEATER["Heating Equipment"]
    INTERIOR["Interior Thermal Environment"]
    WALL["Insulation and Exterior"]
    OUTSIDE["External Cold Environment"]

    POWER --> HEATER
    HEATER --> INTERIOR
    INTERIOR --> WALL
    WALL --> OUTSIDE
```

## 15.3 Engineering scenario lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Configured
    Configured --> Validating
    Validating --> Ready
    Validating --> Invalid
    Invalid --> Draft
    Ready --> Running
    Running --> Completed
    Running --> Failed
    Failed --> Ready
    Completed --> Analyzed
    Analyzed --> Archived
    Archived --> [*]
```

## 15.4 Subsystem dependency map

```mermaid
flowchart TD
    ELECTRIC["Electrical Supply"]
    CONTROL["Control and Monitoring"]
    PROP["Propulsion"]
    HEAT["Heating"]
    AIR["Air Circulation"]
    WATER["Water Treatment"]
    OCC["Occupied Compartments"]

    ELECTRIC --> PROP
    ELECTRIC --> HEAT
    ELECTRIC --> AIR
    ELECTRIC --> WATER
    ELECTRIC --> CONTROL

    CONTROL --> PROP
    CONTROL --> HEAT
    CONTROL --> AIR
    CONTROL --> WATER

    HEAT --> OCC
    AIR --> OCC
    WATER --> OCC
```

---

# 16. Mathematical Engineering Models

This section provides a foundation for implementing numerical experiments.

## 16.1 Energy conservation

A general energy balance:

\[
\frac{dE_{system}}{dt}
=
\dot E_{in}
-
\dot E_{out}
+
\dot E_{generated}
-
\dot E_{consumed}
\]

The precise form depends on the system boundary and selected energy terms.

## 16.2 Mechanical dynamics

\[
\sum F=ma
\]

\[
P=Fv
\]

\[
E_k=\frac{1}{2}mv^2
\]

These relationships connect mechanical force, power, velocity, and energy.

## 16.3 Thermal dynamics

\[
C_{th}\frac{dT}{dt}
=
Q_{in}-Q_{out}
\]

A more detailed model can represent multiple thermal masses and heat-transfer paths.

## 16.4 Electrical power

For a DC circuit:

\[
P=VI
\]

For a balanced three-phase AC system:

\[
P=\sqrt{3}V_L I_L\cos(\phi)
\]

Where:

- \(V_L\) is line-to-line voltage.
- \(I_L\) is line current.
- \(\phi\) is the power-factor angle.

## 16.5 Efficiency

\[
\eta=\frac{P_{useful}}{P_{input}}
\]

Efficiency should be evaluated across the relevant system boundary.

## 16.6 System optimization

A conceptual objective function:

\[
\min J =
w_1E_{consumption}
+
w_2T_{deviation}
+
w_3FailureRisk
+
w_4MaintenanceCost
\]

Subject to:

\[
P_{available}\geq P_{required}
\]

\[
T_{min}\leq T_{interior}\leq T_{max}
\]

\[
x_i\in\mathcal{F}
\]

Where \(\mathcal{F}\) represents the feasible engineering operating region.

This provides a starting point for multi-objective engineering optimization.

---

# 17. Engineering Data Architecture

## 17.1 Scenario data model

A scenario should preserve the engineering parameters and the results associated with a particular experiment.

```json
{
  "scenario_id": "SCENARIO-001",
  "name": "Extreme Cold Thermal Stress",
  "model_version": "1.0",
  "environment": {
    "external_temperature_c": -50,
    "initial_internal_temperature_c": 20
  },
  "thermal": {
    "insulation_thickness_m": 0.15,
    "heating_capacity_kw": 120
  },
  "energy": {
    "available_generation_kw": 500,
    "storage_capacity_kwh": 1000
  },
  "simulation": {
    "duration_seconds": 3600,
    "time_step_seconds": 1
  }
}
```

All values above are hypothetical example inputs, not design recommendations.

## 17.2 Simulation result schema

```json
{
  "simulation_id": "SIM-001",
  "scenario_id": "SCENARIO-001",
  "status": "completed",
  "results": {
    "internal_temperature_c": [],
    "power_demand_kw": [],
    "energy_storage_kwh": [],
    "system_efficiency": []
  },
  "events": [],
  "metadata": {
    "model_version": "1.0",
    "solver": "configured_solver"
  }
}
```

## 17.3 Suggested entity relationship diagram

```mermaid
erDiagram
    PROJECT ||--o{ ENGINEERING_SCENARIO : contains
    ENGINEERING_SCENARIO ||--o{ SIMULATION_RUN : generates
    SIMULATION_RUN ||--o{ MEASUREMENT : produces
    SIMULATION_RUN ||--o{ SYSTEM_EVENT : records
    ENGINEERING_SCENARIO ||--o{ ENGINEERING_PARAMETER : defines
    SIMULATION_RUN ||--o{ ENGINEERING_REPORT : generates

    PROJECT {
        string project_id
        string name
    }

    ENGINEERING_SCENARIO {
        string scenario_id
        string project_id
        string name
        string model_version
    }

    SIMULATION_RUN {
        string simulation_id
        string scenario_id
        string status
        datetime created_at
    }

    MEASUREMENT {
        string measurement_id
        string simulation_id
        string metric
        float value
        string unit
    }

    SYSTEM_EVENT {
        string event_id
        string simulation_id
        string event_type
        string severity
    }

    ENGINEERING_PARAMETER {
        string parameter_id
        string scenario_id
        string parameter_name
        float value
        string unit
    }

    ENGINEERING_REPORT {
        string report_id
        string simulation_id
        string report_version
    }
```

---

# 18. Failure Scenarios and Stress Testing

## 18.1 Extreme cold scenario

**Objective:** Investigate the effect of external temperature on internal thermal conditions.

Variables:
- External temperature.
- Insulation properties.
- Heating capacity.
- Internal heat generation.
- Air exchange rate.

Outputs:
- Internal temperature over time.
- Heating energy consumption.
- Thermal losses.
- Time to reach a defined threshold.

## 18.2 Reduced energy availability

**Objective:** Investigate system performance when electrical generation decreases.

Variables:
- Available generation.
- Storage state.
- Load demand.
- Conversion efficiency.
- Critical load allocation.

Outputs:
- Energy balance.
- Storage depletion.
- Unserved demand.
- System operating status.

## 18.3 Heating equipment failure

**Objective:** Examine thermal response when heating capacity is reduced or unavailable.

Outputs:
- Temperature decay.
- Heat loss.
- Time-dependent thermal response.
- Alternative operating scenarios.

## 18.4 Environmental system failure

**Objective:** Explore how reduced ventilation or filtration affects environmental conditions.

Outputs:
- Contaminant concentration.
- Ventilation demand.
- System recovery time.
- Sensitivity to occupancy.

## 18.5 Mechanical degradation

**Objective:** Examine how changing mechanical resistance affects power demand.

Outputs:
- Required tractive force.
- Mechanical power.
- Energy consumption.
- Operating efficiency.

## 18.6 Scenario comparison

```mermaid
flowchart TD
    BASE["Baseline Scenario"]
    COLD["Extreme Cold"]
    POWER["Reduced Power"]
    HEAT["Heating Failure"]
    AIR["Ventilation Failure"]
    MECH["Mechanical Degradation"]

    SIM["Simulation Engine"]
    COMPARE["Compare Engineering Outcomes"]
    REPORT["Scenario Report"]

    BASE --> SIM
    COLD --> SIM
    POWER --> SIM
    HEAT --> SIM
    AIR --> SIM
    MECH --> SIM

    SIM --> COMPARE
    COMPARE --> REPORT
```

---

# 19. Women in Engineering

## 19.1 Why this project exists

Engineering has shaped the modern world.

From power generation and transportation to medicine, aerospace, communications, and climate technology, engineers solve problems that affect millions of people.

Yet girls and women remain underrepresented in many engineering disciplines.

Snowpiercer — She Engineers the Impossible uses a dramatic systems-engineering challenge to introduce women to the technical depth and creativity of engineering.

It is not about making engineering appear easy.

It is about showing that complex engineering problems can be broken down, modeled, tested, and solved.

## 19.2 Women who changed engineering

The project can introduce learners to women whose work helped shape engineering and science.

### <a href="https://www.nasa.gov/people/margaret-hamilton/" target="_blank">Margaret Hamilton</a>

<figure>
  <img src="https://www.nasa.gov/wp-content/uploads/2023/03/266468main_7238.jpg" alt="Margaret Hamilton" width="100%">
</figure>

Computer scientist whose software engineering work helped make the Apollo missions possible.

### <a href="https://www.nasa.gov/people/katherine-johnson/" target="_blank">Katherine Johnson</a>

Mathematician whose calculations contributed to NASA's early human spaceflight missions.

### <a href="https://www.nasa.gov/people/mary-jackson/" target="_blank">Mary Jackson</a>

NASA engineer who became a pioneering figure in aerospace engineering and workplace inclusion.

### <a href="https://www.nobelprize.org/prizes/physics/2020/strickland/facts/" target="_blank">Donna Strickland</a>

Physicist whose work on chirped pulse amplification transformed laser science.

### <a href="https://www.ieee.org/" target="_blank">Women in IEEE</a>

A community and professional network supporting women in electrical, electronic, and computing engineering.

## 19.3 Engineering learning themes

| Theme | Learning objective |
|---|---|
| Women in mechanical engineering | Explore mechanical systems and design |
| Women in electrical engineering | Understand energy and power systems |
| Women in aerospace | Study propulsion and extreme environments |
| Women in computer science | Explore automation and simulation |
| Women in materials science | Understand structural and thermal materials |
| Women in environmental engineering | Investigate life-support systems |

## 19.4 Learning philosophy

**You do not need to know everything to become an engineer. You need curiosity, persistence, mathematics, experimentation, and the willingness to ask difficult questions.**

The project aims to make engineering feel like an open invitation rather than an exclusive discipline.

---

# 20. Educational Experience

## 20.1 Interactive learning modules

A potential educational experience could be divided into engineering laboratories.

### Laboratory 1 — Keep the Train Warm

Explore thermal conductivity, insulation, and heat loss.

### Laboratory 2 — Power the Train

Investigate generation, energy storage, and electrical demand.

### Laboratory 3 — Make It Move

Explore mechanical power, traction, acceleration, and resistance.

### Laboratory 4 — Keep the Air Safe

Study ventilation, air exchange, and contaminant concentration.

### Laboratory 5 — Engineer for Failure

Investigate fault trees, redundancy, and system reliability.

### Laboratory 6 — Design the Future

Compare engineering scenarios and evaluate system-level trade-offs.

## 20.2 Learning progression

```mermaid
flowchart TD
    INTRO["Introduction to the Train"]
    CONCEPTS["Learn Engineering Concepts"]
    MODEL["Build a Mathematical Model"]
    PARAMETERS["Adjust Parameters"]
    SIMULATE["Run a Simulation"]
    ANALYZE["Analyze Results"]
    IMPROVE["Improve the Design"]
    REFLECT["Engineering Reflection"]

    INTRO --> CONCEPTS
    CONCEPTS --> MODEL
    MODEL --> PARAMETERS
    PARAMETERS --> SIMULATE
    SIMULATE --> ANALYZE
    ANALYZE --> IMPROVE
    IMPROVE --> REFLECT
    REFLECT --> MODEL
```

## 20.3 Assessment ideas

Learners could be assessed on:

- Correct application of physical principles.
- Understanding of engineering assumptions.
- Ability to interpret graphs.
- Model validation.
- Scenario comparison.
- Failure analysis.
- Technical communication.
- Recognition of model limitations.

---

# 21. Suggested Technology Architecture

The actual technology stack should match the code already present in the repository.

A possible architecture for future development:

| Component | Possible technology |
|---|---|
| Web interface | React / TypeScript |
| Mobile interface | React Native / Expo |
| Backend API | Python / FastAPI |
| Numerical modeling | Python / NumPy / SciPy |
| Scientific visualization | Plotly |
| Data storage | PostgreSQL |
| Local development storage | SQLite |
| Simulation configuration | JSON / YAML |
| Technical documentation | Markdown / Mermaid |
| Testing | Pytest |
| Deployment | Docker |

## 21.1 Proposed software architecture

```mermaid
flowchart TB
    CLIENT["Web or Mobile Client"]
    API["Backend API"]
    SCENARIO["Scenario Service"]
    MODEL["Engineering Model Service"]
    SOLVER["Numerical Solver"]
    RESULTS["Results Service"]
    DB["Database"]
    VIS["Visualization Layer"]

    CLIENT --> API
    API --> SCENARIO
    SCENARIO --> MODEL
    MODEL --> SOLVER
    SOLVER --> RESULTS
    RESULTS --> DB
    RESULTS --> VIS
    VIS --> CLIENT
```

## 21.2 Numerical computation

Python's scientific ecosystem can support:

- Numerical arrays.
- Differential equations.
- Optimization.
- Statistical analysis.
- Data processing.
- Simulation result visualization.

Useful resources:

- [NumPy](https://numpy.org/)
- [SciPy](https://scipy.org/)
- [Matplotlib](https://matplotlib.org/)
- [Plotly](https://plotly.com/python/)
- [Python](https://www.python.org/)

---

# 22. Testing and Validation

## 22.1 Unit testing

Test individual engineering calculations.

Examples:

- Heat transfer.
- Electrical power.
- Mechanical force.
- Energy balance.
- Temperature response.
- Reliability calculations.

## 22.2 Integration testing

Test:
- Scenario input validation.
- Engineering model execution.
- Solver integration.
- Results storage.
- Visualization output.
- Report generation.

## 22.3 Numerical validation

Engineering models should be validated against:
- Analytical solutions for simplified cases.
- Published benchmark examples.
- Known physical relationships.
- Independent numerical implementations.
- Experimental data where available.

## 22.4 Conservation checks

A simulation should check whether its numerical results respect relevant conservation laws.

For example:

\[
Energy_{in}-Energy_{out}-\Delta Energy_{stored}
\approx 0
\]

The allowable numerical residual should be defined for the specific model and solver.

## 22.5 Example testing workflow

```mermaid
flowchart TD
    INPUT["Test Inputs"]
    UNIT["Unit Tests"]
    MODEL["Model Validation"]
    INTEGRATION["Integration Tests"]
    REGRESSION["Regression Tests"]
    REVIEW["Engineering Review"]
    PASS["Approved Test Configuration"]

    INPUT --> UNIT
    UNIT --> MODEL
    MODEL --> INTEGRATION
    INTEGRATION --> REGRESSION
    REGRESSION --> REVIEW
    REVIEW --> PASS
```

---

# 23. Installation and Development

## 23.1 Clone the repository

```bash
git clone https://github.com/lucylow/snowpiercer-she-engineers-the-impossible.git

cd snowpiercer-she-engineers-the-impossible
```

## 23.2 Inspect the project files

```bash
ls -la
```

## 23.3 Create a Python environment

If the project includes Python modules:

```bash
python -m venv .venv

source .venv/bin/activate
```

Windows:

```powershell
.venv\Scripts\activate
```

## 23.4 Install dependencies

If a requirements file exists:

```bash
pip install -r requirements.txt
```

## 23.5 Run tests

If the project uses Pytest:

```bash
pytest
```

## 23.6 Run the application

Use the entry point defined in the repository.

For example, a future Python implementation might expose:

```bash
python main.py
```

These are conditional development instructions. They should be updated to match the actual project scripts and dependency configuration.

---

# 24. Project Structure

A possible organization for a growing engineering application:

```text
snowpiercer-she-engineers-the-impossible/
│
├── README.md
├── LICENSE
├── requirements.txt
├── pyproject.toml
├── .gitignore
│
├── docs/
│   ├── architecture/
│   ├── mechanical-engineering/
│   ├── thermal-engineering/
│   ├── energy-systems/
│   ├── environmental-engineering/
│   ├── control-systems/
│   └── women-in-engineering/
│
├── app/
│   ├── frontend/
│   ├── backend/
│   └── visualization/
│
├── engineering/
│   ├── mechanical/
│   ├── thermal/
│   ├── electrical/
│   ├── environmental/
│   ├── materials/
│   ├── reliability/
│   └── control/
│
├── simulation/
│   ├── models/
│   ├── solvers/
│   ├── scenarios/
│   ├── parameters/
│   └── results/
│
├── data/
│   ├── examples/
│   ├── fixtures/
│   └── schemas/
│
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── numerical/
│   └── regression/
│
└── scripts/
    ├── run_simulation.py
    ├── validate_model.py
    └── export_results.py
```

---

# 25. Future Roadmap

## Phase 1 — Engineering foundation

- [ ] Establish the core engineering system model.
- [ ] Define subsystem boundaries.
- [ ] Document engineering assumptions.
- [ ] Build initial mathematical models.
- [ ] Create a parameter configuration system.
- [ ] Add numerical validation tests.

## Phase 2 — Thermal and energy systems

- [ ] Implement heat-transfer calculations.
- [ ] Model insulation.
- [ ] Implement internal temperature simulation.
- [ ] Model power demand.
- [ ] Add energy generation and storage.
- [ ] Build thermal-energy comparison views.

## Phase 3 — Mechanical systems

- [ ] Model train mass and resistance.
- [ ] Calculate tractive force.
- [ ] Explore mechanical power requirements.
- [ ] Add braking concepts.
- [ ] Introduce component failure scenarios.

## Phase 4 — Environmental systems

- [ ] Model ventilation.
- [ ] Explore air-quality dynamics.
- [ ] Add water balance calculations.
- [ ] Model filtration and treatment concepts.
- [ ] Introduce environmental failure scenarios.

## Phase 5 — Systems engineering

- [ ] Build subsystem dependency maps.
- [ ] Implement reliability calculations.
- [ ] Add fault-tree analysis.
- [ ] Compare redundant configurations.
- [ ] Introduce system-level optimization.

## Phase 6 — Women in engineering learning experience

- [ ] Create interactive engineering laboratories.
- [ ] Introduce women engineering pioneers.
- [ ] Add technical challenges.
- [ ] Build educational explanations.
- [ ] Include engineering career pathways.
- [ ] Add project-based learning exercises.

## Phase 7 — Advanced simulation

- [ ] Add multi-physics model coupling.
- [ ] Explore uncertainty analysis.
- [ ] Add sensitivity analysis.
- [ ] Implement more advanced numerical solvers.
- [ ] Compare simulation outputs against reference data.

---

# 26. Scientific Limitations

The fictional setting is a creative engineering framework. It is not a validated blueprint for an actual extreme-environment train.

Important scientific limitations:

1. A perpetual-motion engine is not supported by established thermodynamics.
2. Energy generation must obey conservation of energy.
3. Thermal models require realistic material properties and boundary conditions.
4. Vehicle dynamics depend on actual mass, resistance, geometry, and operating conditions.
5. Life-support models require appropriate biological, chemical, and environmental assumptions.
6. A successful numerical simulation does not automatically validate a real-world design.
7. Coupled systems may require substantially more detailed modeling than a single equation.
8. Safety-critical infrastructure requires formal engineering verification and applicable standards.

The goal is to explore engineering principles, not to claim that fictional technologies are operationally feasible.

---

# 27. Research and Technical References

## Thermodynamics and heat transfer

- [MIT OpenCourseWare — Thermodynamics](https://ocw.mit.edu/)
- [NIST — Chemistry WebBook and Physical Property Data](https://webbook.nist.gov/chemistry/)
- [NASA — Glenn Research Center](https://www1.grc.nasa.gov/)

## Mechanical engineering

- [ASME — American Society of Mechanical Engineers](https://www.asme.org/)
- [NASA — Systems Engineering](https://www.nasa.gov/reference/systems-engineering/)

## Electrical and energy engineering

- [IEEE — Institute of Electrical and Electronics Engineers](https://www.ieee.org/)
- [U.S. Department of Energy](https://www.energy.gov/)
- [NREL — National Renewable Energy Laboratory](https://www.nrel.gov/)

## Environmental engineering

- [U.S. Environmental Protection Agency](https://www.epa.gov/)
- [ASHRAE](https://www.ashrae.org/)

## Materials science

- [Materials Project](https://materialsproject.org/)
- [NIST Materials Data](https://www.nist.gov/materials)

## Women in STEM

- [Society of Women Engineers](https://swe.org/)
- [Women in Engineering — IEEE](https://wie.ieee.org/)
- [National Girls Collaborative Project](https://ngcproject.org/)
- [UNESCO — Women in Science](https://www.unesco.org/en/gender-equality/science)

---

# Final Mission

## She Engineers the Impossible.

The most difficult engineering problems rarely belong to one discipline.

They require people who understand how machines, energy, materials, environments, software, and human needs interact.

Snowpiercer provides a dramatic setting for exploring these connections.

But the real subject is engineering.

It is about asking difficult questions, developing mathematical models, testing assumptions, learning from failure, and building better systems.

**The future of engineering needs more women designing the systems that keep our world moving.**

---

**Project:** Snowpiercer — She Engineers the Impossible  
**Repository:** https://github.com/lucylow/snowpiercer-she-engineers-the-impossible

**Theme:** Women in Engineering · Extreme Environments · Systems Engineering · Scientific Computing · STEM Education
