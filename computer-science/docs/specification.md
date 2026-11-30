MP035 – River-Level Flood Early Warning System

1. Problem Statement
   Cover the following points:

- Rising river levels can cause flooding in downstream communities.
- Delayed detection can result in property damage and loss of life.
- Monitoring river levels and their rate of increase can provide earlier warnings.
- The project simulates an IoT-based river monitoring and flood early-warning system using Python.

2. Project Objectives

- Monitor river levels at three monitoring stations.
- Calculate the rate of water-level change.
- Classify readings into flood alert stages.
- Estimate the time remaining before the next alert threshold is reached.
- Detect and reject invalid or missing readings.
- Visualise river-level trends.
- Generate analysis reports.

3. Functional Requirements
   ID Requirement
   FR01 Read river-level measurements from a CSV file.
   FR02 Load station-specific alert thresholds.
   FR03 Validate incoming measurements.
   FR04 Calculate the rate of rise for each station.
   FR05 Determine the alert stage of each valid reading.
   FR06 Estimate the time to the next alert threshold.
   FR07 Provide an interactive command-line menu.
   FR08 Plot river levels and alert thresholds.
   FR09 Export processed results to CSV files.
   FR10 Report missing and invalid measurements.
   FR11 Provide upstream-based downstream warnings as an optional enhancement.

4. System Inputs
   Input Data type Description
   Timestamp Datetime Date and time of measurement
   Station ID String Monitoring station identifier
   River level Float Recorded water level
   Advisory threshold Float First alert threshold
   Warning threshold Float Second alert threshold
   Critical threshold Float Highest alert threshold
   Menu selection Integer User-selected operation

5. System Outputs
   Output Description
   River level Recorded water level at each station
   Rate of rise Change in river level per hour
   Alert stage Normal, Advisory, Warning or Critical
   Predicted alert time Estimated hours before the next threshold
   Validation report Missing and invalid measurements
   Analysis report Processed CSV results
   Graphs River-level trends and alert thresholds
   CLI dashboard Monitoring information and alerts

6. Units of Measurement
   Quantity Unit
   River level Metres (m)
   Rate of rise Metres per hour (m/h)
   Reading interval 30 minutes
   Predicted time Hours (h)
   Monitoring duration 10 days
   Number of stations 3
   Expected total readings 1,440

Rate-of-rise formula
\[
R=\frac{L_2-L_1}{t_2-t_1}
\]
Where:

- \(L_2\) is the current river level.
- \(L_1\) is the previous river level.
- \(t*2-t_1\) is the elapsed time in hours.
  Time-to-next-alert formula
  \[
  T=\frac{L*{\text{threshold}}-L\_{\text{current}}}{R}
  \]
  This prediction applies when the rate of rise is positive and a higher alert threshold exists.

7. System Assumptions
   Parameter Proposed value
   Data source Synthetic sensor measurements
   Random seed 42
   Monitoring stations Upstream, Midstream, Downstream
   Sampling interval 30 minutes
   Monitoring period 10 days
   Prediction method Straight-line extrapolation
   Programming language Python 3.12.3
   Development environment VS Code and Ubuntu WSL
   Interface Command-line application
   Libraries Python standard library, NumPy and Matplotlib

Alert thresholds
Station Advisory Warning Critical
Upstream 2.0 m 2.5 m 3.0 m
Midstream 2.5 m 3.0 m 3.5 m
Downstream 3.0 m 3.5 m 4.0 m

8. Acceptance Examples
   These are proposed expected results that we will verify once the program is implemented.
   Test Input Expected result
   AC01 Level increases from 2.0 m to 2.05 m in 30 minutes 0.1 m/h
   AC02 Current level 2.0 m, next threshold 2.5 m, rate 0.1 m/h 5 hours
   AC03 Upstream level 2.5 m Warning
   AC04 Downstream level 4.0 m Critical
   AC05 Level decreases from 2.5 m to 2.4 m in 30 minutes −0.2 m/h
   AC06 Missing river-level measurement Reading rejected and reported
   AC07 Negative river-level measurement Reading rejected and reported under our simulation assumptions
   AC08 Rate of rise equals zero No finite alert-time prediction
   AC09 First reading at a station Rate unavailable
   AC10 Station already at Critical stage No higher alert threshold

9. Project Limitations
   Consider these limitations in your specification:

- Synthetic rather than real-world sensor data.
- No physical IoT sensors.
- No live weather information.
- No external APIs.
- Predictions assume a constant rate of rise.
- Unpredictable rainfall may affect prediction accuracy.
- Simulated thresholds are not official flood-warning thresholds.
- The application is intended for educational purposes, not real-world emergency decision-making.

10. Relationship to FEE 3131
    The project relates to Module 6 – IoT Networks of Sensors through the following concepts:
    IoT concept Project implementation
    Distributed sensors Three river monitoring stations
    Periodic sampling Measurements every 30 minutes
    Data collection CSV-based sensor records
    Central processing Python analysis system
    Sensor validation Detection of invalid and missing readings
    Automated alerts Threshold-based flood classification
    Predictive monitoring Time-to-next-alert estimation
    Data visualisation Matplotlib graphs
