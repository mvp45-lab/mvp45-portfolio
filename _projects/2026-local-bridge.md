---
layout: project
title: Local Bridge
description: Statics class design project for a local pedestrian bridge.
technologies:
  - N/A
featured: false
image:
imagealt:
---

<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>

# Pedestrian Bridge Truss Design

We are tasked with creating a local pedestrian bridge capable of spanning a 12m span with a 30kN distributed load. The bridge is to be pinned at one end and have a roller at the other. Our objective is to minimize the weight of the bridge while maintaining a factor of safety of two with regards to the parameters of our chosen material.

## 1. Initial Design Requirements

### Geometry and Loading

The bridge must satisfy the following requirements:

$$
L = 12\text{m} \qquad h = 2-3\text{m} \qquad \text{width} = 2\text{m}
$$

$$
F_{\text{total}} = 30\text{kN}
$$

$$
\eta = 2.0
$$

$$
\delta_{\max} = 25\text{mm}
$$

The load is distributed symmetrically between the two longitudinal trusses:

$$
F_{\text{truss}} = \frac{F_{\text{total}}}{2}
= \frac{30}{2}
= 15\text{kN}
$$

For the uniformly distributed load:

$$
q = \frac{F_{\text{total}}}{L}
= \frac{30}{12}
= 2.5\text{kN/m}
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

Thus we propose two warren trusses: one two-panel and one three-panel.

![Truss Configuration Comparison](/assets/images/Statics/Comparison.png)

---

## 2. Design 1: Two-Panel Warren Truss

### 2.1 Method of Joints

![Truss FBD — Design 1](/assets/images/Statics/FBD1.png)

Note: For our calculations here, we consider each side to bear 30kN in accordance with our factor of safety of 2.

### Support Reactions

$$
R_A = R_E = 15\text{kN}
$$

### Loading Forces

$$
F_A + F_{CA} = -2.5(6)
$$

$$
F_A = F_{CA} = -7.5\text{kN}
$$

$$
F_E + F_{CE} = -2.5(6)
$$

$$
F_E = F_{CE} = -7.5\text{kN}
$$

### Joint A

![Joint A FBD — Design 1](/assets/images/Statics/1A.png)

$$
AB\frac{1}{\sqrt{2}} = -7.5\text{kN}
$$

$$
AB = -10.6067\text{kN}
\qquad \text{(Compression)} = DE \text{ through symmetry}
$$

$$
AC = -AB\frac{1}{\sqrt{2}}
$$

$$
AC = 7.5\text{kN}
\qquad \text{(Tension)} = CE \text{ through symmetry}
$$

### Joint B

![Joint B FBD — Design 1](/assets/images/Statics/1B.png)

$$
BC\frac{1}{\sqrt{2}} = -AB\frac{1}{\sqrt{2}}
$$

$$
BC = 10.6067\text{kN}
\qquad \text{(Tension)} = CD \text{ through symmetry}
$$

$$
BD = -BC\frac{1}{\sqrt{2}} + AB\frac{1}{\sqrt{2}}
= -15\text{kN}
\qquad \text{(Compression)}
$$

### Joint C

We don't even need to analyze joint C!

### 2.2 Unit-Load Method

Apply a unit force of -1kN at C.

![Unit-Load FBD — Design 1](/assets/images/Statics/FBD1U.png)

### Unit-Load Reactions

$$
R_A = R_E = 0.5\text{kN}
$$

### Unit-Load Member Forces

We can follow our calculations from last time but simply divide by 15!

$$
n_{AB} = n_{DE} = -0.707\text{kN}
$$

$$
n_{AC} = n_{CE} = 0.5\text{kN}
$$

$$
n_{BC} = n_{CD} = -0.707\text{kN}
$$

$$
n_{BD} = -1\text{kN}
$$

### Deflection Calculation

$$
\delta = \frac{1}{AE}\sum_i N_i n_i L_i
$$

$$
\delta = \frac{262.28\text{kN}\cdot\text{m}}{AE}
$$

Accounting for the factor of 2:

$$
\delta_{\text{design}} =
\frac{131.14\text{kN}\cdot\text{m}}{AE}
$$

### Stress and Weight

$$
\sigma_{\max} = \frac{10.6067\text{kN}}{A}
$$

$$
W = \rho A \sum L_i = 34.971\rho A
$$

---

## 3. Design 2: Three-Panel Warren Truss

### 3.1 Method of Joints

![Truss FBD — Design 2](/assets/images/Statics/FBD2.png)

### Support Reactions

$$
R_A = R_G = 15\text{kN}
$$

### Loading Forces

$$
F_A + F_{CA} = -10\text{kN}
\qquad \text{We apply the same to E and G}
$$

$$
F_A = F_{CA} = F_G = F_{EG} = -5\text{kN}
$$

$$
F_{CE} + F_{EC} = -10\text{kN}
$$

$$
F_{CE} = F_{EC} = -5\text{kN}
$$

$$
F_A = F_G = -5\text{kN}
\qquad F_C = F_E = -10\text{kN}
$$

### Joint A

![Joint A FBD — Design 2](/assets/images/Statics/2A.png)

$$
AB = \frac{\sqrt{13}}{3}(-10)
= -12.019\text{kN}
\qquad \text{(Compression)} = FG \text{ through symmetry}
$$

$$
AC = -AB\frac{2}{\sqrt{13}}
= 6.667\text{kN}
\qquad \text{(Tension)} = EG \text{ through symmetry}
$$

### Joint B

![Joint B FBD — Design 2](/assets/images/Statics/2B.png)

$$
BC\frac{3}{\sqrt{13}} = -AB\frac{3}{\sqrt{13}}
$$

$$
BC = 12.019\text{kN}
\qquad \text{(Tension)} = EF \text{ through symmetry}
$$

$$
BD = -BC\frac{2}{\sqrt{13}} + AB\frac{2}{\sqrt{13}}
= -13.333\text{kN}
\qquad \text{(Compression)} = DF \text{ through symmetry}
$$

### Joint C

![Joint C FBD — Design 2](/assets/images/Statics/2C.png)

$$
F_C = -10\text{kN}, \quad BC_y = 10\text{kN}
\qquad \text{so} \quad CD = 0 = DE \text{ through symmetry}
$$

$$
CE = BC\frac{2}{\sqrt{13}} + AC
= 13.333\text{kN}
\qquad \text{(Tension)}
$$

### 3.2 Unit-Load Method

Apply a unit load of -1kN at D.

![Unit-Load FBD — Design 2](/assets/images/Statics/FBD2U.png)

### Unit-Load Reactions

$$
R_A = R_G = 0.5\text{kN}
$$

### Unit-Load Member Forces

Once again follow the patterns from last time, except CD and DE bear some load.

$$
n_{AB} = n_{FG} = -0.601\text{kN}
$$

$$
n_{BC} = n_{EF} = 0.601\text{kN}
$$

$$
n_{AC} = n_{EG} = 0.333\text{kN}
$$

$$
n_{BD} = n_{DF} = -0.667\text{kN}
$$

$$
n_{CD} = n_{DE} = -0.601\text{kN}
$$

$$
n_{CE} = 1\text{kN}
$$

### Deflection Calculation

$$
2\delta = \frac{1}{AE}\sum_i N_i n_i L_i
$$

$$
\delta = \frac{123.20\text{kN}\cdot\text{m}}{AE}
$$

### Stress and Weight

$$
\sigma_{\max} = \frac{13.333\text{kN}}{A}
$$

$$
W = 41.633\rho A
$$

---

## 4. Material and Design Comparison

The objective is to minimize the total weight of the truss while satisfying the stress, buckling, and deflection requirements. We select a cylindrical rod for its simplicity of calculation and availability as stock.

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
\delta \leq 0.025\text{m}
$$

### 4.5 Design 1: Steel

Using steel with:

$$
E = 200\times10^9\text{Pa}
$$

$$
\rho = 7860\text{kg/m}^3
$$

#### Stress Sizing

$$
A = \frac{10.6067\times10^3}{250\times10^6} = 42.427 \text{mm}^2
$$

#### Buckling Sizing

$$
I = \frac{15\times10^3(6)^2}{\pi^2(200\times10^9)} = 2.736 \times 10^-7 \text{m}^4
$$

#### Deflection Sizing

$$
A = \frac{131.14\times10^3}{200\times10^9(0.025)} = 26.23 \text{mm}^2
$$

#### Selected Cross-Section
Limited by buckling.

$$
I = \frac{\pi d^4}{64}
$$

$$
A = 1854.116\text{mm}^2
$$

#### Total Weight

$$
W = 7860(34.971)A
$$

$$
W = 509.6\text{kg}
$$

### 4.6 Design 2: Steel

Using steel with:

$$
E = 200\times10^9\text{Pa}
$$

$$
\rho = 7860\text{kg/m}^3
$$

#### Stress Sizing

$$
A = \frac{13.333\times10^3}{250\times10^6} = 53.332 \text{mm}^2
$$

#### Buckling Sizing

$$
I = \frac{13.333\times10^3(4)^2}{\pi^2(200\times10^9)} = 1.081 \times 10^-7 \text{m}^4
$$

#### Deflection Sizing

$$
A = \frac{123.2\times10^3}{200\times10^9(0.025)} = 24.64 \text{mm}^2
$$

#### Selected Cross-Section
Limited by buckling.

$$
I = \frac{\pi d^4}{64}
$$

$$
A = 1165.384\text{mm}^2
$$

#### Total Weight

$$
W = 7860(41.633)A
$$

$$
W = 381.4\text{kg}
$$

### 4.7 Design 1: Aluminum (6061-T6)

Using aluminum with:

$$
E = 70\times10^9\text{Pa}
$$

$$
\rho = 2710\text{kg/m}^3
$$

#### Stress Sizing

$$
A = \frac{10.6067\times10^3}{240\times10^6} = 44.195 \text{mm}^2
$$

#### Buckling Sizing

$$
I = \frac{15\times10^3(6)^2}{\pi^2(70\times10^9)} = 3.474 \times 10^-7 \text{m}^4
$$

#### Deflection Sizing

$$
A = \frac{131.14\times10^3}{70\times10^9(0.025)} = 74.94 \text{mm}^2
$$

#### Selected Cross-Section
Limited by buckling.

$$
I = \frac{\pi d^4}{64}
$$

$$
A = 3134.0\text{mm}^2
$$

#### Total Weight

$$
W = 2710(34.971)A
$$

$$
W = 297.0\text{kg}
$$

### 4.8 Design 2: Aluminum (6061-T6)

Using aluminum with:

$$
E = 70\times10^9\text{Pa}
$$

$$
\rho = 2710\text{kg/m}^3
$$

#### Stress Sizing

$$
A = \frac{13.333\times10^3}{240\times10^6} = 55.55 \text{mm}^2
$$

#### Buckling Sizing

$$
I = \frac{13.333\times10^3(4)^2}{\pi^2(70\times10^9)} = 3.088 \times 10^-7 \text{m}^4
$$

#### Deflection Sizing

$$
A = \frac{123.2\times10^3}{70\times10^9(0.025)} = 70.40 \text{mm}^2
$$

#### Selected Cross-Section
Limited by buckling.

$$
I = \frac{\pi d^4}{64}
$$

$$
A = 1969.86\text{mm}^2
$$

#### Total Weight

$$
W = 2710(41.633)A
$$

$$
W = 222.3\text{kg}
$$

### 4.9 Selected Design

Design 2 using aluminum was selected as the most efficient configuration.

$$
A = 1989.86\text{mm}^2
$$

$$
d = 50.36\text{mm}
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
w_{\text{member}} = 52.369\text{N/m}
$$

### 5.2 Additional Joint Loads

$$
F_A = F_G = 104.74 + 94.41
$$

$$
F_A = F_G = 199.15\text{N}
$$

$$
F_C = F_D = F_E
= 2(104.74) + 2(94.41)
$$

$$
F_C = F_D = F_E = 398.3\text{N}
$$

$$
F_B = F_F
= 2(94.41) + 104.74
$$

$$
F_B = F_F = 293.56\text{N}
$$

### 5.3 Total Load and Reactions

$$
\sum W = 2180.32\text{N}
$$

$$
R_{AW} = R_{GW} = 1090.46\text{N}
$$

### 5.4 Updated Member Forces

#### Joint A

![Joint A FBD — Self-Weight](/assets/images/Statics/3A.png)

$$
AB = -\frac{\sqrt{13}}{3} \left(5 + \frac{1090.46 - 199.15}{1000}\right)
$$

$$
AB = -7.080\text{kN} \ \text{(Compression)} = FG
$$

$$
AC = -AB\frac{2}{\sqrt{13}} = 3.927\text{kN} \ \text{(Tension)} = EC
$$

#### Joint B

![Joint B FBD — Self-Weight](/assets/images/Statics/3B.png)

$$
-AB\frac{3}{\sqrt{13}} -BC\frac{3}{\sqrt{13}} -\frac{293.56}{1000} = 0
$$

$$
BC = 6.727\text{kN} \ \text{(Tension)} = EF
$$

$$
BD = AB\frac{2}{\sqrt{13}} - BC\frac{2}{\sqrt{13}} = -7.659\text{kN} \ \text{(Compression)} = DF
$$

#### Joint C

![Joint C FBD — Self-Weight](/assets/images/Statics/3C.png)

$$
CD\frac{3}{\sqrt{13}} + BC\frac{3}{\sqrt{13}} = 5 + \frac{398.3}{1000}
$$

$$
CD = -0.239\text{kN} \ \text{(Compression)} = DE
$$

$$
CE = AC + BC\frac{2}{\sqrt{13}} - CD\frac{2}{\sqrt{13}} = 7.792\text{kN} \ \text{(Tension)}
$$

### 5.5 Final Stress Verification

$$
\sigma_{\max} = \frac{7.792\times10^3}{1989.86}
$$

$$
\sigma_{\max} = 3.91\text{MPa}
$$

$$
3.91\text{MPa} < 120\text{MPa}
$$

$$
\sigma_{\max} < \sigma_{\text{allow}}
$$

### 5.6 Final Buckling Verification

$$
P_{\text{cr}} = \frac{\pi^2 EI}{\ell^2} = \frac{\pi^2(70\times10^9)}{4^2}I
$$

$$
I = 3.548\times10^{-7}\text{m}^4
$$

$$
d = 51.85\text{mm,} \quad \text{approx} \ 52 \text{mm}
$$

### 5.7 Final Deflection Verification

$$
\delta = \frac{143.357\text{kN}\cdot\text{m}}{EA}
$$

$$
\delta = 0.000964\text{m}
= 0.964\text{mm}
$$

$$
\delta < 25\text{mm}
$$

### 5.8 Final Structural Weight

$$
W_{\text{side}} = 41.633\cdot A\cdot 2710
$$

$$
W_{\text{side}} = 239.6\text{kg}
$$

$$
W_{\text{total}} = 479.2\text{kg}
$$

### Final Drawing

![Final Bridge Drawing and Cross-Section](/assets/images/Statics/Final.png)

When engineering, we must consider we make some assumptions. We assume ideal pin-pin behavior, no thermal influence, the weight of the deck is accounted for in the 30kN requirement, and that the manufacturing of our 52mm aluminum rods is feasible. If all these factors are negligible or accounted for in our factor of safety and design requirements, then we may proceed with construction of our pedestrian bridge.
