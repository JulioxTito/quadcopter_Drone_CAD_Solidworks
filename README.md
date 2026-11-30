# Quadcopter Drone — Full Mechanical CAD Assembly (SOLIDWORKS)

<p align="left">
  <img src="https://img.shields.io/badge/CAD-SOLIDWORKS-e31837?style=for-the-badge&logo=dassaultsystemes&logoColor=white" alt="SOLIDWORKS">
  <img src="https://img.shields.io/badge/Assembly-82%20Total%20Instances-blue?style=for-the-badge" alt="82 Instances">
  <img src="https://img.shields.io/badge/Custom%20Parts-19%20Unique%20SLDPRT-green?style=for-the-badge" alt="19 Custom Parts">
  <img src="https://img.shields.io/badge/Deliverables-SLDASM%20%7C%20SLDDRW%20%7C%20STL%20%7C%20BOM-purple?style=for-the-badge" alt="Deliverables">
</p>

A complete, bottom-up 3D quadcopter drone mechanical assembly designed, modeled, and documented from the ground up in **Dassault Systèmes SOLIDWORKS**. Every structural frame plate, truss arm, brushless motor, propeller, ESC housing, power distribution board, wire harness, and fastener was individually modeled across **19 custom `.SLDPRT` files** and mated into an **82-instance full assembly** (`Final Project Drone.SLDASM`).

---

## Visual Showcase

### Full Assembled Isometric View
<p align="center">
  <img src="media/Drone_Full_Assembly_Isometric_View.png" alt="Quadcopter Fully Assembled Isometric View" width="85%">
</p>

### Custom Component 3D Gallery
Individually modeled SOLIDWORKS parts across airframe, propulsion, avionics, and 3D-swept wiring:
<p align="center">
  <img src="media/Drone_Components_Showcase.png" alt="Custom SolidWorks Component Gallery" width="95%">
</p>

### Exploded Assembly & Kinematics Animation
<p align="center">
  <img src="media/SolidWorks_Drone_Assembly_Animation.gif" alt="Quadcopter Exploded View Animation" width="85%">
</p>

### ANSI Size-B Engineering Drawing & BOM
Full multi-view orthographic, isometric, and exploded assembly drawing (`1:5` scale) with complete Bill of Materials:
<p align="center">
  <img src="media/Drone_Engineering_Drawing_BOM.png" alt="Quadcopter Engineering Drawing and BOM" width="90%">
</p>

* 📄 **[Download iPad Interview Portfolio Showcase (PDF)](media/Quadcopter_Drone_Portfolio_Showcase.pdf)** *(6-page visual presentation packet)*
* 📄 **[Download Full Vector Engineering Drawing (PDF)](media/Quadcopter_Assembly_Drawing.PDF)**
* 🧊 **[View Interactive 3D Assembly Mesh (`Final Project Drone.STL`)](Final%20Project%20Drone.STL)** *(Renders directly in GitHub's 3D viewer)*

---

## Complete Bill of Materials (BOM) — 19 Custom Parts (82 Instances)

Every component in the assembly was modeled in SOLIDWORKS and constrained using concentric, coincident, distance, and symmetry mates:

| Item | Part File | Qty | Subsystem | Modeling & Design Highlights |
| :---: | :--- | :---: | :--- | :--- |
| **1** | [`Spider Base.SLDPRT`](cad/Spider%20Base.SLDPRT) | 1 | Airframe | Lower structural chassis plate with weight-relief cutouts, arm mounting flanges, and FC standoff holes |
| **2** | [`Spider Arm.SLDPRT`](cad/Spider%20Arm.SLDPRT) | 4 | Airframe | Lightweight webbed triangular truss arms engineered for high torsional stiffness and motor mounting |
| **3** | [`Spider Top.SLDPRT`](cad/Spider%20Top.SLDPRT) | 1 | Airframe | Upper chassis deck providing structural bridging, battery mounting surface, and internal bay protection |
| **4** | [`Piller.SLDPRT`](cad/Piller.SLDPRT) | 4 | Airframe | Vertical chassis standoffs separating the lower and upper decks to create the avionics bay |
| **5** | [`Spacer.SLDPRT`](cad/Spacer.SLDPRT) | 4 | Airframe | Precision mounting spacers for board stack clearance |
| **6** | [`Motor.SLDPRT`](cad/Motor.SLDPRT) | 4 | Propulsion | Detailed brushless DC outrunner motor featuring stator bell, cooling vents, internal copper windings, and shaft |
| **7** | [`Fan.SLDPRT`](cad/Fan.SLDPRT) | 4 | Propulsion | Lofted dual-blade aerodynamic propeller with contoured airfoil pitch |
| **8** | [`Spinner.SLDPRT`](cad/Spinner.SLDPRT) | 4 | Propulsion | Threaded prop adapter collet and aerodynamic nose cone |
| **9** | [`Distribution board.SLDPRT`](cad/Distribution%20board.SLDPRT) | 2 | Avionics & Power | Internal power distribution and flight controller PCB stack models |
| **10** | [`Electrical Units.SLDPRT`](cad/Electrical%20Units.SLDPRT) | 1 | Avionics & Power | Central avionics / flight controller module with pin headers and SMD components |
| **11** | [`Electrical Unit 2.SLDPRT`](cad/Electrical%20Unit%202.SLDPRT) | 3 | Avionics & Power | Arm/bay-mounted Electronic Speed Controller (ESC) modules |
| **12** | [`Electrical Connector.SLDPRT`](cad/Electrical%20Connector.SLDPRT) | 4 | Avionics & Power | Multi-pin wire-to-board power and signal connectors |
| **13** | [`Battery.SLDPRT`](cad/Battery.SLDPRT) | 1 | Avionics & Power | Top-mounted LiPo battery pack positioned at the center of gravity (CG) |
| **14** | [`Battery Wire.SLDPRT`](cad/Battery%20Wire.SLDPRT) | 1 | Wiring | 3D swept power harness routing from battery pack to distribution bay |
| **15** | [`Wires.SLDPRT`](cad/Wires.SLDPRT) | 4 | Wiring | 3D swept motor-to-ESC phase leads routed cleanly along the underside of each truss arm |
| **16** | [`Screw.SLDPRT`](cad/Screw.SLDPRT) | 4 | Hardware | Custom-modeled chassis mounting screws |
| **17** | [`Screw 2.SLDPRT`](cad/Screw%202.SLDPRT) | 8 | Hardware | Custom-modeled frame assembly fasteners |
| **18** | [`Screw  3.SLDPRT`](cad/Screw%20%203.SLDPRT) | 12 | Hardware | Custom-modeled arm and motor retention screws |
| **19** | [`Hex Nut.SLDPRT`](cad/Hex%20Nut.SLDPRT) | 16 | Hardware | Custom-modeled hex nuts for prop shafts and frame joints |

---

## Subsystem Breakdown

* **Structural Airframe (`Spider Base`, `Spider Top`, `Spider Arm`, `Piller`):**
  * Two-tier sandwich chassis enclosing the avionics stack and power distribution boards.
  * Four triangular-truss motor arms designed to maximize stiffness-to-weight ratio while providing under-arm clearance for motor wiring.
* **Propulsion & Actuation (`Motor`, `Fan`, `Spinner`):**
  * 4× brushless outrunner motors with modeled stator bells, copper coil windings, and collet prop adapters (`Spinner`) securing lofted 2-blade propellers (`Fan`).
* **Avionics, Power & 3D Routing (`Distribution board`, `Electrical Units`, `Battery`, `Wires`):**
  * Top-mounted LiPo battery aligned over the geometric center of gravity.
  * 3D spline-swept wire harnesses connecting ESCs to motors and battery to the central power distribution stack.

---

## Repository Structure

```text
quadcopter_Drone_CAD_Solidworks/
├── cad/                                      # Native SOLIDWORKS source files
│   ├── Final Project Drone.SLDASM            # Master 82-instance top-level assembly
│   ├── Drawing.SLDDRW                        # ANSI Size-B engineering drawing & BOM
│   └── *.SLDPRT                              # All 19 custom-modeled part files
├── media/
│   ├── Drone_Full_Assembly_Isometric_View.png
│   ├── SolidWorks_Drone_Assembly_Animation.gif
│   ├── Drone_Engineering_Drawing_BOM.png
│   └── Quadcopter_Assembly_Drawing.PDF
├── Final Project Drone.STL                   # Interactive 3D mesh export
└── README.md
```

---

## Author

**Julio Tito**  
*Electrical & Computer Engineering | Rutgers University*  
* **GitHub:** [github.com/JulioxTito](https://github.com/JulioxTito)  
* **LinkedIn:** [linkedin.com/in/juliotito](http://www.linkedin.com/in/juliotito)
