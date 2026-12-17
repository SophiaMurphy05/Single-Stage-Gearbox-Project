# Gearbox Design Project - December 2026
### Mechanical Engineering | Machine Design | Wentworth Institute of Technology
![Final Gearbox Assembly](Final%20Design.jpg)

## Project Overview

This project involved the design and engineering analysis of a mechanical gearbox as part of a team based Machine Design course at Wentworth Institute of Technology.

The objective was to design a single stage spur gearbox intended for use in small agricultural equipment, capable of transmitting power between two shafts while meeting specified speed, torque, loading, and mechanical design requirements. The project included gear design, shaft sizing, fatigue analysis, mechanical key design, bearing selection, and 3D CAD modeling. Engineering calculations were used throughout the design process to evaluate component performance, reliability, and factors of safety.

Read the full technical report here:
![Technical Report](MECH3000%20Gear%20Box%20Final%20Report.pdf)

View the gearbox excel analysis program used for calculations: 
[Excel Calculation Program](Gear_Analysis_Program_DOME_3hp%20FINAL.xlsx)

---

## Technical Skills & Engineering Competencies
- Mechanical Design
- SolidWorks CAD modeling
- SolidWorks finite element analysis (FEA)
- Fatigue and Static Failure Analysis
- Technical Drawings
- Fatigue and stress analysis
- Engineering Calculations
- Microsoft Excel
- Mechanical component selection
- Technical Documentation
- Collaborative Engineering Design

## Project Team

Team-based mechanical engineering design project completed at Wentworth Institute of Technology.

## Design Specifications

| Parameter | Specification |
|:---|:---|
| Input Power | 3 HP |
| Design Power | 4.5 HP |
| Overload Factor | 1.5 |
| Input Speed | 1000 RPM |
| Output Speed | 666.67 RPM |
| Gear Ratio | 1.5:1 |
| Pinion Teeth | 24 |
| Gear Teeth | 36 |
| Required Bearing Life| 4000 hours |
| Pressure Angle | 20° |
| Gear Material | S45C Steel |
| Shaft Material | AISI 1020 Cold Rolled Steel |
| Overall Reliability | 90% |

---

## CAD Design & Assembly

SolidWorks was used to model the gearbox components and develop the final assembly. Individual components were designed and assembled to evaluate fit, alignment, and overall mechanical configuration.

![Final Assembly Drawing](CAD%20Design/CAD%20Drawings/Gear%20Asemmbly%20CAD%20drawing.jpg)

<details>
<summary><strong>View Additional CAD Models</strong></summary>

### Enclosure Components
![Enclosure Components](CAD%20Design/CAD%20Drawings/Enclosure%20Cover%20CAD%20drawing.jpg)
![Enclosure Components](CAD%20Design/CAD%20Drawings/Enclosure%20Base%20CAD%20drawing.jpg)

### Input Shaft
![Input Shaft](CAD%20Design/CAD%20Drawings/Input%20Shaft%20CAD%20drawing.jpg)

### Output Shaft
![Output Shaft](CAD%20Design/CAD%20Drawings/output%20Shaft%20CAD%20drawing.jpg)

</details>

---

## Design and Analysis

The gearbox design was developed through a combination of theoretical calculations in Excel and finite element analysis (FEA) in SolidWorks. To establish the components dimensions, calculations were performed to evaluate loading conditions, stresses, and operating life. 

### Overall Loading Analysis
| Parameter | Input Shaft | Output Shaft |
|:---|---:|---:|
| Mean Design Torque (N·mm) | 32043.40 | 48065.10 |
| Alternating Torque (N·mm) | 1602.17 | 2403.26 |
| Maximum Torque (N·mm) | 33645.57 | 50468.36 |
| Tangential Gear Force (N) | 890.09 | 890.09 |
| Radial Separation Force (N) | 323.97 | 323.97 |
| Resultant Gear Force (N) | 947.22 | 947.22 |
| Maximum Bending Moment (N·mm) | 16872.34 | 16872.34 |

<details>
<summary><strong> Additional Design and Analysis</strong></summary>

---

<details>
<summary><strong> Gear Design</strong></summary>
 
## Gear Design

 ### Gear Specifications
 | Parameter | Input Pinion | Output Gear |
|:---|---:|---:|
| Manufacturer | MISUMI | MISUMI |
| Number of Teeth | 24 | 36 |
| Module (mm) | 3 | 3 |
| Diametral Pitch (teeth/mm) | 0.333 | 0.333 |
| Pitch Diameter (mm) | 72 | 108 |
| Outside Diameter (mm) | 78 | 114 |
| Face Width (mm) | 30 | 30 |
| Center Distance (mm) | 90 | 90 |
| Material | S45C Steel | S45C Steel |

### Gear Tooth Stress Analysis
| Parameter | Input Pinion | Output Gear |
|:---|---:|---:|
| Bending Geometry Factor, J | 0.350 | 0.380 |
| Calculated Tooth Bending Stress (MPa) | 42.20 | 38.98 |
| AGMA Bending Stress Number (MPa) | 151.7 | 151.7 |
| Calculated Contact Stress (MPa) | 482.5 | 483.2 |
| AGMA Contact Stress Number (MPa) | 1172.1 | 1172.1 |
| Bending Factor of Safety | 3.82 | 4.19 |
| Contact Factor of Safety | 2.66 | 2.68 |

</details>

---

<details>
<summary><strong> Mechanical Key Design </strong></summary>
 
## Mechanical Key Design

### Mechanical Key Design Results
| Parameter | Input Gear | Output Gear | Input Coupling | Output Coupling |
|:---|---:|---:|---:|---:|
| Shaft Diameter (mm) | 25 | 25 | 22 | 22 |
| Key Width (mm) | 8 | 8 | 6 | 6 |
| Key Height (mm) | 7 | 7 | 6 | 6 |
| Keyseat Depth (mm) | 4 | 4 | 3.5 | 3.5 |
| Minimum Length for Shear (mm) | 3.1 | 4.7 | 4.7 | 7.1 |
| Minimum Length for Crushing (mm) | 4.1 | 6.2 | 5.5 | 8.2 |
| Selected Key Length (mm) | 40 | 40 | 32 | 45 |

</details>

---

<details>
<summary><strong> Shaft Design and Analysis </strong></summary>
 
## Shaft Design and Analysis

### Static Yield Analysis
| Parameter | Input Shaft | Output Shaft |
|:---|---:|---:|
| Minimum Required Diameter (mm) | 12.04 | 13.44 |
| Static Factor of Safety at Gear Keyway | 17.90 | 12.87 |
| Static Factor of Safety at Shoulder | 19.95 | 13.72 |
| Static Factor of Safety at Coupling Keyway | 14.10 | 9.40 |
| Minimum Static Factor of Safety | 14.10 | 9.40 |

### Fatigue Failure Analysis
| Parameter | Input Shaft | Output Shaft |
|:---|---:|---:|
| Unmodified Endurance Limit, S'e (MPa) | 234.4 | 234.4 |
| Surface Factor, ka | 0.801 | 0.801 |
| Size Factor, kb | 0.908 | 0.902 |
| Load Factor, kc | 1.00 | 1.00 |
| Temperature Factor, kd | 1.00 | 1.00 |
| Reliability Factor, ke | 0.814 | 0.814 |
| Modified Endurance Limit, Se (MPa) | 138.8 | 137.8 |
| Minimum Required Diameter (mm) | 18.67 | 19.98 |
| Fatigue Factor of Safety at Gear Keyway | 5.89 | 4.85 |
| Fatigue Factor of Safety at Shoulder | 11.26 | 9.87 |
| Fatigue Factor of Safety at Coupling Keyway | 6.51 | 4.43 |
| Minimum Factor of Safety | 5.89 | 4.43 |

### Shaft Stress Concentration Factors
| Parameter | Gear Keyway | Shoulder | Coupling Keyway |
|:---|---:|---:|---:|
| Shaft Diameter (mm) | 25 | 25 | 22 |
| Notch Radius (mm) | 0.381 | 1.00 | 0.381 |
| Theoretical Bending Factor | 2.14 | 1.90 | 1.00 |
| Theoretical Torsional Factor | 3.00 | 1.50 | 3.00 |
| Fatigue Bending Factor | 1.633 | 1.602 | 1.000 |
| Fatigue Torsional Factor | 2.251 | 1.365 | 2.251 |

### Lateral Deflection Analysis
| Parameter | Input Shaft | Output Shaft |
|:---|---:|---:|
| Applied Resultant Force (N) | 324 | 324 |
| Maximum Positive X Displacement (mm) | 0.002367 | 0.002395 |

### Natural Frequency and Critical Speed Analysis
| Parameter | Input Shaft | Output Shaft |
|:---|---:|---:|
| Operating Speed (rpm) | 1000 | 666.67 |
| First Bending Natural Frequency (Hz) | 4506.2 | 2392 |
| Estimated Critical Speed (rpm) | 270372 | 143520 |
| Operating Speed / Critical Speed (%) | 0.370 | 0.465 |

---

<details>
<summary><strong> SolidWorks FEA Analysis </strong></summary>

### Input Shaft Mesh Analysis
![Input Shaft](Shaft%20FEA/Input%20Shaft%20Mesh.jpg)

### Output Shaft Mesh Analysis
![Output Shaft](Shaft%20FEA/Output%20Shaft%20Mesh.jpg)

### Input Shaft Von Misses
![Input Shaft Von Misses](Shaft%20FEA/input%20von%20misses.jpg)

### Output Shaft Von Misses
![Output Shaft Von Misses](Shaft%20FEA/output%20von%20misses.jpg)

### Input Shaft Factor of Saftey
![Input FOS](Shaft%20FEA/input%20FOS.jpg)

### Output Shaft Factor of Saftey
![output FOS](Shaft%20FEA/Output%20FOS.jpg)

### Input Shaft Lateral Deflection
![input d](Shaft%20FEA/input%20deflection.jpg)

### Output Shaft Lateral Deflection
![input d](Shaft%20FEA/output%20deflection.jpg)

### Input Shaft First Bending Mode
![input bending](Shaft%20FEA/input%20bending.jpg)

### Output Shaft First Bending Mode
![output bending](Shaft%20FEA/ouput%20bending.jpg)
</details>

--- 

</details>

--- 

<details>
<summary><strong> Bearing Design </strong></summary>

## Bearing Design

### Bearing Analysis Results 
| Parameter | Input Shaft | Output Shaft |
|:---|---:|---:|
| Maximum Bearing Reaction (N) | 592.01 | 592.01 |
| Required Dynamic Load Rating (N) | 7560.06 | 6604.33 |
| Catalog Dynamic Load Rating, NSK Cr (N) | 15400 | 15400 |

</details>

---

<details>
<summary><strong> Bolt Requirements and Analysis </strong></summary>
 
## Bolt Requirements and Analysis

### Bolt Requirements and Analysis
| Parameter | Split Line Bolts | Bearing Cover Screws | Mounting Bolts |
|:---|:---:|:---:|:---:|
| Fastener (Class 8.8) | M8 x 90 + washer | M6 x 16 | M8 x 35 + nut + 2 washers |
| Quantity | 6 | 16 | 4 |
| Tightening Torque (N·m) | 25.5 | 10.5 | 25.5 |
| External Load per Bolt (N) | 278 | 15 | 32 |
| Load Factor of Safety | 126 | 537 | 578 |
| Joint Separation Factor of Safety | 67 | 932 | 688 |
| Fatigue Factor of Safety | 88 | 376 | 404 |
| Result | OK | OK | OK |

 </details>

 ---

<details>
<summary><strong> Component Interface Analysis </strong></summary>
 
 ## Component Interface Analysis

 ### Dimensional Tolerances and Fits
 | Feature | Dimension / Tolerance | Purpose |
|:---|:---|:---|
| Center Distance Between Shafts | 90 (+0.035/-0.00) mm | Gears mesh correctly without binding |
| Shaft to Bearing | LN-2 fit | Required by the project; the bearing does not spin on the shaft |
| Bearing Internal Clearance | C3 clearance (NSK 6205C3) | Satisfies the LN-2 fit |
| Bearing to Housing | Clearance fit | Easy assembly and maintenance |
| Gear to Shaft | Close fit plus a key | The key transmits the torque |

### Manufacturer Part Number
| Parameter | Manufacturer / Supplier | Part Number | Quantity |
|:---|:---|:---|---:|
| Input Pinion (24 teeth) | MISUMI | SSG3-24J25 | 1 |
| Output Gear (36 teeth) | MISUMI | SSG3-36J25 | 1 |
| Deep-Groove Ball Bearing | NSK | 6205C3 | 4 |

 </details>
 

 --- 
 
</details>

---

## Project Summary
The final single stage gearbox was designed to transmit 3 HP at an input speed of 1000 RPM, providing a 1.5:1 speed reduction. The design incorporated AGMA gear analysis, shaft sizing, fatigue and static failure analysis, mechanical key design, bearing selection, and finite element analysis (FEA).

The analysis confirmed that the selected gears, shafts, keys, and bearings met the required design factors of safety and operating conditions. FEA results demonstrated minimal shaft displacement under applied loading, while critical speed calculations indicated a low risk of rotational resonance. The output shaft experienced higher stresses due to increased transmitted torque, making it the more critical shaft in the design.

Overall, the project combined theoretical calculations, CAD modeling, and simulation to develop a mechanically sound and manufacturable gearbox for small agricultural machinery. The final design prioritized component reliability, compatibility, and ease of maintenance.

---

## Reflection
This project strengthened my understanding of mechanical design by allowing me to apply engineering concepts to a complete gearbox design. I strengthened my experience with SolidWorks, engineering calculations, and FEA while learning how individual component decisions affect overall system performance. Working through design iterations also improved my problem-solving, attention to detail, and ability to collaborate on a complex engineering project.



