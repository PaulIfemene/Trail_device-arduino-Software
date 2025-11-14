# Trail: Biometric Attendance System

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Arduino](https://img.shields.io/badge/Arduino-Compatible-blue.svg)](https://www.arduino.cc/)
[![ESP32](https://img.shields.io/badge/Platform-ESP32-green.svg)](https://www.espressif.com/en/products/socs/esp32)

## Overview

**Trail** is a biometric fingerprint-based attendance system designed specifically for students in the Department of Computing and Technology. The system provides a secure, efficient, and automated way to track student attendance using fingerprint authentication.

This repository contains the Arduino software (`.ino` files) that powers the Trail device across various hardware versions and feature implementations.

## 🔧 Hardware Components

The Trail device is built using the following components:

| Component | Description | Purpose |
|-----------|-------------|---------|
| **ESP32** | Main microcontroller | Processes fingerprint data and manages system operations |
| **Fingerprint Sensor** | Biometric scanner module | Captures and verifies student fingerprints |
| **Red LED** | Status indicator | Shows error states or failed authentication |
| **Green LED** | Status indicator | Shows successful authentication |
| **Passive Buzzer** | Audio feedback device | Provides audible confirmation of actions |
| **microSD Card Module** | External storage | Stores attendance records and system logs |

## 📁 Repository Structure

This repository contains multiple `.ino` files representing different versions and configurations of the Trail device software:

```
Trail_device-arduino-Software/
│
├── README.md                    # This file
└── [Various .ino files]         # Different software versions for the Trail device
```

Each `.ino` file represents a specific version or feature implementation of the Trail system. The files may differ in:
- Feature sets (basic vs. advanced)
- Hardware configurations
- Data storage methods
- Network connectivity options
- User interface implementations

## 🎯 Features

- **Fingerprint Authentication**: Secure student identification using biometric data
- **Visual Feedback**: LED indicators for quick status recognition
  - Green LED: Successful attendance recording
  - Red LED: Authentication failure or error
- **Audio Feedback**: Buzzer sounds for user confirmation
- **Data Logging**: Attendance records stored on microSD card
- **Reliable Performance**: ESP32-based processing for fast and accurate operations

## 📋 Prerequisites

### Hardware Requirements
- ESP32 Development Board
- Fingerprint Sensor Module (e.g., R307, AS608, or compatible)
- Red LED (with appropriate resistor)
- Green LED (with appropriate resistor)
- Passive Buzzer
- microSD Card Module
- microSD Card (formatted as FAT32)
- Connecting wires and breadboard (for prototyping)
- USB cable for programming

### Software Requirements
- [Arduino IDE](https://www.arduino.cc/en/software) (version 1.8.x or higher) or [PlatformIO](https://platformio.org/)
- ESP32 Board Support Package
- Required Arduino Libraries:
  - Adafruit Fingerprint Sensor Library (or compatible)
  - SD Library (for microSD card operations)
  - SPI Library (for SD card communication)

## 🚀 Installation & Setup

### 1. Install Arduino IDE
Download and install the Arduino IDE from the [official website](https://www.arduino.cc/en/software).

### 2. Install ESP32 Board Support
1. Open Arduino IDE
2. Go to **File** → **Preferences**
3. Add the following URL to "Additional Board Manager URLs":
   ```
   https://dl.espressif.com/dl/package_esp32_index.json
   ```
4. Go to **Tools** → **Board** → **Boards Manager**
5. Search for "ESP32" and install "esp32 by Espressif Systems"

### 3. Install Required Libraries
1. Go to **Sketch** → **Include Library** → **Manage Libraries**
2. Search and install:
   - "Adafruit Fingerprint Sensor Library"
   - Any other dependencies specified in the `.ino` file you're using

### 4. Hardware Connections
Connect the components to the ESP32 according to the pin configuration in your selected `.ino` file. Typical connections:

| Component | ESP32 Pin | Notes |
|-----------|-----------|-------|
| Fingerprint TX | RX Pin | Check .ino file for specific pin |
| Fingerprint RX | TX Pin | Check .ino file for specific pin |
| Red LED | GPIO Pin | Use current-limiting resistor |
| Green LED | GPIO Pin | Use current-limiting resistor |
| Buzzer | GPIO Pin | Passive buzzer |
| SD Card CS | GPIO Pin | SPI communication |
| SD Card MOSI | GPIO 23 | Standard SPI pin |
| SD Card MISO | GPIO 19 | Standard SPI pin |
| SD Card SCK | GPIO 18 | Standard SPI pin |

**Note**: Always refer to the specific `.ino` file for exact pin configurations as they may vary between versions.

### 5. Upload the Code
1. Open the desired `.ino` file in Arduino IDE
2. Select your ESP32 board: **Tools** → **Board** → **ESP32 Dev Module** (or your specific board)
3. Select the correct COM port: **Tools** → **Port**
4. Click the **Upload** button

## 💻 Usage

### First-Time Setup
1. **Enroll Fingerprints**: 
   - Power on the device
   - Follow the enrollment procedure defined in your software version
   - Each student's fingerprint will be assigned a unique ID
   
2. **Prepare SD Card**:
   - Format a microSD card as FAT32
   - Insert it into the SD card module
   - The system will create necessary files for logging

### Daily Operation
1. **Student Check-In**:
   - Student places their finger on the sensor
   - Green LED lights up and buzzer sounds if authentication succeeds
   - Red LED lights up if authentication fails
   - Attendance is automatically logged to the SD card

2. **Retrieving Attendance Data**:
   - Remove the microSD card from the device
   - Insert into a computer
   - Access the attendance log files (format depends on software version)

## 🔍 Troubleshooting

### Common Issues

**Fingerprint not recognized:**
- Ensure finger is clean and dry
- Try re-enrolling the fingerprint
- Check sensor connections

**SD Card not detected:**
- Verify card is formatted as FAT32
- Check all SPI connections
- Ensure SD card module is powered correctly

**LEDs not working:**
- Verify GPIO pin connections
- Check LED polarity
- Ensure current-limiting resistors are in place

**Device not responding:**
- Check power supply (ESP32 requires stable 5V/3.3V)
- Verify USB connection
- Try re-uploading the code

## 🤝 Contributing

Contributions to improve the Trail attendance system are welcome! If you have suggestions, bug fixes, or new features:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -m 'Add YourFeature'`)
4. Push to the branch (`git push origin feature/YourFeature`)
5. Open a Pull Request

## 📝 Version History

Different versions of the software are maintained as separate `.ino` files in this repository. Each version may include:
- Bug fixes
- Performance improvements
- New features
- Different hardware configurations
- Enhanced security measures

Refer to individual file headers for specific version information and changes.

## 📧 Contact & Support

For questions, issues, or support related to the Trail attendance system:
- Open an issue in this repository
- Contact the Department of Computing and Technology

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## ⚠️ Important Notes

- **Data Privacy**: Ensure compliance with local data protection regulations when storing biometric data
- **Security**: Keep fingerprint data secure and limit access to authorized personnel only
- **Backup**: Regularly backup attendance data from the SD card
- **Maintenance**: Clean the fingerprint sensor regularly for optimal performance

---

**Built with ❤️ for the Department of Computing and Technology**
