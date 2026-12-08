---
layout: project
title: Local Bridge
description: Statics class design project for a local pedestrian bridge.
technologies:
  -N/A 
featured: false   # change to true to always show this project on your home page
image: 
imagealt: 
---
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
# Pedestrian Bridge Truss Design

## 1. Initial Design Requirements

### Geometry and Loading

The bridge must satisfy the following requirements:

$$
L = 12\,\text{m}, \qquad h = 3\,\text{m}, \qquad b = 2\,\text{m}
$$

$$
F_{\text{total}} = 30\,\text{kN}
$$

$$
\eta = 2.0
$$

$$
\delta_{\max} = 25\,\text{mm}
$$

The load is distributed symmetrically between the two longitudinal trusses:

$$
F_{\text{truss}} = \frac{F_{\text{total}}}{2}
= \frac{30}{2}
= 15\,\text{kN}
$$

For the uniformly distributed load:

$$
q = \frac{F_{\text{total}}}{L}
= \frac{30}{12}
= 2.5\,\text{kN/m}
$$

### Governing Equations

The maximum axial stress in a member is:

$$
\sigma_{\max} = \frac{F_{\max}}{A}
$$

Euler's critical buckling load is:

$$
P_{\text{cr}} = \frac{\pi^2 EI}{\ell^2}
$$

The vertical deflection is calculated using the unit-load method:

$$
\delta = \sum_i \frac{N_i n_i L_i}{A_i E_i}
$$

The total structural weight is:

$$
W = \rho A \sum_i L_i
$$

---

## 2. Design 1: Four-Panel Truss

### 2.1 Method of Joints

#### Support Reactions

$$
R_A = R_E = 15\,\text{kN}
$$

#### Joint A

$$
F_{AB} = -10.6067\,\text{kN}
\qquad \text{(Compression)}
$$

$$
F_{AC} = 7.5\,\text{kN}
\qquad \text{(Tension)}
$$

#### Joint B

$$
F_{BD} = -15\,\text{kN}
\qquad \text{(Compression)}
$$

#### Joint C

$$
F_{BC} = 10.6067\,\text{kN}
\qquad \text{(Tension)}
$$

#### Symmetry

$$
F_{CD} = F_{BC}
= 10.6067\,\text{kN}
\qquad \text{(Tension)}
$$

---

### 2.2 Unit-Load Method

#### Unit-Load Reactions

$$
R_A = R_E = 0.5\,\text{kN}
$$

#### Unit-Load Member Forces

$$
n_{AB} = n_{DE} = -0.707\,\text{kN}
$$

$$
n_{AC} = n_{CE} = 0.5\,\text{kN}
$$

$$
n_{BC} = n_{CD} = -0.707\,\text{kN}
$$

$$
n_{BD} = -1\,\text{kN}
$$

#### Deflection Calculation

$$
\delta = \frac{1}{AE}\sum_i N_i n_i L_i
$$

$$
\delta = \frac{262.28\,\text{kN}\cdot\text{m}}{AE}
$$

Accounting for the factor of 2:

$$
\delta_{\text{design}} =
\frac{131.14\,\text{kN}\cdot\text{m}}{AE}
$$

#### Stress and Weight

$$
\sigma_{\max} = \frac{10.6067\,\text{kN}}{A}
$$

$$
W = 34.971\,\rho A
$$

---

## 3. Design 2: Six-Panel Warren Truss

### 3.1 Method of Joints

#### Support Reactions

$$
R_A = R_G = 15\,\text{kN}
$$

#### Joint A

$$
F_{AB} = -12.041\,\text{kN}
\qquad \text{(Compression)}
$$

$$
F_{AC} = 6.667\,\text{kN}
\qquad \text{(Tension)}
$$

#### Joint B

$$
F_{BC} = 12.041\,\text{kN}
\qquad \text{(Tension)}
$$

$$
F_{BD} = -17.333\,\text{kN}
\qquad \text{(Compression)}
$$

#### Joint C

$$
F_{CE} = 13.333\,\text{kN}
\qquad \text{(Tension)}
$$

$$
F_{CD} = F_{DE} = -10\,\text{kN}
\qquad \text{(Compression)}
$$

#### Symmetry

$$
F_{FG} = F_{AB}
$$

$$
F_{EF} = F_{BC}
$$

$$
F_{EG} = F_{AC}
$$

$$
F_{DF} = F_{BD}
$$

---

### 3.2 Unit-Load Method

#### Unit-Load Reactions

$$
R_A = R_G = 0.5\,\text{kN}
$$

#### Unit-Load Member Forces

$$
n_{AB} = n_{FG} = -0.601\,\text{kN}
$$

$$
n_{BC} = n_{EF} = 0.601\,\text{kN}
$$

$$
n_{AC} = n_{EG} = 0.333\,\text{kN}
$$

$$
n_{BD} = n_{DF} = -0.667\,\text{kN}
$$

$$
n_{CD} = n_{DE} = -0.601\,\text{kN}
$$

$$
n_{CE} = 1\,\text{kN}
$$

#### Deflection Calculation

$$
\delta = \frac{1}{AE}\sum_i N_i n_i L_i
$$

$$
\delta = \frac{232.20\,\text{kN}\cdot\text{m}}{AE}
$$

#### Stress and Weight

$$
\sigma_{\max} = \frac{13.333\,\text{kN}}{A}
$$

$$
W = 41.633\,\rho A
$$

---

## 4. Material and Design Comparison

The objective is to minimize the total weight of the truss while satisfying the stress, buckling, and deflection requirements.

### 4.1 Cross-Sectional Properties

For a circular rod:

$$
A = \frac{\pi d^2}{4}
$$

$$
I = \frac{\pi d^4}{64}
$$

$$
d = \left(\frac{64I}{\pi}\right)^{1/4}
$$

### 4.2 Stress Requirement

$$
\sigma_{\max} = \frac{F_{\max}}{A}
$$

$$
\sigma_{\text{allow}} = \frac{\sigma_y}{\eta}
$$

$$
A \geq \frac{F_{\max}}{\sigma_{\text{allow}}}
$$

### 4.3 Buckling Requirement

$$
P_{\text{cr}} = \frac{\pi^2 EI}{\ell^2}
$$

$$
I \geq \frac{P_{\text{cr}}\ell^2}{\pi^2 E}
$$

### 4.4 Deflection Requirement

$$
\delta = \frac{\sum_i N_i n_i L_i}{AE}
$$

$$
\delta \leq 0.025\,\text{m}
$$

### 4.5 Steel

#### Design 1

$$
A = 18{,}534.16\,\text{mm}^2
$$

$$
W = 5{,}046\,\text{kg}
$$

#### Design 2

$$
A = 11{,}653.84\,\text{mm}^2
$$

$$
W = 3{,}814.4\,\text{kg}
$$

### 4.6 Aluminum (6061-T6)

#### Design 1

$$
A = 3{,}194.0\,\text{mm}^2
$$

$$
W = 2{,}297.0\,\text{kg}
$$

#### Design 2

$$
A = 1{,}989.86\,\text{mm}^2
$$

$$
W = 722.3\,\text{kg}
$$

### 4.7 Selected Design

Design 2 using aluminum was selected as the most efficient configuration.

$$
A = 1{,}989.86\,\text{mm}^2
$$

$$
d = 50.36\,\text{mm}
$$

---

## 5. Final Design: Self-Loading Analysis

### 5.1 Member Self-Weight

The self-weight of each member is distributed to its joints.

$$
w_{\text{member}} = \rho A g
$$

$$
w_{\text{member}} =
\frac{1969.86}{1000^2}
(2710)(9.81)
$$

$$
w_{\text{member}} = 52.38\,\text{N/m}
$$

### 5.2 Additional Joint Loads

$$
F_A = F_G = 104.74 + 94.41
$$

$$
F_A = F_G = 199.15\,\text{N}
$$

$$
F_C = F_D = F_E
= 2(104.74) + 2(94.41)
$$

$$
F_C = F_D = F_E = 398.3\,\text{N}
$$

$$
F_B = F_F
= 2(104.74) + 104.74
$$

$$
F_B = F_F = 299.56\,\text{N}
$$

### 5.3 Total Load and Reactions

$$
\sum W = 2803.2\,\text{N}
$$

$$
R_{AW} = R_{GW} = 1401.6\,\text{N}
$$

### 5.4 Updated Member Forces

#### Joint A

$$
F_{AB} =
-\frac{\sqrt{3}}{2}
\left(
5 + \frac{1401.6 - 199.15}{1000}
\right)
$$

$$
F_{AB} = -7.0806\,\text{kN}
\qquad \text{(Compression)}
$$

$$
F_{AC} = -F_{AB}\frac{2}{\sqrt{3}}
$$

$$
F_{AC} = 3.9271\,\text{kN}
\qquad \text{(Tension)}
$$

#### Joint B

$$
F_{BD} =
F_{AB}\frac{2}{\sqrt{3}}
-
F_{BC}\frac{2}{\sqrt{3}}
$$

$$
F_{BD} = -26.591\,\text{kN}
\qquad \text{(Compression)}
$$

#### Joint C

$$
F_{CD} = -0.239\,\text{kN}
\qquad \text{(Compression)}
$$

$$
F_{CE} = 7.772\,\text{kN}
\qquad \text{(Tension)}
$$

### 5.5 Final Stress Verification

$$
\sigma_{\max} = \frac{7.772 \times 10^3}{1989.86}
$$

$$
\sigma_{\max} = 3.91\,\text{MPa}
$$

$$
\sigma_{\max} < \sigma_{\text{allow}}
$$

### 5.6 Final Buckling Verification

$$
P_{\text{cr}} = \frac{\pi^2 EI}{\ell^2}
$$

$$
I = 3.948 \times 10^{-7}\,\text{m}^4
$$

$$
d = 51.85\,\text{mm}
\approx 52\,\text{mm}
$$

### 5.7 Final Deflection Verification

$$
\delta = \frac{143.357\,\text{kN}\cdot\text{m}}{EA}
$$

$$
\delta = 0.000464\,\text{mm}
$$

$$
\delta < 25\,\text{mm}
$$

### 5.8 Final Structural Weight

$$
W_{\text{side}} = 41.633 \cdot A \cdot 2.710
$$

$$
W_{\text{side}} = 239.6\,\text{kg}
$$

$$
W_{\text{total}} = 472.2\,\text{kg}
$$



