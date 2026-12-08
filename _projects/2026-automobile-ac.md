---
layout: project
title: Automobile Air-Conditioning Refrigerant Conversion
description: Vapor-compression cycle analysis for an R-134a to R-1234yf conversion at fixed cooling capacity.
technologies:
  - Thermodynamics
  - Refrigeration
featured: true
image: /assets/images/automobile-ac-cycle.svg
imagealt: Refrigerant circulates through the compressor, condenser, expansion valve, and evaporator in that order.
---

This project compares two refrigerants for an automobile air-conditioning system delivering 6.50 kW of cooling. Both cycles operate at an evaporator saturation temperature of 5 °C and a condenser saturation temperature of 50 °C. The compressor isentropic efficiency is 0.75.

The analysis assumes steady operation, negligible pressure losses and changes in kinetic and potential energy, saturated vapor at the compressor inlet, saturated liquid at the condenser outlet, and isenthalpic throttling.

## A. Operating pressures

The workbook's saturated-temperature table gives 3.73075 bar absolute at 5 °C and 13.023 bar absolute at 50 °C. Both temperatures appear explicitly in the table. The compressor pressure ratio is 13.023 / 3.73075 = **3.491**, compared with 3.64 for R-134a.

## B. Cycle states

| State | Pressure (bar abs.) | Temperature and phase | Enthalpy (kJ/kg) | Additional properties |
| --- | ---: | --- | ---: | --- |
| 1 · Compressor inlet | 3.73075 | 5 °C, saturated vapor | 366.52 | s₁ = 1.5987 kJ/(kg·K), v₁ = 0.048235 m³/kg |
| 2s · Isentropic discharge | 13.023 | 50 °C, two-phase mixture | 388.59 | s₂ₛ = 1.5987 kJ/(kg·K), x₂ₛ = 0.9722 |
| 2 · Actual discharge | 13.023 | ≈53.2 °C, superheated vapor | 395.94 | |
| 3 · Condenser outlet | 13.023 | 50 °C, saturated liquid | 269.85 | |
| 4 · Expansion-valve outlet | 3.73075 | 5 °C, two-phase mixture | 269.85 | x₄ = 0.3959 |

**Compressor inlet and condenser outlet.** Read h₁, s₁, and v₁ from the saturated-vapor columns at 5 °C. Read h₃ from the saturated-liquid column at 50 °C.

**Throttling.** The valve preserves enthalpy, so h₄ = h₃ = 269.85 kJ/kg. At 5 °C, h_f = 206.51 kJ/kg and h_g = 366.52 kJ/kg. Interpolating within the two-phase region gives x₄ = (269.85 − 206.51) / (366.52 − 206.51) = **0.3959**.

**Isentropic discharge.** At 50 °C, s_f = 1.2312 and s_g = 1.6092 kJ/(kg·K). The inlet entropy of 1.5987 kJ/(kg·K) lies between these limits, placing state 2s inside the saturation dome. The quality is x₂ₛ = (1.5987 − 1.2312) / (1.6092 − 1.2312) = 0.9722. With h_g = 391.98 kJ/kg at 50 °C, the enthalpy is h₂ₛ = 269.85 + 0.972222(391.98 − 269.85) = **388.59 kJ/kg**.

**Actual discharge.** Applying the compressor efficiency gives h₂ = 366.52 + (388.5875 − 366.52)/0.75 = **395.94 kJ/kg**. This exceeds the saturated-vapor enthalpy of 391.98 kJ/kg, so the discharge is superheated.

**Discharge temperature interpolation.** The superheated table gives h = 392.00 and 398.30 kJ/kg at 50 and 55 °C for 13 bar. The 14-bar column starts at 55 °C, above its saturation temperature. First interpolate the 55 °C enthalpy to 13.023 bar using the 13- and 14-bar entries, 398.30 and 395.80 kJ/kg:

- h(55 °C, 13.023 bar) = 398.30 + [(13.023 − 13)/(14 − 13)](395.80 − 398.30) = 398.2425 kJ/kg.
- At 13.023 bar, interpolate between saturated vapor at 50 °C and superheated vapor at 55 °C. T₂ ≈ 50 + [(395.9433 − 391.98)/(398.2425 − 391.98)](55 − 50) = **53.2 °C**.

## C. System performance

| Quantity | R-1234yf calculation |
| --- | --- |
| Refrigeration effect | qₑ = 366.52 − 269.85 = 96.67 kJ/kg |
| Refrigerant mass flow | ṁ = 6.50 kJ/s ÷ 96.67 kJ/kg = 0.06724 kg/s |
| Compressor power transferred to refrigerant | Ẇ꜀ = (0.067239 kg/s)(395.9433 − 366.52 kJ/kg) = 1.978 kW |
| Cooling COP | 6.50 kW ÷ 1.9784 kW = 3.285 |
| Condenser heat rejection | Q̇꜀ = 6.50 + 1.9784 = 8.478 kW |
| Compressor inlet volume flow | V̇₁ = (0.067239 kg/s)(0.048235 m³/kg) = 0.003243 m³/s = 11.676 m³/h |

## D. Conversion comparison

| Quantity | R-134a | R-1234yf | Change |
| --- | ---: | ---: | ---: |
| Evaporator pressure (bar abs.) | 3.626 | 3.73075 | +0.10475 bar (+2.9%) |
| Condenser pressure (bar abs.) | 13.189 | 13.023 | −0.166 bar (−1.3%) |
| Compressor pressure ratio | 3.64 | 3.491 | −4.1% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.2% |
| Refrigerant mass flow (kg/s) | 0.05031 | 0.06724 | +33.6% |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.94 | See note below |
| Compressor power (kW) | 1.79 | 1.978 | +0.188 kW (+10.5%) |
| Cooling COP | 3.63 | 3.285 | −0.345 (−9.5%) |
| Condenser heat rejection (kW) | 8.29 | 8.478 | +0.188 kW (+2.3%) |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.676 | +14.6% |

Percent changes use 100 × (R-1234yf value − R-134a value) / R-134a value, with R-134a values as reported in the assignment. For example, the mass-flow change is 100 × (0.067239 − 0.05031)/0.05031 = 33.6%, and the inlet volume-flow change is 100 × (11.67579 − 10.19)/10.19 = 14.6%. Absolute enthalpies depend on the property tables’ reference conventions. Compressor power uses the enthalpy rise within each refrigerant's own cycle.

At equal rotational speed and volumetric efficiency, V̇₁ = ηᵥV_dN gives a displacement ratio of 11.67579 / 10.19 = **1.146**. The R-1234yf system therefore needs approximately **14.6% more compressor displacement** to deliver the same cooling capacity under those assumptions. Its smaller refrigeration effect requires 33.6% more mass flow, while its smaller suction specific volume partially offsets the increase in inlet volume flow.

The expansion valve needs to pass that higher mass flow across a smaller pressure drop. The condenser-to-evaporator pressure difference falls from 9.563 to 9.292 bar, and the liquid properties also change. These effects warrant checking the valve's capacity and calibration for R-1234yf. The added compressor power raises condenser heat rejection by the same amount because the evaporator load is fixed.

*Sources: MAE 2210 assignment handout for design conditions and R-134a baseline. Course R-1234yf workbook, Temperature Table, for saturation data at 5 and 50 °C, and course R-1234yf superheated-vapor tables for the discharge-temperature estimate.*
