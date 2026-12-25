# Mahad Qureshi
### Mechatronics Engineering | Autonomous Robotics | Embedded Systems | CAD

I'm a first-year Mechatronics Engineering student at the University of Waterloo. I build robots, and I like working on every part of them: the mechanical design, the electronics and the code.

This year I've programmed an autonomous parking robot in C++, built an ESP32 rover, laid out a power supply PCB in Altium and modelled mechanical assemblies in SolidWorks. Next, I'm working toward robots that can sense and navigate on their own.

---

## Technical Interests

- **Autonomous Robotics:** navigation, sensor-based control, legged robots and simulation
- **Embedded Systems:** microcontroller firmware, motor control and reading sensors
- **Electronics & PCB Design:** power supplies, schematics and board layout
- **Mechanical Design:** mechanisms, moving assemblies and 3D-printed parts
- **Software & Data:** APIs, databases and automated testing

## Technical Skills

| Category | Technologies & Tools |
|---|---|
| Programming | C++, Python, SQL (SQLite) |
| Software Tools | Flask, REST APIs, Git/GitHub, VS Code, PlatformIO, Virtual Environments |
| Embedded & Robotics | ESP32, Arduino, VEX IQ, PWM Motor Control, Bluetooth Controllers, Gyro, Optical and Distance Sensors |
| Electronics & PCB | Altium Designer, Schematic Design, PCB Layout & Routing, DC-DC Converters, Component Selection, Soldering |
| CAD & Mechanical | SolidWorks (Parts, Assemblies, Mates), AutoCAD, 3D Printing |

---

## Featured Projects

### 1. Autonomous Robotic Systems
**RC Car – Wireless Control System (In Progress)**
- Developing an ESP32-based wireless vehicle control system.
- Implemented Bluetooth controller communication.
- Developed motor control and differential steering functionality
- Successfully completed and tested a first prototype, working towards 3D printing chassis and autonomous control

[View Project](https://github.com/Mahad-Q/rc-car)

**VEX Parking Garage Robot (94% final grade)**
- Built an autonomous VEX IQ robot in C++ that parks toy cars in a 3D-printed 15-slot garage and retrieves them, as part of a team of four
- Wrote the navigation code using a gyro for turns and an optical sensor to find coloured floor markers
- Programmed the main parking and retrieval sequence and the car size menu
- Assembled the robot, including a 3D-printed rack and pinion lift

<img width="400" alt="VEX parking garage robot carrying a toy truck on its lift" src="images/vex-parking-garage.jpg" />

[View Project](https://github.com/Mahad-Q/vex-parking-garage)

### 2. Data Analytics & API Integration

**Canadian Exchange Rate API**
- Built a REST API that pulls 960+ days of USD/CAD exchange rate data from the Bank of Canada’s public API, cleans it, and stores it in SQLite
- Implemented endpoints for latest rate, date-range queries, and summary statistics (average, min, max, percent change) with input validation and 400/404 error handling
- Wrote automated tests covering data cleaning, endpoints, and error cases

[View Project](https://github.com/Mahad-Q/cad-fx-api)

### 3. Hardware & Electronics

**PCB Design - UW Midnight Sun Hardware Member**
- Designed a DC-DC buck converter that steps 10–15 V down to 5 V at 1 A
- Selected the converter IC, inductor, capacitors and resistors on DigiKey using their datasheets
- Drew the schematic and routed a two-layer PCB in Altium Designer, finishing with zero design rule errors

<img width="1456" height="692" alt="3D view of the buck converter PCB" src="https://github.com/user-attachments/assets/fa17be8e-6513-48ec-bd6a-f2568bde46e8" />

<img width="1563" height="552" alt="Buck converter PCB layout in Altium" src="https://github.com/user-attachments/assets/86c7757a-2177-4eb0-a012-852f4837dccf" />

<img width="1077" height="517" alt="Buck converter schematic" src="https://github.com/user-attachments/assets/da8f222f-2978-4567-b8a4-149621158a0a" />

### 4. CAD & Mechanical Design

**Mechanical Can Crusher (SolidWorks)**
- Modelled a lever-driven can crusher from my own concept sketch: frame, crushing block, levers, links and pins
- Mated the assembly so it moves: pulling the levers down slides the block along slots in the frame to crush the can
- Used a slot mate and a limit distance mate to keep the block within its real range of travel

| Before | After |
|:---:|:---:|
| <img width="400" alt="Can crusher with levers up and a full-height can inside the see-through frame" src="images/cad/can-crusher-open.png" /> | <img width="400" alt="Can crusher with levers pulled down and the can crushed" src="images/cad/can-crusher-crushed.png" /> |

**Keychain Assembly (SolidWorks)**
- Modelled the plates, spacer and keyring connector in 3003 aluminum, then assembled them with a spur gear, keyring and M4 countersunk screws
- Designed a basketball charm as a custom accessory

| CAD model | Physical part |
|:---:|:---:|
| <img width="400" alt="SolidWorks model of the keychain with a purple gear and basketball charm" src="images/cad/keychain-render.png" /> | <img width="400" alt="Physical aluminum keychain with a purple gear" src="images/cad/keychain-photo.jpg" /> |

[View All CAD Designs](cad/README.md)

---


## Currently Learning

- ROS 2, Gazebo and URDF modelling, for a six-legged robot I'm starting in simulation
- Linux
- Servo steering and 3D-printed chassis design for my RC car
- Data structures and algorithms
- Machine learning basics

---

## Connect With Me

- **GitHub:** [github.com/Mahad-Q](https://github.com/Mahad-Q)
- **LinkedIn:** [linkedin.com/in/mahad-qureshi-580981290](https://www.linkedin.com/in/mahad-qureshi-580981290/)
- **Email:** [m48qures@uwaterloo.ca](mailto:m48qures@uwaterloo.ca)

