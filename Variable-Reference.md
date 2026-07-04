# Variable Reference

This page defines the variables used in the **AirCat** project.  
Each entry includes the **name**, **units**, and a short description.  
All names follow **camelCase**, starting with lowercase, and suffixes indicate **units**.  
angles are expressed in signed angles (usually in degrees when variables have a _deg suffix but sometimes in radians, where variables have a _rad suffix ) NOTE: When using typed quantities and in generic equations, the suffix may be omitted. The general rule is to make the unit unambiguous in whichever context you are in during real world calculations.

## Conventions

World frame North East Down (NED):

+X = North

+Y = East

+Z = Down

Body frame :

+X = forward (toward bow)

+Y = to the right (starboard)

+Z = down (toward keel)

Where epsilon is a small positive constant. signed angles in radians are in range  -( pi - epsilon) rad to pi rads. signed angles in degrees are in range  -( 180- epsil on) deg to 180 deg.


## Core State Variables when requiring to represent physical quantities using floating point

| Variable name                | Units      | Perspective (Frame) | Description |
|-------------------------------|------------|-------------|------------|
| `heelAngle_deg`              | deg signed        | body, (helm looking forward along X) | Boat roll angle around X. Positive = starboard hull down, negative = port hull down. |
| `heelAngle_rad`              | rad signed       | body, (helm looking forward along X) | Boat roll angle around X. Positive = starboard hull down, negative = port hull down. |
| `heelAngleError_deg`         | deg signed       | body, (helm looking forward along X) | Error between ideal and actual heel. TargetHeelAngle_deg - heelAngle_deg. |
| `heelAngleError_rad`         | rad  signed      | body, (helm looking forward along X) | Error between ideal and actual heel. TargetHeelAngle_rad - heelAngle_rad|
| `heelRate_deg_per_s`               | deg signed/s      | body, (helm looking forward along X )| Time derivative of roll angle around X. Positive = rolling toward starboard hull down. |
| `heelRate_rad_per_s`               | rad signed/s      | body, (helm looking forward along X )| Time derivative of roll angle around X. Positive = rolling toward starboard hull down. |
| `heelAccel_deg_per_s2`               | deg signed/s2      | body, (helm looking forward along X )| rate of change of roll rate around X. Positive = increasing rollrate toward starboard hull down. |
| `heelAccel_rad_per_s2`               | rad signed/s2      | body, (helm looking forward along X )| rate of change of roll rate around X. Positive = increasing rollrate toward starboard hull down. |
| `yawAngle_deg`               | deg signed       | world, looking down Z axis | Boat yaw/heading angle relative to North. Heading north is 0 deg. Heading East is 90 deg |
| `yawAngle_rad`               | rad signed       | world, looking down Z axis | Boat yaw/heading angle relative to North. Heading north is 0 rad. Heading East is pi/2 rad |
| `yawRate_deg_per_s`                | deg signed/s      | world, looking down Z axis| Yaw rate from gyro. Positive = turning to starboard. |
| `yawRate_rad_per_s`                | rad signed/s      | world, looking down Z axis| Yaw rate from gyro. Positive = turning to starboard. |

---

## constants 
| Variable name   | Units      |
|-----------------|------------|
| `airDensity_kg_per_m3` | kg/m3 |
| `gravityAccel_m_per_s2` | m/s2 |
---

## Wind & Sail Variables

| Variable name                   | Units   | Perspective (Frame)  | Description |
|---------------------------------|---------|---------------|-------------|
| `apparentWindSpeed_m_per_s`        | m/s    unsigned   | body | Apparent wind speed measured in plane of onboard anemometer, assumed to be in boats z axis. Always greater than equal to 0 m/s |
| `apparentWindFromAngle_deg`        | deg signed      | body | Apparent wind angle relative to boat centerline, measured in plane of wind vane, assumed to be in boats z axis. 0 deg is apparent wind blowing from directly ahead.  Positive = apparent wind from starboard(right) side |
| `apparentWindFromAngle_rad`        | rad signed    | body | Apparent wind angle relative to boat centerline, measured in plane of wind vane, assumed to be in boats z axis. 0 rad is apparent wind blowing from directly ahead.  Positive = apparent wind from starboard(right) side |
| `apparentWindVector_m_per_s`| m/s |  body | apparent wind in 3d vector form |
| `trueWindSpeed_m_per_s`            | m/s  unsigned     | world | True wind speed estimate. |
| `trueWindFromAngle_deg`            | deg  signed     | world | True wind angle estimate in world Z plane. 0 deg is from North, from East is 90 deg|
| `trueWindFromAngle_rad`            | rad signed      | world | True wind angle estimate in world Z plane. 0 deg is from North, from East is pi/2 rad|
| `sailAngle_deg`                | deg  signed     | body | Estimated angle of sail relative to boat centerline. Positive = sail filling on starboard tack, boom on port side of centre. |
| `sailAngle_rad`                | rad signed      | body | Estimated angle of sail relative to boat centerline. Positive = sail filling on starboard tack, boom on port side of centre. |
| `absSailAngle_deg`             | deg  unsigned     | body | Absolute value of sailAngle_deg|
| `absSailAngleMin_deg`             | deg  unsigned     | body | constant. the minimum allowed absSailAngle_deg, always >= 0 deg|
| `absSailAngleMin_rad`             | rad unsigned      | body | constant. the minimum allowed absSailAngle_deg, always >= 0 rad|
| `absSailAngleMax_deg`             | deg unsigned      | body | constant. the maximum allowed absSailAngle_deg, always <= 90 deg|
| `absSailAngleMax_rad`             | rad unsigned      | body | constant. the maximum allowed absSailAngle_deg, always <= pi/2 rad|
| `sailAOA_deg`                  | deg  signed     | rig | Estimated angle of attack of sail relative to apparent wind. Positive = wind from starboard side of boat. causing heel to port (negative heel)|
| `sailAOA_rad`                  | rad signed      | rig | Estimated angle of attack of sail relative to apparent wind. Positive = wind from starboard side of boat, causing heel to port (negative heel) |
| `targetHeelAngle_deg`       | deg  signed     | body | constant. The ideal angle of heel , if there is enough potential rollMoment from wind to 'fly a hull'|
| `targetHeelAngle_rad`       | rad signed      | body | constant. The ideal angle of heel , if there is enough potential rollMoment from wind to 'fly a hull'|
| `absTargetHeelAngle_deg`       | deg unsigned      | body |  The absolute value of targetHeelAngle_deg|
| `absTargetHeelAngle_rad`       | deg unsigned     | body |  The absolute value of targetHeelAngle_rad|
| `absSailAOA_deg`               | deg unsigned      | rig | absolute value of sail angle of attack|
| `absSailAOA_rad`               | rad unsigned      | rig | absolute value of sail angle of attack|
| `absMainsheetAngleCommand_deg`    | deg unsigned      | body | Desired sail angle commanded by controller. Absolute value. Actual sail angle depends on how wind is blowing on sail|
| `absMainsheetAngleCommand_rad`    | rad unsigned      | body | Desired sail angle commanded by controller. Absolute value. Actual sail angle depends on how wind is blowing on sail|
| `sailArea_m2`                  | m^2 |   n/a | the sail area of the vessel |
|  `boatMass_kg`                   | kg |  n/a  | the boat mass in kg |
|  `boatBeam_m`                   | kg |  n/a  | the boat beam in m. Only really applicable for a cat |
| `sailVerticalCofE_m`            | m signed |  body | the height of the sail center of effort relative to some nominal point the boat pivots around when heeling |
---

## Boat Motion Variables

| Variable name                 | Units     | Frame | Description |
|-------------------------------|-----------|-------|-------------|
| `boatSpeed_m_per_s`              | m/s        | body | Boat speed relative to water . |
| `boatAccelX_m_per_s2`            | m/s²       | body | Forward acceleration of the boat  X axis) . |
| `boatAccelY_m_per_s2`            | m/s²       | body | Lateral acceleration (body frame Y). |
| `heelOverturningMoment_Nm` | N.m  | body | Estimated heel overturning moment acting on the boat around X axis. A positive apparent wind ( from stbd) will give a positive heeling moment |
| `heelRightingMoment_Nm`    | N.m  | body | Estimated heel righting moment acting on the boat around X axis.  A positive heel angle ( stbd hull down) will give a negative righting moment|
| `heelMOI_kg_m2`                    | kg·m² | body | Roll moment of inertia of the boat (constant, from physical model). |

---

## Control Variables

| Variable name                  | Units      | Description |
|--------------------------------|------------|-------------|
| `timeStep_s`              | s          | Time step for control loop. |
| `timeStep_ms`              | ms          | Time step for control loop. |
| `timeStep_us`              | us          | Time step for control loop. |


---

## Notes

- All angles are **signed** according to defined conventions.  
- Commands (`*_Command`) are outputs from control algorithms.  
- Measurements (`*_deg`, `*_mps`, `*_Nm`) come from sensors or estimators.  
- When expressed as floats Units are explicitly written in variable names to avoid ambiguity.  When written using physical quantity types ( such as quan, pqs, mpusz_units), the units may be omitted.
