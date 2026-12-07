---
layout: project
title: Automobile AC
description: Thermodynamics class project to convert an automobile AC
technologies:
  -Ti-84 Plus CE
featured: false   # change to true to always show this project on your home page
image: /assets/images/AC picture.jpg
imagealt: 
---
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>

# MAE 2210: Automobile Air-Conditioning System
We are tasked with determining changes to be made to an automobile air conditioning system when switching from R-134a to R-1234yf while keeping evaporator temperature and cooling capacity the same. We are given:

| Parameter | Specified value |
|:---|:---|
| Evaporator cooling capacity, $$\dot{Q}_e$$ | 6.50 kW |
| Evaporator saturation temperature, $$T_e$$ | 5°C |
| Condenser saturation temperature, $$T_c$$ | 50°C |
| Compressor inlet superheat | 0 K |
| Condenser outlet subcooling | 0 K |
| Compressor isentropic efficiency, $$\eta_c$$ | 0.75 |
| Expansion valve | Isenthalpic |

We assume:
- Steady-state operation.
- Negligible pressure losses in the evaporator, condenser, and connecting lines.
- Saturated vapor enters the compressor (zero suction superheat).
- Saturated liquid leaves the condenser (zero liquid subcooling).
- The expansion valve is isenthalpic: $$h_4 = h_3$$.
- Compressor isentropic efficiency is 75% for both refrigerants.
- Changes in kinetic and potential energy are negligible.

## Part A: Determine the R-1234yf operating pressures

**R-1234yf**

$$
\begin{aligned}
T_1 & =5^\circ\text{C}, \ \text{sat. vapor:} & P_1 &= 3.73 \ \text{bar} \\
T_3 &= 50^\circ\text{C}, \ \text{sat. liquid:} & P_3 = P_2 &= 13.02 \ \text{bar}
\end{aligned}
$$

$$
r_p = \frac{P_2}{P_1} = 3.491
$$

## Part B: Determine the four thermodynamic states

$$
\begin{aligned}
h_1 &= h_g(5^\circ\text{C}) = 366.52 \ \tfrac{\text{kJ}}{\text{kg}} \\
s_1 &= s_g(5^\circ\text{C}) = 1.5987 \ \tfrac{\text{kJ}}{\text{kg K}} \\
v_1 &= v_g(5^\circ\text{C}) = 0.0482 \ \tfrac{\text{m}^3}{\text{kg}}
\end{aligned}
$$

$$
\begin{aligned}
h_3 &= h_f(50^\circ\text{C}) = 269.85 \ \tfrac{\text{kJ}}{\text{kg}} \\
s_3 &= s_f(50^\circ\text{C}) = 1.2312 \ \tfrac{\text{kJ}}{\text{kg K}}
\end{aligned}
$$

$$
h_4 = h_3 = 269.85 \ \tfrac{\text{kJ}}{\text{kg}}, \qquad T_4 = 5^\circ\text{C}
$$

$$
269.85 = 206.51 + x_4 \left( 366.52 - 206.51 \right)
$$

$$
x_4 = 0.3959
$$

$$
s_{2s} = s_1 = 1.5987 \ \tfrac{\text{kJ}}{\text{kg K}}
$$

At 13.00 bar, $$s_f = 1.2312$$, $$s_g = 1.6092$$

$$
s_f \le s_{2s} \le s_g \quad \text{so within the dome.}
$$

For $$h_f(P_2)$$:

$$
\frac{h_f - 269.7354}{270.7084 - 269.7354} \cdot 0.2 + 13 = 13.02 \quad \rightarrow \quad h_f = 269.8327 \ \tfrac{\text{kJ}}{\text{kg}}
$$

$$
h_{fg} = 122.141 \ \tfrac{\text{kJ}}{\text{kg}} \quad \text{by same process}
$$

$$
x_{2s} = \frac{s_{2s} - s_f}{s_g - s_f} = \frac{1.5987 - 1.2312}{1.6092 - 1.2312} = 0.9722
$$

$$
h_{2s} = h_f + x_{2s} \left( h_{fg} \right) = 388.581 \ \tfrac{\text{kJ}}{\text{kg}}
$$

$$
\eta = \frac{h_{2s} - h_1}{h_2 - h_1} \quad \rightarrow \quad h_2 = h_1 + \frac{1}{\eta} \left( h_{2s} - h_1 \right) = 395.935 \ \tfrac{\text{kJ}}{\text{kg}}
$$

| State | Description | P (bar abs) | T (°C) | h (kJ/kg) | s (kJ/kg·K) | v (m³/kg) |
|:---|:---|---:|:---:|---:|:---:|:---:|
| 1 | Saturated vapor, compressor inlet | 3.73 | 5 | 366.52 | 1.5987 | 0.0482 |
| 2s | Two-phase (x = 0.9722), isentropic outlet | 13.02 | 50 | 388.58 | 1.5987 | — |
| 2 | Superheated vapor, actual compressor outlet | 13.02 | — | 395.94 | — | — |
| 3 | Saturated liquid, condenser outlet | 13.02 | 50 | 269.85 | 1.2312 | — |
| 4 | Two-phase (x = 0.3959), expansion valve outlet | 3.73 | 5 | 269.85 | — | — |

## Part C: Calculate R-1234yf system performance

$$
q_e = h_1 - h_4 = 96.67 \ \tfrac{\text{kJ}}{\text{kg}}
$$

$$
\dot{Q}_e = \dot{m} q_e \quad \rightarrow \quad 6.5 = 96.67 \, \dot{m} \quad \rightarrow \quad \dot{m} = 0.06724 \ \tfrac{\text{kg}}{\text{s}}
$$

$$
\dot{W}_c = \dot{m} \left( h_2 - h_1 \right) = 1.9778 \ \text{kW}
$$

$$
\text{COP} = \frac{\dot{Q}_e}{\dot{W}_c} = 3.286
$$

$$
\dot{Q}_c = \dot{Q}_e + \dot{W}_c = 8.4778 \ \text{kW}
$$

$$
\dot{V}_1 = \dot{m} v_1 = 0.00324 \ \tfrac{\text{m}^3}{\text{s}}
$$

## Part D: Evaluate the conversion

$$
\Delta \dot{m} = \frac{0.06724 - 0.05031}{0.05031} = +33.65 \ \text{percent}
$$

$$
\Delta \dot{V} = \frac{0.00324 \cdot 60^2 - 10.19}{10.19} = +14.50 \ \text{percent}
$$

$$
\frac{V_{d,yf}}{V_{d,134a}} = \frac{\dot{V}_{1,yf}}{\dot{V}_{1,134a}} = \frac{11.667}{10.19} = 1.1450 \quad (14.50 \ \text{percent increase})
$$

$$
\Delta \dot{W}_c = \frac{1.9778 - 1.79}{1.79} = +10.49 \ \text{percent}
$$

$$
\Delta \text{COP} = \frac{3.286 - 3.63}{3.63} = -9.48 \ \text{percent}
$$

$$
\Delta \dot{Q}_c = \frac{8.4778 - 8.29}{8.29} = +2.27 \ \text{percent}
$$

$$
\Delta r_p = -4.09 \ \text{percent}
$$

Evaporator pressure increases by 0.10475 bar, condenser decreases by 0.166 bar.

| Quantity | R-134a | R-1234yf | Percent difference |
|:---|---:|---:|---:|
| Evaporator pressure (bar abs) | 3.626 | 3.731 | +2.89% |
| Condenser pressure (bar abs) | 13.189 | 13.023 | -1.26% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | -25.18% |
| Refrigerant mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.65% |
| Compressor power (kW) | 1.79 | 1.98 | +10.49% |
| Cooling COP | 3.63 | 3.29 | -9.48% |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +2.27% |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.67 | +14.50% |
| Compressor pressure ratio | 3.64 | 3.49 | -4.09% |


In order to account for our decreased refrigeration effect per unit mass, we need to circulate 33.65% more refrigerant. Thus, we increase volumetric flow into the compressor by 14.5%, requiring a displacement increase assuming all else remains the same. We also must supply 10.49% more power to the compressor, and our COP will drop by 9.48%. Our expansion valve will also need to be altered to account for increased flow rate. Thus, we must make changes to these components if we swap refrigerants.
