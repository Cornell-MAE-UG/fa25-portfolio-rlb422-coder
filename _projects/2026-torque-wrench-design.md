---
layout: project
title: Design of a 600 in·lbf Indicating Torque Wrench
permalink: /projects/2026-torque-wrench-design/
description: Hand calculations, material selection, CAD and ANSYS analysis of a 3/8 in drive torque wrench
image: assets/images/torque-wrench/cad-overall-20in.png
---

# Design of a 600 in·lbf Indicating Torque Wrench

## Project brief

For the MAE 3270 design project, I developed a first-pass, non-ratcheting 3/8 in drive torque wrench for a rated torque of 600 in·lbf. The design target was at least 1 in of handle deflection at rated torque, while considering strength, fatigue, fracture, material cost, weight, machinability, corrosion resistance, and recyclability. My selected material was precipitation-hardened 17-4 PH stainless steel in the H925 condition.

## Design and CAD

The CAD screenshots show a 20 in handle, an enlarged drive-head transition, and detail measurements of 0.74 in, 0.31 in, and 0.50 in. The 0.74 in and 0.31 in labels are shown in separate head views; the screenshots do not establish a complete dimensioned drawing or identify every datum and feature. The model is therefore documented here as a preliminary design rather than a release-ready manufacturing drawing.

<figure>
  <img src="{{ '/assets/images/torque-wrench/cad-overall-20in.png' | relative_url }}" alt="CAD model of the torque wrench with a 20 inch handle dimension">
  <figcaption>Overall CAD view with the 20 in handle dimension.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/torque-wrench/cad-head-074in.png' | relative_url }}" alt="CAD detail view showing a 0.74 inch dimension at the wrench head">
  <figcaption>Head detail view showing the 0.74 in measurement.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/torque-wrench/cad-head-031in.png' | relative_url }}" alt="CAD detail view showing a 0.31 inch dimension at the wrench head">
  <figcaption>Head detail view showing the 0.31 in measurement.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/torque-wrench/cad-drive-detail.png' | relative_url }}" alt="Three-dimensional CAD close-up of the wrench drive and head transition, with a 0.50 inch dimension">
  <figcaption>Drive/head transition detail; the view labels a 0.50 in dimension.</figcaption>
</figure>

## 5.2.1(3) Loads and boundary conditions

The applied force follows from the design torque and 20 in moment arm:

\[
F = \frac{T}{L} = \frac{600\;\text{in·lbf}}{20\;\text{in}} = 30\;\text{lbf}.
\]

The assignment specifies a fixed support over the upper 0.4 in of the drive. The diagram below communicates that support and the perpendicular 30 lbf load at the far end of the handle. It is a schematic reconstructed from the assignment and design notes, not a captured solver setup; the exact selected face and force direction should be checked against the ANSYS model before treating it as a record of the solver inputs.

<figure>
  <img src="{{ '/assets/images/torque-wrench/load-boundary-diagram.svg' | relative_url }}" alt="Schematic of the wrench with the upper 0.4 inches of its drive clamped and a 30 pound force applied 20 inches from the drive">
  <figcaption>Load and support schematic for the rated 600 in·lbf case.</figcaption>
</figure>

## Material: 17-4 PH stainless steel, H925

Values below are from the Granta property screenshots and the supplied chart reading. Ranges are retained where the database showed ranges; representative values used in the design notes are identified separately.

### Mechanical properties

| Property | Reported value |
| --- | ---: |
| Young’s modulus | 28.6–30 × 10⁶ psi |
| Yield strength (elastic limit) | 155–171 ksi |
| Yield strength at 73.4°F | 164 ksi |
| Tensile strength | 170–188 ksi |
| Compressive strength | 155–187 ksi |
| Flexural strength (modulus of rupture) | 155–171 ksi |
| Flexural modulus | 28.6–30 × 10⁶ psi |
| Shear modulus | 11.2–11.7 × 10⁶ psi |
| Bulk modulus | 20.7–21.7 × 10⁶ psi |
| Tangent modulus | 280 ksi |
| Poisson’s ratio | 0.27–0.281 |
| Elongation | 14.3–16.7% |
| Shape factor | 21 |
| Specific strength | 4.58 × 10⁴–5.05 × 10⁴ lbf·ft/lb |
| Specific stiffness | 8.43 × 10⁶–8.87 × 10⁶ lbf·ft/lb |
| Elastic stored energy (springs) | 34.2–41.8 ft·lbf/in³ |

### Hardness, fatigue, and fracture

| Property | Reported value |
| --- | ---: |
| Vickers hardness | 392–446 HV |
| Rockwell B hardness | 112–115 HRB |
| Rockwell C hardness | 40–45 HRC |
| Brinell hardness | 370–411 HB |
| Fatigue strength at 10⁷ cycles | 52.8–78.6 ksi |
| Fatigue strength model (stress amplitude) | 51.8–80.1 ksi |
| Fatigue strength at 10⁵ cycles (read from chart) | approximately 77–105 ksi |
| Fracture toughness, \(K_{IC}\) | 71.3–87.1 ksi√in |
| Toughness, \(G\) | 14.6–21.4 ft·lbf/in² |

### Physical and economic properties

| Property | Reported value |
| --- | ---: |
| Density | 0.281–0.283 lb/in³ |
| Price | $2.99–$3.36/lb |
| Price per unit volume | $1,450–$1,650/ft³ |

The design notes selected the alloy for its strength, relatively light weight for its strength, recyclability, reasonable cost per pound, machinability, and corrosion resistance. The exact Granta machinability and fresh-water-resistance ratings are not legible in the materials supplied, so I have not assigned a database rating here. The alloy is corrosion resistant, but that should not be interpreted as immune to corrosion in every service environment.

## 5.2.1(4–5) ANSYS results

The provided ANSYS deformation result reports a maximum total deformation of **1.4668 in** at the loaded end and a minimum of zero at the constrained end. This exceeds the 1 in deflection target by 0.4668 in (about 46.7%). The result is total deformation; interpreting it as the handle’s displacement relative to the drive assumes that the specified drive support was fixed as intended.

<figure>
  <img src="{{ '/assets/images/torque-wrench/ansys-total-deformation.png' | relative_url }}" alt="ANSYS total deformation contour in inches, ranging from zero at the constrained end to 1.4668 inches at the loaded end">
  <figcaption>ANSYS total deformation, in inches. Maximum: 1.4668 in.</figcaption>
</figure>

The provided stress result is **Normal Stress (X Axis)** in the global coordinate system. Its plotted maximum is **6,992.3 psi (6.9923 ksi)**. Because the result is specifically the X-axis normal-stress component, this value is reported as shown; it does not by itself establish the maximum principal stress or the largest absolute normal-stress component over all directions. A maximum-principal or equivalent all-direction normal-stress result would be needed for an unambiguous “maximum normal stress anywhere” comparison.

<figure>
  <img src="{{ '/assets/images/torque-wrench/ansys-x-normal-stress.png' | relative_url }}" alt="ANSYS global X-axis normal stress contour in psi, showing a maximum of 6,992.3 psi">
  <figcaption>ANSYS global Normal Stress (X Axis), in psi. Plotted maximum: 6,992.3 psi.</figcaption>
</figure>

| Result from supplied ANSYS plots | Value |
| --- | ---: |
| Maximum total deformation | 1.4668 in |
| Maximum displayed X-axis normal stress | 6,992.3 psi (6.9923 ksi) |
| Applied load corresponding to rated torque | 30 lbf at 20 in (600 in·lbf) |

Using 164 ksi yield strength and 6.9923 ksi as a provisional stress comparison gives a yield ratio of about **23.5**. This is not a verified factor of safety because the displayed stress is only one normal-stress component and the solver’s full stress state and mesh convergence are not provided. Likewise, the single static result does not independently certify the specified fully reversed fatigue life or crack-growth requirement.

## 5.2.1(6) Weight, cost, and material considerations

The Granta data gives a density of 0.281–0.283 lb/in³ and a material price of $2.99–$3.36/lb. The screenshots do not include the finished model’s volume or mass, so a total wrench weight and material cost cannot be calculated reliably from the evidence available. Once the CAD volume \(V\) in in³ is known:

\[
W = \rho V, \qquad C = W\,c_{lb},
\]

where \(W\) is in pounds and \(c_{lb}\) is the material price per pound. These estimates exclude machining, heat treatment, finishing, assembly, calibration, and scrap. The selected stainless alloy is recyclable and was chosen for corrosion resistance and machinability; the exact database categories should be added when the Granta ratings are available.

## 5.2.2 Reflection

### 1. Other factors for a manufactured product

I would consider the full life-cycle cost, material and machining scrap, heat-treatment energy, packaging, repairability, and end-of-life recycling. For safety and reliability, I would assess overload behavior, fatigue hot spots, corrosion and wear, grip comfort, pinch hazards, calibration stability, and how the wrench indicates that the target torque has been reached. A commercial design would also need production tolerances, quality-control checks, and testing across realistic use conditions. Appearance and clear, durable markings would matter because users need to read and operate the tool quickly.

### 2. Additional information and skills

I would need deeper knowledge of torque-wrench mechanisms and metrology, calibration and measurement uncertainty, fatigue and fracture under realistic load histories, heat treatment of 17-4 PH, detailed manufacturing methods, and tolerance stack-ups at the drive. I would also need to understand applicable product-safety and torque-tool standards, supplier pricing, inspection plans, and how to validate a finite-element model against physical tests.

### 3. How I would acquire the knowledge

I would start with authoritative engineering texts, material-manufacturer data, Granta records, and the relevant standards. I would ask metrology, manufacturing, and materials specialists to review the assumptions, then build prototypes and compare instrumented tests with the hand and finite-element models. Working with experienced engineers and technicians would help reveal practical issues that a database or simulation alone cannot show. I would record the test methods and results so later design decisions are traceable.

### 4. Why lifelong learning matters

Engineering decisions depend on materials, manufacturing processes, standards, and analysis tools that continue to change. Lifelong learning helps engineers recognize when an old assumption no longer fits a new problem and gives them a way to check their work against current evidence. I plan to keep learning through project work, feedback from more experienced colleagues, technical courses and professional resources, and by testing my calculations against real measurements.

## Design evidence and remaining verification

This is a first design iteration, not a certified torque wrench. Before using it as a final design record, I would verify the ANSYS face selections and load direction, obtain the all-direction or principal stress result and a mesh-convergence check, calculate the final CAD volume/mass, and confirm the Granta machinability and fresh-water-resistance ratings. The 0.04 in crack-growth assessment and fully reversed 10⁵-cycle fatigue assessment also require the appropriate stress quantities and crack/fatigue assumptions, not just the static contour shown here.
