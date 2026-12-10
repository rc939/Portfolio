# Portfolio

## Fluid-Mechanical Dissection

### Project Video
[Watch our vacuum pump explanation](https://youtu.be/VFLgb_qj3Gg)

### Dissection Materials
[Watch us take apart the Rotary Pump!](https://drive.google.com/drive/home?dmr=1&ec=wgc-drive-hero-goto)

### Team and Project Overview
I worked alongside Anya Besana, Azra Ozgen, Alex Rokkos, and Jenny Wu. We divided the project responsibilities relatively equally, with each team member focusing on a different stage of the vacuum pump's operation. Each person explained the relevant fluid mechanics principles, governing equations, and how the vacuum pump functions during their assigned stage.

### My Contribution: Intake Stage
I was responsible for explaining the intake portion of the rotary vane vacuum pump. My focus was on understanding how gas enters the pump as the volume of the expanding chamber increases, as well as the fluid mechanics and governing equations that describe this process.

During the physical dissection, I primarily worked on extracting the two-stage rotary vane pump so that we could open it up, examine its internal components, and better understand how the mechanism operates.

## MAE 3270 Design Project: 3/8 in Drive Indicating Torque Wrench

*Fall 2026 Ryan Cruz

### 5.1 The Baseline Design

#### 5.1.1 Results

Baseline: M42 steel, L = 16 in, h = 0.45 in, b = 0.5 in, T = 600 in-lbf (F = T/L = 37.5 lbf).

| Quantity | Hand calculation | FEM (ANSYS) |
|---|---|---|
| Maximum normal stress | 35.56 ksi | about 45.9 ksi |
| Load point deflection | 0.421 in | about 0.43 in |

![Baseline normal stress](images/baselinennormalstress.png)

![Baseline deformation](images/benchmarkdeformation.png)

Hand calculation: the handle is a cantilever with the load at distance L. The maximum stress is 6T/(bh²) and the deflection is 4TL²/(Ebh³).

#### 5.1.2 Questions

**1. How do the FEM and hand-calculated maximum normal stresses compare?**

The FEM maximum (about 45.9 ksi) is roughly 29% higher than the hand value (35.56 ksi). Beam theory gives the nominal bending stress and ignores local geometry. In the FEM the peak occurs at the sharp corner where the drive meets the bar, where the geometry changes abruptly and the stress concentrates. The peak also depends on the mesh, because a sharp corner is a stress singularity, so refining the mesh would keep raising it. A fillet would reduce it.

**2. How do the FEM and hand-calculated displacements compare?**

The FEM deflection (about 0.43 in) is about 2% above the hand value (0.421 in). The beam model treats the root as perfectly rigid, but in the FEM the bar is attached to a drive that is clamped only over its upper 0.4 in, so there is some flexibility at the root. Mesh coarseness also contributes. Shear deformation is negligible for a slender bar like this.

### 5.2 Your Design

#### 5.2.1 Results

**1. CAD Model**

![Bar width dimensions](images/width3270.png)
![Bar length dimensions](images/length3270.png)
![Bar height dimensions](images/height3270.png)

| Parameter | Value |
|---|---|
| L (drive center to end face) | 21 in |
| Bar length in CAD | 21.4 in |
| h (width, Z direction) | 0.50 in |
| b (thickness, Y direction) | 0.75 in |
| Drive | 3/8 in square, 0.5 in tall |

**2. Material: 7075-T6 Aluminum**

| Property | Value |
|---|---|
| Young's modulus E | 10.6 Msi |
| Poisson's ratio | 0.33 |
| Yield strength | 66.7 ksi |
| Tensile strength | 76.9 ksi |
| Fracture toughness KIC | 24.2 ksi√in |
| Fatigue strength, 10⁵ cycles, R = −1 | 30 ksi |
| Density | about 0.101 lb/in³ |

Rationale: a low modulus gives large deflection for a given stress, and the material is light, cheap and machines well. Its main weaknesses are modest fatigue strength and weaker corrosion resistance than stainless steel.

**3. Loads and Boundary Conditions**

- Fixed support on the upper 0.4 in of the drive.
- Force F = T/L = 600/21 = 28.57 lbf in the Z direction, applied on the end face of the bar.
- Linear static analysis in US Customary units, large deflection off.

**4. Contour Plot of Maximum Normal Stress (X-axis) and Maximum Deformation (Z-axis)**

![Redesign normal stress](images/normalstressredesign.png)
![Redesign CAD deformation](images/deformationredesign.png)

**5. FEM Results**

| Quantity | FEM result |
|---|---|
| Maximum normal stress, tension | 22.5 ksi |
| Maximum normal stress, compression | 23.3 ksi |
| Load point deflection (Z) | 1.15 in |

The peak stress is at the junction between the drive and the bar.

**Hand Calculation and Safety Factors**

| Check | Hand | FEM | Requirement |
|---|---|---|---|
| Deflection | 1.07 in | 1.15 in | at least 1 in |
| Static safety factor | 3.5 | 2.9 | at least 2 |
| Crack growth safety factor (0.04 in crack) | 3.2 | 2.6 | at least 2 |
| Fatigue safety factor (10⁵ cycles) | 1.56 | 1.29 | at least 1.5 |

Against the nominal (hand) stress, all requirements are met. Against the FEM peak stress, the fatigue safety factor is 1.29, below the required 1.5. The peak is a local effect at the sharp corner where the drive meets the bar. It could be reduced with a fillet at the base or by increasing the thickness.

**6. Weight, Cost and Sustainability**

| Item | Value |
|---|---|
| Weight | about 0.82 lb |
| Material cost | about $2.50 |
| Recyclable | [from Granta] |
| Machinability | good |
| Fresh water corrosion resistance | [from Granta] |

### 5.2.2 Reflection

**1. What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?**

I would look at the full life-cycle impact: the energy and emissions of producing and machining aluminum, not just recyclability at end of life. Aluminum also contains critical elements, so supply risk matters. Economically, machining time, tooling, heat treatment, anodizing and scrap rate affect cost more than raw material, and the price must fit the market. For safety, a torque wrench is a calibrated instrument, so overload, dropping and a slipping drive all risk injury or a damaged fastener. Aesthetics and ergonomics (grip, scale readability, a durable finish) strongly affect sales. Warranty exposure and calibration standards are further considerations.

**2. What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?**

I would need the relevant standards for torque tools (such as ISO 6789 for accuracy and calibration) and how repeatability is verified over the product life. I simplified the mechanics here, so I would need to study stress concentrations at the drive, contact and friction at the indicator, thermal effects on the reading, and fatigue under real variable loading. On the manufacturing side, I would need design for manufacturing and assembly, heat treatment and surface finishing, tolerancing, supply chain and cost estimation, and quality testing. Product liability, patents, and project management skills would also be needed.

**3. Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?**

I would start with primary sources: ASTM and ISO standards, materials handbooks such as the ASM Handbooks, manufacturer datasheets, and the fatigue and fracture literature. I would talk with experienced engineers, machinists, quality technicians and suppliers, since they know what works in production. I would build and test prototypes and examine competing wrenches. Professional societies (ASME, SAE), short courses, and a library are further resources, and I would look for a mentor who has shipped a similar product.

**4. Why do you think that lifelong learning is essential for engineers, and how do you envision yourself approaching continuous learning throughout your career?**

Materials, software, manufacturing methods and regulations keep changing, and real problems rarely look like coursework. In this project, even a simple wrench required materials selection, fracture, fatigue, CAD and FEM, and the FEM revealed a stress concentration and a fatigue shortfall that the hand calculation did not show. Engineers who stop learning lose the ability to judge new designs, tools, and results, including output from automated tools. I plan to keep learning by taking on projects slightly outside my comfort zone, reading technical literature regularly, pursuing relevant courses or certifications, and learning from colleagues and mentors.
