
---

# 📘 Wiki – MiddlewareEpsonVision

---

# 🏠 Home

## Overview

**MiddlewareEpsonVision** is a Windows Forms middleware application that integrates:

* Mech-Mind Vision System
* Epson RC+ (RC70) Robot Controller
* TCP-based robot communication

The application receives toolpath data from a vision system (or local test file), converts it into Epson-compatible robot points, updates the RC+ project, and optionally executes robot motion sequentially via TCP.

---

## Main Responsibilities

* Parse vision raw data
* Generate `.pts` files
* Update Epson RC+ global variables
* Handle TCP robot communication
* Execute Move commands with acknowledgment verification

---

## System Architecture

```
Vision System (Mech-Mind)
            │
            │ TCP
            ▼
MiddlewareEpsonVision
            │
            ├── Generate .pts file
            ├── Update RC+ variables
            └── Send Move commands via TCP
                    │
                    ▼
            Epson RC+ Robot Controller
```

---

---

# ⚙️ Installation & Setup

## Requirements

* Windows OS
* .NET Framework
* Epson RC+ 7.0
* RCAPINet.dll
* TCP-enabled Epson Robot Controller

---

## Epson RC+ Configuration

The application connects to a specific RC+ project:

```
C:\EpsonRC70\projects\DandyGlazing_TYP_260114_2\DandyGlazing_TYP_260114_2.sprj
```

You must update this path in:

```
UpdatetoRobotRC()
```

---

## Required Global Variables in RC+

| Variable Name      | Type               | Description                  |
| ------------------ | ------------------ | ---------------------------- |
| gPI_numberofvpoint | Integer (Preserve) | Number of vision points      |
| gB_vpointready     | Boolean            | Flag indicating points ready |

---

---

# 📡 Vision Data Format

## Expected Input Format

Comma-separated values:

```
200,0,0,<numberOfPoints>,...,X,Y,Z,U,V,W,X,Y,Z,U,V,W,...
```

Where:

* `values[3]` = number of points
* Each point = 6 values:

  * X, Y, Z
  * U, V, W

---

## Example

```
200,0,0,2,0,
100.0,200.0,300.0,0.0,180.0,0.0,
110.0,210.0,300.0,0.0,180.0,0.0
```

---

---

# 📁 Point File Generation (.pts)

The middleware generates Epson-compatible point files:

* `robot1.pts`
* `robot1_VP.pts`

---

## File Structure Example

```
Point1 {
    nNumber=0
    sLabel="P0"
    sDescription="From Vision"
    rX=100.000
    rY=200.000
    rZ=300.000
    rU=0.000
    rV=180.000
    rW=0.000
}
```

---

## Important Notes

* Uses InvariantCulture for decimal formatting
* Formats all coordinates to 3 decimal places
* Automatically increments point numbering

---

---

# 🔌 TCP Communication

## TCP Server

* Port: 410
* Runs in background worker thread

---

## Robot → Middleware Command

```
gettoolpath,{Pj1},{Pj2},{Pj3},{Pj4},{Pj5},{Pj6},{Px},{Py},{Pz},{Pu},{Pv},{Pw}

```
where {Pj1},{Pj2},{Pj3},{Pj4},{Pj5},{Pj6},{Px},{Py},{Pz},{Pu},{Pv},{Pw} is the robot current position for all the joints and axis for robot singularity checking.

Middleware response:

```
gettoolpath,1
```

---

## Middleware → Robot Move Command

```
Move,X,Y,Z,U,V,W
```

Example:

```
Move,100.000,200.000,300.000,0.000,180.000,0.000
```

---

## Robot → Middleware ACK Format

```
Ack,<id>,X,Y,Z,U,V,W
```

The middleware verifies:

* Sent coordinates match received coordinates
* Motion continues only if matched

After completion:

```
End,1
```

---

---

# 🔄 Execution Flow

## Toolpath Request Flow

1. Robot sends `gettoolpath`
2. Middleware replies `gettoolpath,1`
3. Middleware retrieves vision data
4. Points are parsed
5. `.pts` file is generated
6. RC+ variables are updated
7. Robot motion begins sequentially
8. Each move waits for ACK
9. After completion → `End,1`

---

---

# 🧪 Test Modes

## Option 1 – Real Vision Mode

Uses:

```
MechMindTcpClient
```

Connects to IP and Port defined in UI.

---

## Option 2 – Local File Mode

Uses:

```
rawData.txt
```

Located in application base directory.

Configured inside:

```
HandleGetToolPath()
```

---

---

# 🖥️ UI Components

* DataGridView → Displays parsed robot points
* TextBox → Live logging
* Buttons:

  * Load from file
  * Load from vision
* Changelog display

---

---

# ⚠️ Error Handling

The application checks for:

* Invalid raw data format
* Missing coordinate values
* Invalid Move/Ack structure
* File not found
* TCP errors

---

---

# 🔮 Future Improvements

* Add floating-point tolerance comparison
* Add ACK timeout protection
* Move hardcoded paths to configuration file
* Add file logging
* Improve reconnection logic
* Add multi-robot support
* Implement structured logging framework

---

---

# 🏭 Deployment Notes

* Ensure Port 410 is open in firewall
* Run application with RC+ access permissions
* Ensure RC+ project is not locked by another process
* Keep decimal format consistent across systems

---

---

# 👨‍💻 Development Notes

Key Classes:

* `Form1` → Main logic
* `RobotPoint` → Data model
* `TcpServer` → Robot communication
* `MechMindTcpClient` → Vision communication

Threading:

* TCP server runs in BackgroundWorker
* UI updates use Invoke for thread safety

---

---

If you want, I can now:

* Create a **more engineering-level wiki (for automation team use)**
* Create a **customer-facing documentation version**
* Or restructure this as a **factory deployment manual**
