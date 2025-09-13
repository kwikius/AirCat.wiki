# Variable Reference

This page defines the variables used in the **AirCat** project.  
Each entry includes the **name**, **units**, and a short description.  
All names follow **camelCase**, starting with lowercase, and suffixes indicate **units**.  

## Conventions

# Sign Conventions

The following diagrams define the **positive directions** for angles and rates used in AirCat.  
All are referenced from the **helmsman’s point of view** (looking forward from the stern).

- **Angles (deg)**  
  - Positive angles follow the **right-hand rule**:  
    - Roll: starboard hull down → positive, port hull down → negative.  
    - Apparent wind: bow = 0°, starboard side = positive, port side = negative.  
    - Sail: 0° = sail aligned with boat centerline; positive = to starboard, negative = to port.  
  - Angles are in **degrees**, not radians.  

---

## Roll Angle (heel)

- **Rates**  
  - Expressed in **deg/s** (dps).  
  - Sign convention matches the corresponding angle.

- **Commands vs Measurements**  
  - Measured values (from sensors) have descriptive names.  
  - Control commands (from algorithm) use a `Command` suffix.

---

## Core State Variables

| Variable name                | Units      | Perspective | Description |
|-------------------------------|------------|-------------|------------|
| `rollAngle_deg`              | deg        | body, helm looking forward along X | Boat roll angle around X. Positive = starboard hull down, negative = port hull down. |
| `rollRate_dps`               | deg/s      | body, helm looking forward along | Time derivative of roll angle around X. Positive = rolling toward starboard hull down. |
| `yawAngle_deg`               | deg        | world, looking down Z axis | Boat yaw/heading angle relative to North. Heading north is 0 deg. Heading East is 90 deg |
| `yawRate_dps`                | deg/s      | world, looking down Z axis| Yaw rate from gyro. Positive = turning to starboard. |

---

## Wind & Sail Variables

| Variable name                   | Units      | Description |
|---------------------------------|------------|-------------|
| `apparentWindSpeed_mps`        | m/s        | Apparent wind speed measured by onboard anemometer. |
| `apparentWindAngle_deg`        | deg        | Apparent wind angle relative to boat centerline. Positive = wind from starboard. |
| `trueWindSpeed_mps`            | m/s        | True wind speed estimate (optional, derived from GPS). |
| `trueWindAngle_deg`            | deg        | True wind angle relative to boat centerline (optional). |
| `sailAngle_deg`                | deg        | Measured angle of sail relative to centerline. Positive = to starboard. |
| `mainsheetAngleCommand_deg`    | deg        | Desired sail angle commanded by controller. Positive = to starboard. |

---

## Boat Motion Variables

| Variable name                 | Units      | Description |
|-------------------------------|------------|-------------|
| `boatSpeed_mps`              | m/s        | Boat speed relative to water (from GPS or paddlewheel). |
| `boatAccelX_mps2`            | m/s²       | Forward acceleration of the boat (body frame X). |
| `boatAccelY_mps2`            | m/s²       | Lateral acceleration (body frame Y). |
| `heelMomentEstimate_Nm`      | Nm         | Estimated heel (overturning) moment acting on the boat. |
| `rollMOI_kgm2`               | kg·m²      | Roll moment of inertia of the boat (constant, from physical model). |

---

## Control Variables

| Variable name                  | Units      | Description |
|--------------------------------|------------|-------------|
| `sampleTime_sec`              | s          | Time step for control loop. |
| `rollAngleSetpoint_deg`       | deg        | Desired roll angle (often 0° for level). |
| `heelMomentSetpoint_Nm`       | Nm         | Desired heel moment (controller tries to maintain). |
| `controllerGain_P`            | —          | Proportional gain for control loop. |
| `controllerGain_I`            | —          | Integral gain for control loop. |
| `controllerGain_D`            | —          | Derivative gain for control loop. |

---

## Notes

- All angles are **signed** according to defined conventions.  
- Commands (`*_Command`) are outputs from control algorithms.  
- Measurements (`*_deg`, `*_mps`, `*_Nm`) come from sensors or estimators.  
- Units are explicitly written in variable names to avoid ambiguity.  
