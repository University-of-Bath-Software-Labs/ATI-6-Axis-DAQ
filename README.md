# ATI 6 Axis Load Cell DAQ

LabVIEW application for acquiring, visualising and recording data from an ATI 6-axis load cell and National Instruments DAQ hardware.

The application enables simultaneous monitoring of force/torque measurements and analogue DAQ channels, with optional load cell zeroing and CSV data logging for experimental testing and analysis.

---

## Requirements

### Hardware

- ATI Ethernet-enabled 6-axis load cell
- National Instruments DAQ device
- Ethernet connection to the ATI load cell

### Software

- NI-DAQmx Runtime

---

# How to Run the Application

There are two ways to use this program.

## Option 1 - Run in the LabVIEW Development Environment

1. Clone or download this repository.

2. Open:

```text
ATI 6 Axis Load Cell DAQ.lvproj
```
<img alt="Project in file explorer image" src="https://github.com/user-attachments/assets/b50319f5-8894-4794-9878-03ca38176043" />

3. In the Project Explorer, open:

```text
Main.vi
```
<img alt="Main VI in project explorer image" src="https://github.com/user-attachments/assets/246c65fd-b0c6-42fa-ad4d-10b72a1c9069" />

4. Press the Run arrow in LabVIEW.

<img alt="Run arrow image" src="https://github.com/user-attachments/assets/261b8626-c8a8-4261-afd1-0c81152a23cd" />

> **Important:** The application should be opened and run from the LabVIEW Project.
>
> This option is primarily intended for development, maintenance and modification of the application.

---

## Option 2 - Build and Run as a Desktop Application (Recommended)

For normal use, running the program as a built application is recommended.

### Building the Application

1. Open:

```text
ATI 6 Axis Load Cell DAQ.lvproj
```

2. In the Project Explorer, expand:

```text
Build Specifications
```

3. Right-click:

```text
LCDAQ EXE
```

4. Select:

```text
Build
```
<img alt="Build in project explorer image" src="https://github.com/user-attachments/assets/6fb49ea5-accb-4581-8be9-140f18fee5b3" />

The built application will be created in:

```text
C:\ATI 6 Axis DAQ App
```

The executable is:

```text
ATI 6 Axis DAQ.exe
```

### Running the Application

Navigate to:

```text
C:\ATI 6 Axis DAQ App
```

Launch:

```text
ATI 6 Axis DAQ.exe
```
<img alt="EXE in file explorer image" src="https://github.com/user-attachments/assets/c79c27ff-8e93-4051-a167-de45c7382411" />

The application can now be used without the LabVIEW Development Environment.

> This is the recommended method for day-to-day use and experimental data collection.

---

## Runtime Requirements

The built application requires:

- NI-DAQmx Runtime
- National Instruments DAQ hardware
- ATI Ethernet-enabled 6-axis load cell
- Network connectivity between the PC and the load cell

If the application cannot detect the load cell or DAQ device, verify the hardware connections and ensure the appropriate NI software is installed.

---

# Using the Application

## 1. Configure the Load Cell

Enter the IP address of the ATI load cell.

If required, enable **Zero Readings?** before starting acquisition.

<img alt="Base FP image" src="https://github.com/user-attachments/assets/fd777c37-1d22-4a3e-8110-e49ad9b224e9" />

> Zeroing should only be performed when no external load is applied to the sensor.

## 2. Configure the DAQ

Select the required DAQ device from the **Device Name** dropdown.

Set the required **Update Interval (ms)**.

Select **Select Channel(s)** to configure the analogue input channels.

For each channel:

- Enable or disable acquisition
- Enter a channel description
- Apply scaling if required
- Apply an offset if required

Select **Update** to save the channel configuration.

<img alt="Channel select image" src="https://github.com/user-attachments/assets/25f93e0a-f114-4fa2-a9f8-bcc71766f048" />

## 3. Start Acquisition

Press **Start** to begin data acquisition.

The application will begin reading:

- ATI load cell measurements
- Selected DAQ channels

Live measurements will be displayed on the front panel.

<img alt="Start image" src="https://github.com/user-attachments/assets/d2ab4127-43a0-4520-bcaf-3ef9c91a643c" />

## 4. Record Data

Enable **Record?** at any point during acquisition to begin logging data.

Recording can be enabled or disabled without stopping acquisition.

When recording is enabled, data is written to a CSV file.

<img alt="Record image" src="https://github.com/user-attachments/assets/109a356f-2dfc-403d-9058-4af9f621d351" />

## 5. Stop Acquisition

Press **Stop** to safely end the acquisition session.

---

# Data Format

Recorded data is stored in CSV format and can be opened directly in:

- Microsoft Excel
- MATLAB
- Python
- Origin
- Other analysis software

Recorded data includes:

- Elapsed time
- Timestamp
- Selected DAQ channel values
- Force measurements (Fx, Fy, Fz)
- Torque measurements (Tx, Ty, Tz)

CSV structure automatically adjusts to match the selected DAQ channels.

Example:

```csv
Time,Timestamp,Channel 0,Channel 1,Fx (N),Fy (N),Fz (N),Tx (Nm),Ty (Nm),Tz (Nm)
4.100000,15:08:15.182,5.308919,4.336004,-24.968430,9.107396,-12.649877,0.455977,0.266831,-0.176510
```

---

# Output Files

CSV files are automatically named using the experiment start timestamp.

Example:

```text
Results03Dec2026 15h08m11s.csv
```

Elapsed time within the file is referenced from the moment acquisition is started.

Recording can be enabled and disabled during acquisition. Data is only written to the CSV file whilst recording is enabled.

---

# Typical Workflow

1. Connect the ATI load cell and DAQ hardware.
2. Launch the application.
3. Configure the load cell IP address.
4. Select the DAQ device.
5. Configure acquisition channels.
6. Optionally enable load cell zeroing.
7. Press **Start**.
8. Enable **Record?** when data logging is required.
9. Disable **Record?** or press **Stop** to finish.

---

# Support

For support, maintenance or bug reports, please contact the Electronics & Software Labs, University of Bath.
