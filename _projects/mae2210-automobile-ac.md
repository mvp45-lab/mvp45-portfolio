---
layout: default
title: "MAE 2210: Automobile Air-Conditioning System"
---

<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>

# MAE 2210: Automobile Air-Conditioning System

$$\dot{Q}_{out}$$ constant at 6.5 kW  
$$T_{evap}$$ constant at $$5^\circ\text{C}$$

Steady state  
$$\Delta P = 0$$ in evaporator, condenser  
$$\Delta z = \Delta V = 0$$

$$
\begin{array}{ccccc}
 & & & \dot{Q}_{out} & \\
 & \text{Compressor} & & \uparrow & \\
\dot{W}_{in} \rightarrow & \boxed{\eta_c = 0.75} & \xrightarrow{\;2\;} & \boxed{T_3 = 50^\circ\text{C}} & \leftarrow \text{Condenser} \\
 & \uparrow {\scriptstyle 1} & & \downarrow {\scriptstyle 3} & \\
\dot{Q}_{in} \rightarrow & \boxed{T_e = 5^\circ\text{C}} & \xleftarrow{\;4\;} & \boxed{h_4 = h_3} & \leftarrow \text{Expansion valve} \\
 & \text{Evaporator} & & &
\end{array}
$$

1 = Saturated vapor  
2 = Saturated liquid

## A

**R-1234yf**

$$
\begin{aligned}
T_1 &= 5^\circ\text{C}, \ \text{sat. vapor:} & P_1 &= 3.73 \ \text{bar} \\
T_2 &= 50^\circ\text{C}, \ \text{sat. liquid:} & P_2 &= 13.02 \ \text{bar}
\end{aligned}
$$

$$
r_p = \frac{P_2}{P_1} = 3.491
$$

## B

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

## C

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

## D

$$
\% \, \dot{m} = \frac{0.06724 - 0.05031}{0.05031} = +33.65\%
$$

$$
\% \, \dot{V} = \frac{0.00324 \cdot 60^2 - 10.19}{10.19} = +14.50\%
$$

$$
\% \, \text{disp.} = \frac{V_{d,yf}}{V_{d,134a}} = \frac{\dot{V}_{1,yf}}{\dot{V}_{1,134a}} = \frac{11.667}{10.19} = 1.1450 \quad (14.50\% \ \text{increase})
$$

$$
\% \, \dot{W}_c = \frac{1.9778 - 1.79}{1.79} = +10.49\%
$$

$$
\% \, \text{COP} = \frac{3.286 - 3.63}{3.63} = -9.48\%
$$

$$
\% \, \dot{Q}_c = \frac{8.4778 - 8.29}{8.29} = 2.27\%
$$

Evaporator pressure increases by 0.10475 bar, condenser decreases by 0.166 bar.

$$
\% \, r_p = -4.09\%
$$

In order to account for our decreased refrigeration effect per unit mass, we need to circulate 33.65% more refrigerant. Thus, we increase volumetric flow into the compressor by 14.5%, requiring a displacement increase assuming all else remains the same. We also must supply 10.49% more power to the compressor, and our COP will drop by 9.48%. Our expansion valve will also need to be altered to account for increased flow rate. Thus, we must make changes to these components if we swap refrigerants.
