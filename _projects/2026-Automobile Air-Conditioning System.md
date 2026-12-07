---
layout: project
title: Automobile Air-Conditioning System Redesign
description: Reconfiguration of an automobile AC system from using R-134a to using R-1234yf.
technologies:
  - Calculator
featured: true   # change to true to always show this project on your home page
image: /assets/images/thermo-AC-diagram.jpeg
imagealt: Illustration of a classic diagram of components of an air-conditioning system
---

> **R-1234yf Pressure Calculations**

1. At evaporator temperature of 5˚C:
> P<sub>1</sub> = P<sub>4</sub> = P<sub>sat</sub>(5˚C) = 3.37 bar

2. At condenser temperature of 50˚C:
> P<sub>2</sub> = P<sub>3</sub> = P<sub>sat</sub>(50˚C) = 13.02 bar

3. Pressure ratio: 
> r<sub>p</sub> = $$\frac{P_2}{P_1}$$ = $$\frac{13.02\text{ bar}}{3.37\text{ bar}}$$ = 3.491

**R-1234yf State Table**

![R-1234yf State Table]({{ "/assets/images/thermo-portfolio-table-1.png" | relative_url }}){: .inline-image style="width: 100%; max-width: 900px; height: auto;"}

**Calculations for R-1234yf Performance Quantities**

1. Refrigeration effect:
> q<sub>e</sub> = h<sub>1</sub> - h<sub>4</sub> = 366.52 kJ/kg - 269.85 kJ/kg = 96.67 kJ/kg

2. Required refrigerant mass flow rate, using $\dot{Q}_e$ = 6.50 kW:
> $\dot{Q}_e$ = ($\dot{m}$)(q<sub>e</sub>) --> $\dot{m}$ = $$\frac{\dot{Q}_e}{q_e}$$ = $$\frac{6.50\text{ kW}}{96.67\text{ kJ/kg}}$$ = 0.06734 kg/s

3. Compressor power:
> $\dot{W}_c$ = ($\dot{m}$)(h<sub>2</sub> - h<sub>1</sub>) = 0.06724 kg/s (395.944 kJ/kg - 366.52 kJ/kg) = 1.9784 kW

4. Cooling COP:
> COP<sub>R</sub> = $$\frac{\dot{Q}_e}{\dot{W}_c}$$ = $$\frac{6.50\text{ kW}}{1.9784\text{ kW}}$$ = 3.285

5. Condenser heat-rejection rate:
> $\dot{Q}_c$ = $\dot{Q}_e$ + $\dot{W}_c$ = 6.50 kW + 1.9784 kW = 8.478 kW

6. Compressor inlet volumetric flow rate
> $\dot{V}_1$ = ($\dot{m}$)(v<sub>1</sub>) = (0.06724 kg/s)(0.0482 m<sup>3</sup>/kg) = 0.003241 m<sup>3</sup>/s

**Comparison of R-134a and R-1234yf Performance Quantities**

![Baseline Comparison Table]({{ "/assets/images/thermo-portfolio-table-2.png" | relative_url }}){: .inline-image style="width: 100%; max-width: 900px; height: auto;"}

Specific Comparisons from R-134a to R-1234yf:

1. Percent change in refrigerant mass flow rate:
> $$\frac{\left\lvert 0.06724 - 0.05031 \right\rvert}{0.05031}$$ = 0.3365 --> 33.65% increase

2. Percent change in compressor inlet volumetric flow rate:
> $\dot{V}_{1,124a}$ = 10.19 m<sup>3</sup>/hr $\cdot$ $$\frac{1\text{ hr}}{3600\text{ sec}}$$ = 0.002831 m<sup>3</sup>/s
> 
> $$\frac{\left\lvert 0.003241 - 0.002831 \right\rvert}{0.002831}$$ = 0.14497 --> 14.50% increase

3. Change in compressor displacement to maintain same cooling capacity assuming no change in compressor speed nor volumetric efficiency:
> $\dot{V}_1$ = ($\eta_v$)(V<sub>d</sub>)(N)
> 
> $$\frac{V_{d,yf}}{V_{d,134a}}$$ = $$\frac{\dot{V}_{1,yf}}{\dot{V}_{1,134a}}$$ = $$\frac{0.003241}{0.00283}$$ = 1.145
> 
> V<sub>d,yf</sub> = 1.145V<sub>d,134a</sub>

4. Percent change in compressor power:
> $\dot{W}_{c,o}$ = 1.79 kW
> 
> $$\frac{\left\lvert 1.9784 - 1.79 \right\rvert}{1.79}$$ = 0.1053 --> 10.53% increase

5. Percent change in cooling COP:
> COP<sub>R,o</sub> = 3.63
>
> $$\frac{\left\lvert 3.285 - 3.63 \right\rvert}{3.63}$$ = 0.0949 --> 9.49% decrease

6. Percent change in condenser heat-rejection rate:
> $\dot{Q}_{c,o}$ = 8.29 kW
> 
> $$\frac{\left\lvert 8.478 - 8.29 \right\rvert}{8.29}$$ = 0.0227 --> 2.27% increase

7. Changes in operating pressure:
> Original (R-124a): P<sub>1,o</sub> = P<sub>4,o</sub> = P<sub>sat,o</sub>(5˚C) = 3.626 bar
>
> New (R-1234yf): P<sub>1</sub> = P<sub>4</sub> = P<sub>sat</sub>(5˚C) = 3.37 bar
> 
> Original (R-124a): P<sub>2,o</sub> = P<sub>3,o</sub> = P<sub>sat,o</sub>(50˚C) = 13.189 bar
>
> New (R-1234yf): P<sub>2</sub> = P<sub>3</sub> = P<sub>sat</sub>(50˚C) = 13.02 bar

**Discussion of changes required to convert system**
> Based on the calculations for a new automobile air-conditioning system using R-1234yf in place of R-134a, it is observed from their respective COP values that the system using R-1234yf is less efficient than that using R-134a. In order to properly convert this system, the expansion valve would need to be able to accommodate for R-1234yf's higher mass flow rate of refrigerant. Additionally, the compressor would need to be adjusted to accommodate both R-1234yf's higher power required for the compressor and its higher volumetric flow rate into the compressor.
