# 🔬 Hardware-Triggered Multi-Factor Security System (Semester 3 Bus Project)

This repository contains the full stack of a prototype security system designed to enforce physical presence and detect unauthorized tampering, demonstrating expertise in low-level system programming (Rust), desktop application development (JavaFX), and hardware integration (FPGA/Serial).

## 1. System Architecture Overview

The system operates across three distinct layers to ensure layered security and physical presence enforcement:

1.  **Hardware Layer (FPGA):** Collects real-time environmental data.
2.  **Client Application (IllumiAuth):** Enforces user authentication based on hardware data.
3.  **Host Monitoring (Tamper-Detection Module):** Provides low-level, continuous system integrity checks.



## 2. 💡 IllumiAuth - Hardware-Enforced MFA Java Desktop App (Client/Application Layer)

IllumiAuth is the **Java client** that enforces the physical presence requirement for authentication.

* **Function:** Receives ambient light sensor data over a serial port from the FPGA. It only enables the password field for login when the detected light level matches a pre-set threshold, requiring **physical presence** to log in.
* **Tech Stack:**
    * **GUI:** **JavaFX**
    * **Serial Comms:** **JSerialComm** for real-time data acquisition.
    * **Data Handling:** **JSON parsing** of structured data from the hardware.
    * **Aesthetic:** Matrix-style digital rain (cyberpunk theme).
* **Location:** `app1/javafx_lumi.zip` & `app1/readme.md`

## 3. 🛡️ Tamper-Detection Module (System Integrity Layer)

This module is a low-level, defensive application built to monitor system state and detect unauthorized physical access or specific environmental triggers.

* **Function:** A proof-of-concept for continuous, low-level **system memory monitoring** and state assertion.
* **Security Focus:** Designed purely for **defensive research** to understand and mitigate memory-based attacks and explore the security implications of physical-access triggers for anti-tamper mechanisms.
* **Tech Stack:** Developed in **Rust**, leveraging its speed and control over memory management for high-efficiency security checks.
* **Location:** `app2/readme.txt`

## 4. ⚙️ Hardware/FPGA Details (Architecture Layer)

The physical core of the system is based on an FPGA, which interfaces with environmental sensors to provide the unforgeable hardware factor.

* **Component:** **Field-Programmable Gate Array (FPGA)**
* **Purpose:** The FPGA runs the core logic for sampling environmental data (e.g., light levels) and serializing that data for transmission to the host application (IllumiAuth).
* **Deliverables:** The architecture directory contains the necessary files to implement the logic on the hardware.
* **Location:** `architecture/bas_1_wrapper.bit`, `architecture/bas_1_wrapper_bd.bmm`, `architecture/project.zip`
