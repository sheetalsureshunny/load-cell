# load-cell
Load Cell Calibration Analyzer


      Overview
The Load Cell Calibration Analyzer is a web-based engineering application designed to automate the calibration of a load cell using an HX711 amplifier and Teensy 4.1 microcontroller.

The application acquires raw ADC values directly from the Teensy through USB Serial communication, organizes loading and unloading measurements, computes calibration parameters, and generates professional calibration reports and graphs.


     Features 
Serial Communication
Connect directly to Teensy 4.1 using Web Serial API
Automatic serial port detection
Configurable baud rate (default: 115200)
Live ADC monitoring
Start and stop data acquisition
Data Acquisition
Capture raw HX711 ADC values
Loading and unloading measurements recorded separately
Automatic averaging of multiple samples
Real-time data logging
Calibration Analysis
Loading table generation
Unloading table generation
Combined calibration table generation
Best-fit linear regression
Sensitivity calculation
Calibration factor calculation
Offset determination
Linearity (R²) calculation
Hysteresis Analysis
Loading vs unloading comparison
Maximum hysteresis calculation
Hysteresis percentage calculation
Hysteresis visualization
Graphs
Calibration Curve
Loading Curve
Unloading Curve
Hysteresis Curve
Residual Error Plot
Live ADC vs Time Plot
Reporting
Export CSV
Export Excel Workbook
Export PDF Calibration Report

     System Architecture
Load Cell
    │
    ▼
HX711
    │
    ▼
Teensy 4.1
    │ USB Serial
    ▼
Calibration Web App
    │
    ├── Data Acquisition
    ├── Calibration Analysis
    ├── Hysteresis Analysis
    ├── Graph Generation
    └── Report Generation

    Data Collection Workflow
Step 1: Zero Load Capture

Ensure no load is applied to the load cell.

The system records raw ADC values:
-449048
-449055
-449060
-449063
The average value becomes the unloaded reference.


Step 2: Loading Measurements

Apply known weights incrementally:
0 kg
1 kg
2 kg
3 kg
...
10 kg
For each weight:

User enters the weight.
Application captures N samples.
Average ADC value is calculated.
Data is stored in the Loading Table.

Example:
Weight (kg)	Unloading ADC
0	-449048.350
1	-537659.959
2	-627118.491
Combined Calibration Table

The application automatically creates:

Weight (kg)	Loading ADC	Unloading ADC	Mean ADC
0	-449048.350	-449048.350	-449048.350
1	-537446.471	-537659.959	-537553.215
2	-626209.245	-627118.491	-626663.868

Mean ADC is calculated as:

Mean ADC=
2
Loading ADC+Unloading ADC
	​

Calibration Curve

The calibration curve is generated using:

X-axis → Weight (kg)
Y-axis → Mean ADC Count

A linear regression model is fitted:

ADC=mW+c

Where:

ADC = Measured HX711 count
W = Applied weight
m = Slope (Sensitivity)
c = Intercept
Calibration Factor

The calibration factor is determined from the slope of the best-fit line.

Calibration Factor = Slope

Example:

ADC = -88760W - 449048

Then:

Calibration Factor = -88760

Generated Arduino code:

float calibration_factor = -88760.0;
Hysteresis Calculation

Maximum hysteresis is calculated as:

Hysteresis(%)=
Full Scale Output
max∣Loading−Unloading∣
	​

×100

The application displays:

Hysteresis table
Maximum hysteresis
Hysteresis percentage
Hysteresis graph
Expected Serial Format

The Teensy sends only raw ADC values:

-449048
-449055
-449060
-449063

No weight values are transmitted.

The user enters the corresponding weight manually during calibration.

       Technology Stack
Frontend
React
TypeScript
Tailwind CSS
Plotly.js
Backend
Flask 

        Data Analysis
Pandas
NumPy
SciPy
scikit-learn
Reporting
ReportLab
OpenPyXL

         Typical Calibration Procedure
Connect Teensy 4.1.
Open web application.
Connect to serial port.
Capture zero-load readings.
Record loading measurements.
Record unloading measurements.
Generate combined table.
Generate calibration graph.
Compute slope and calibration factor.
Export calibration report.
Upload generated calibration factor to Teensy firmware.
Intended Hardware
Teensy 4.1
HX711 ADC Module
Single-point or beam load cell
USB Serial communication
Windows/Linux/macOS compatible system

This application is intended for laboratory-grade load cell characterization, calibration, hysteresis analysis, and sensitivity determination.
