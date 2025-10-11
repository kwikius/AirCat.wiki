# Variable Reference

This page defines the variables used in the **AirCat** project.  
Each entry includes the **name**, **units**, and a short description.  
All names follow **camelCase**, starting with lowercase, and suffixes indicate **units**.  
angles are expressed in signed angles (usually in degrees when variables have a _deg suffix but ometimes in radians, where variables have a _rad suffix )

## Conventions

World frame North East Down (NED):

+X = North

+Y = East

+Z = Down

Body frame :

+X = forward (toward bow)

+Y = to the right (starboard)

+Z = down (toward keel)


## Core State Variables when requiring to represent physical quantities using floating point

| Variable name                | Units      | Perspective (Frame) | Description |
|-------------------------------|------------|-------------|------------|
| `rollAngle_deg`              | deg        | body, (helm looking forward along X) | Boat roll angle around X. Positive = starboard hull down, negative = port hull down. |
| `rollAngle_rad`              | rad        | body, (helm looking forward along X) | Boat roll angle around X. Positive = starboard hull down, negative = port hull down. |
| `rollRate_deg_per_s`               | deg/s      | body, (helm looking forward along X )| Time derivative of roll angle around X. Positive = rolling toward starboard hull down. |
| `rollRate_rad_per_s`               | rad/s      | body, (helm looking forward along X )| Time derivative of roll angle around X. Positive = rolling toward starboard hull down. |
| `yawAngle_deg`               | deg        | world, looking down Z axis | Boat yaw/heading angle relative to North. Heading north is 0 deg. Heading East is 90 deg |
| `yawRate_deg_per_s`                | deg/s      | world, looking down Z axis| Yaw rate from gyro. Positive = turning to starboard. |
| `yawRate_rad_per_s`                | rad/s      | world, looking down Z axis| Yaw rate from gyro. Positive = turning to starboard. |

---

## constants 
| Variable name   | Units      |
|-----------------|------------|
| `airDensity_kgpm3` | kg/m3 |
| `gravityAccel_mps2` | m/s2 |
---

## Wind & Sail Variables

| Variable name                   | Units   | Perspective (Frame)  | Description |
|---------------------------------|---------|---------------|-------------|
| `apparentWindSpeed_mps`        | m/s       | body | Apparent wind speed measured in plane of onboard anemometer, assumed to be in boats z axis. |
| `apparentWindFromAngle_deg`        | deg       | body | Apparent wind angle relative to boat centerline, measured in plane of wind vane, assumed to be in boats z axis. 0 deg is apparent wind blowing from directly ahead.  Positive = apparent wind from starboard(right) side |
| `apparentWindVelocityVector_mps`| m/s |  body | apparent wind in 3d vector form |
| `trueWindSpeed_mps`            | m/s       | world | True wind speed estimate. |
| `trueWindFromAngle_deg`            | deg       | world | True wind angle estimate in world Z plane. 0 deg is from North, from East is 90 deg|
| `sailAngle_deg`                | deg       | body | Estimated angle of sail relative to boat centerline. Positive = to starboard. |
| `absSailAngle_deg`             | deg       | body | Absolute value of sailAngle_deg|
| `sailAngleMin_deg`             | deg       | body | constant. the minimum allowed absSailAngle_deg, always >= 0 deg|
| `sailAngleMax_deg`             | deg       | body | constant. the maximum allowed absSailAngle_deg, always <= 90 deg|
| `sailAOA_deg`                  | deg       | rig | Estimated angle of attack of sail relative to apparent wind. Positive = wind from starboard side of boat|
| `targetHeelAngle_deg`       | deg       | body | constant. The ideal angle of heel , if there is enough potential rollMoment from wind to 'fly a hull'|
| `absTargetHeelAngle_deg`       | deg       | body |  The absolute value of targetHeelAngle_deg|
| `absSailAOA_deg`               | deg       | rig | absolute value of sail angle of attack|
| `absMainsheetAngleCommand_deg`    | deg       | body | Desired sail angle commanded by controller. Absolute value. Actual sail angle depends on how wind is blowing on sail|
| `sailArea_m2`                  | m^2 |   n/a | the sail area of the vessel |
|  `boatMass_kg`                   | kg |  n/a  | the boat mass in kg |
|  `boatBeam_m`                   | kg |  n/a  | the boat beam in m. Only really applicable for a cat |
| `sailVerticalCofE_m`            | m |  body | the height of the sail center of effort relative to some nominal point the boat pivots around when heeling |
| `boatRightingMoment_Nm`   |   N.m |  body | The boats righting moment at some small angle of heel | 
---

## Boat Motion Variables

| Variable name                 | Units     | Frame | Description |
|-------------------------------|-----------|-------|-------------|
| `boatSpeed_mps`              | m/s        | body | Boat speed relative to water . |
| `boatAccelX_mps2`            | m/s²       | body | Forward acceleration of the boat  X axis) . |
| `boatAccelY_mps2`            | m/s²       | body | Lateral acceleration (body frame Y). |
| `rollOverturningMomentEstimate_Nm`  | Nm  | body | Estimated roll overturning moment acting on the boat around X axis |
| `rollRightingMomentEstimate_Nm`     | Nm  | body | Estimated roll righting moment acting on the boat around X axis |
| `rollMOI_kgm2`                      | kg·m² | body | Roll moment of inertia of the boat (constant, from physical model). |

---

## Control Variables

| Variable name                  | Units      | Description |
|--------------------------------|------------|-------------|
| `timeStep_sec`              | s          | Time step for control loop. |
| `rollAngleSetpoint_deg`       | deg        | Desired roll angle (often 0° for level). |
| `rollMomentSetpoint_Nm`       | Nm         | Desired roll moment (controller tries to maintain). |
| `controllerGain_P`            | —          | Proportional gain for control loop. |
| `controllerGain_I`            | —          | Integral gain for control loop. |
| `controllerGain_D`            | —          | Derivative gain for control loop. |

---

## Notes

- All angles are **signed** according to defined conventions.  
- Commands (`*_Command`) are outputs from control algorithms.  
- Measurements (`*_deg`, `*_mps`, `*_Nm`) come from sensors or estimators.  
- Units are explicitly written in variable names to avoid ambiguity.  
