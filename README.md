# LoRa-Based-GPS-SOS-Emergency-Communication
An ESP32-based emergency communication system that uses LoRa wireless technology and GPS to transmit real-time location coordinates from a sender to a receiver when an SOS button is pressed. Designed for emergency situations in remote areas, including hilly regions where conventional communication networks may be unreliable.
LoRa-Based GPS SOS Emergency Communication System

Overview

The LoRa-Based GPS SOS Emergency Communication System is an ESP32-powered wireless emergency communication project designed to transmit location information during emergency situations.

The system consists of two units: a Sender and a Receiver. The Sender uses a GPS module to obtain geographical coordinates and an SOS push button to initiate an emergency alert. Using LoRa wireless communication technology, the sender transmits the GPS location to the receiver without relying on conventional mobile network connectivity.

The receiver processes the incoming emergency message and displays the SOS alert along with the geographical coordinates on an OLED display.

Project Objectives

- Develop a wireless emergency communication system using LoRa technology.
- Obtain geographical coordinates using a GPS module.
- Transmit emergency location information through an SOS button.
- Display received emergency information on an OLED screen.
- Explore communication solutions for remote and hilly regions where mobile network connectivity may be limited.

Hardware Components

Component| Purpose
ESP32 DevKit V1 (2 units)| Sender and receiver controllers
SX1278 LoRa RA-02 modules (2 units)| Wireless communication
NEO-M8N GPS module| Location tracking
0.96-inch OLED displays (2 units)| Information display
SOS push button| Emergency alert activation

Software and Technologies

- Arduino IDE
- Embedded C/C++
- ESP32
- LoRa communication
- GPS positioning
- I2C OLED display

System Architecture

1. Sender Unit

- Reads geographical coordinates from the GPS module.
- Monitors the SOS push button.
- Transmits the emergency message and location through the LoRa module.
- Displays GPS and transmission status on the OLED.

2. Receiver Unit

- Receives emergency messages through the LoRa module.
- Extracts the transmitted GPS coordinates.
- Displays the SOS alert and location on the OLED.
- Shows signal information such as RSSI.

Working Principle

1. The GPS module obtains the geographical location.
2. The sender continuously monitors the SOS button.
3. When the SOS button is pressed, the sender prepares an emergency message.
4. The LoRa module wirelessly transmits the location to the receiver.
5. The receiver identifies the SOS message and displays the received coordinates.
6. If a fresh GPS fix is unavailable, the sender can use its last stored valid location, provided one has been acquired.

Repository Structure

LoRa-Based-GPS-SOS-Emergency-Communication/
│
├── Sender/
│   └── sender.ino
│
├── Receiver/
│   └── receiver.ino
│
├── Images/
│
├── README.md
└── LICENSE

Required Arduino Libraries

- LoRa by Sandeep Mistry
- TinyGPSPlus
- Adafruit GFX Library
- Adafruit SSD1306

Applications

- Emergency communication in hilly regions
- Remote-area location sharing
- Outdoor safety and trekking applications
- Communication in areas with limited cellular coverage
- Emergency alert and rescue-support systems

Future Enhancements

- GPS location visualization using digital maps
- Mobile application integration
- Two-way emergency communication
- Battery monitoring and low-power optimization
- Persistent storage of the last known GPS location

Important Note

This project is an educational prototype. LoRa communication range and GPS accuracy depend on environmental conditions, antenna configuration, regional regulations, and hardware setup. It should not be considered a replacement for certified emergency communication equipment.

Author

Shri Nishanth V

ESP32 | LoRa | GPS | Embedded Systems | IoT

---

If you find this project useful, consider giving the repository a star!