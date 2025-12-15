# ✨ IllumiAuth - Hardware-Enforced MFA Java Desktop App

IllumiAuth is the **Java client** for a cutting-edge **hardware-enforced Multi-Factor Authentication (MFA) prototype**.

This desktop application receives ambient light sensor data over a serial port from an FPGA. It only enables the password field for login when the detected light level matches a pre-set threshold, effectively requiring **physical presence** to complete the authentication process.

## 🛠️ Key Technical Features

* **GUI:** Built using **JavaFX** for a responsive, modern desktop experience.
* **Real-time Serial Monitoring:** Utilizes the **JSerialComm** library for continuous data acquisition from the hardware.
* **Data Handling:** Implements **JSON parsing** to interpret incoming structured light sensor data from the FPGA.
* **Dynamic Security Logic:** Features dynamic enabling/disabling of the password field based on the light intensity threshold.
* **Aesthetic:** Includes a **Matrix-style digital rain** animation background, giving the app a distinct cyberpunk aesthetic.

## 📦 Ready-to-Run Project

The attached `IllumiAuth.zip` file contains the complete, ready-to-run project for immediate testing:

* Full Source Code
* Compiled Executable **JAR** (Run with: `java -jar IllumiAuth.jar`)
* All Required Libraries

## 💡 Testing Instructions

To test the application's core functionality without the physical hardware:

1.  Run the application.
2.  Select your desired serial port.
3.  Use a serial terminal or emulator to send a sample JSON string representing the light level. The data must be in the following format:
    > `{"light_level": 800}\r\n`

***
*This project was developed as part of the Semester 3 Bus Project at Humber Polytechnic (FAST).*
