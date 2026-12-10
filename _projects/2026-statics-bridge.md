---
layout: project
title: Bridge Truss Design
description: with uniformly distributed load
technologies:
  - spreadsheet
featured: false   # change to true to always show this project on your home page
image: /assets/images/fig4_1.png
imagealt: Warren truss under a uniformly distributed pedestrian load
---



# Setup
The design specifications are as follows:
- Bridge span $L = 12 \text{ m}$
- Truss height $H:[2.0,3.0] \text{ m}$
- Bridge width $2.0 \text{ m}$
-  Uniformly distributed pedestrian load $w$ with maximum total vertical load $w_{\text{eff}}=30 \text{ kN}$
- Maximum allowable vertical deflection $\delta=25 \text{ mm}$
- Supports: Pin and roller
- Structural configuration: Planar, pin-jointed truss
- Symmetric about center
- Symmetric between two longitudinal trusses

Assumptions:
- Idealized pin joints
- Idealized two-force members, all self-weight carried by joints
- Distributed load is only carried by joints

Design choices:
- All members have the same cross sectional area
- Members are made of structural steel
- Warren truss with three (3) panels
- Cylindrical members

# Meeting Design Specifications
## (1/2) Internal Load Requirement

Explanation of cases (see below):
- **Case 0**: The only external load is $w$.
- **Case EG**: Self-weights of members connected to E and G act as a combined point load at E and G, respectively. 
- **Case F**: Analogous to Case EG.
- **Case BC**: Analogous to Case EG.

Using superposition, the internal loads found in each case will be summed to find total internal loads, i.e. $$T_{i}=T_{i,\text{ Case 0}}+T_{i,\text{ Case EG}}+T_{i,\text{ Case F}}+T_{i,\text{ Case BC}}.$$

**Fig. 1. Given conditions.**

![Warren truss under a uniformly distributed pedestrian load]({{ "/assets/images/fig1.png" | relative_url }})

We can write the point loads in terms of self-weights and simplify due to symmetry:

$$\begin{array}{l}
F_{EG}=\frac{1}{2}(W_{AE}+W_{BE}+W_{EF})
\\ F_{F}=\frac{1}{2}(W_{EF}+W_{BF}+W_{CF}+W_{FG})=W_{EF}+W_{BF}
\\ F_{BC}=\frac{1}{2}(W_{AB}+W_{BE}+W_{BF}+W_{BC}).
\end{array}$$

Using $W_{i}=\rho V_{i}g=\rho g AL_{i}$, a formula was written for the self-weight $W_{i}$ of each member and the area $A$ was initially guessed to be $1 \text{ m}^2$.

**Fig. 2. Overall free body diagrams.**

![Warren truss load cases with nodal forces and support reactions]({{ "/assets/images/fig2.png" | relative_url }})

Taking ${} \sum \ \vec{F}\cdot \hat{\imath}= 0$ for all four cases, we find all horizontal reactions at $A$ are zero.

Taking ${} \sum \ \vec{F}\cdot \hat{\jmath}= 0$ for all four cases, we find:
$$\displaylines{
R_{0}=\frac{w_{\text{eff}}}{2} \quad \quad \quad R_{EG}=F_{EG} \quad \quad \quad R_{F}=\frac{F_{F}}{2}\quad \quad \quad R_{BC}=F_{BC}.
}$$

**Fig. 3. Case 0, joint A analysis.**

![Free-body diagram of joint A, showing the reaction, load, and member forces]({{ "/assets/images/fig3.png" | relative_url }})

All joints in all cases can be analyzed in the manner shown in Fig. 3, the method of joints, taking into account different loading conditions. 

Internal loads $T_{i}$ were solved for in terms of $w,F_{EG},F_{F},F_{BC}$ via method of joints, and the formulas for $T_{i}$ and their corresponding normal stresses $\sigma_{i}$ input into a spreadsheet with one table for each case. As of now, the area $A= 1 \text{ m}^2$ is still a guess, so the values $T_{i}$, $\sigma_{i}$ are placeholders. 

**Fig. 4. Empty table of $T_{i}$, $\sigma_{i}$, all cases.**

**Case ____**

|  Member   |  $T \text{ (N)}$   |  $T_x \text{ (N)}$   |   $T_{y}\text{ (N)}$  | $\sigma_{i} \left(\frac{\text{N}}{\text{m}^2}\right)$  |
| :---: | :---: | :---: | :---: | :---: |
|  **AB**   |     |  ———   |  ———  |   |
|  **BC**   |     |  ———   |   ———  |   |
|  **EF**   |     |  ———   |  ———   |   |
|  **AE**   |     |     |     |   |
|  **BE**   |     |     |     |   |
|  **BF**   |     |     |     |   |


Accounting for safety:
$$
\begin{array}{l}
\sigma_{\text{allowed}}=\displaystyle{\frac{\sigma_{\text{fail}}}{\text{FoS}}}=\displaystyle{\frac{250 \text{ MPa}}{2.0}}=125 \text{ MPa}
\end{array}
$$

Changing the spreadsheet boxes containing the values for $A,H,\rho,\sigma_{\text{fail}}$ allows quick comparison of the weight of the truss for different materials and dimensions. The maximum stress is picked from largest value of the absolute values of the $\sigma_i$ column. My manual process for minimizing weight was as follows:
1. Choose the material and input $\rho,\sigma_{\text{fail}}$.
2. Choose height $H=2.0 \text{ m}$.
3. Decrease $A$ until $\sigma_{\text{max}}=\sigma_{\text{allowed}}$.
4. Record $A$.
5. Increase $H$.
6. Decrease $A$ until $\sigma_{\text{max}}=\sigma_{\text{allowed}}$.
7. Repeat steps 5-6 until $H=3.0 \text{ m}$.

The smallest $A$ recorded is the minimum cross sectional area I found for the members based on stress analysis. I found
$$A=0.000108 \text{ m}^2.$$

**Fig. 5. Final table of $T_{i}$, $\sigma_{i}$ choosing $A=0.000108 \text{ m}^2$**.

|  $\\ \textbf{Member}$   |  $\\ T \text{ (N)} \quad$   |  $\sigma \ \left(\frac{\text{N}}{\text{m}^2}\right) \quad$  |
| :---: | ---: | ---: |
|  **AB**   |  $6761.11$   |  $62546288.07$   |
|  **BC**   |  $13512.22$   |  $125000000.00$   |
|  **EF**   |   $-13491.11$  |  $-124804719.87$   |
|  **AE**   |  $-12188.77$   |  $-112756924.36$   |
|  **BE**   |   $12132.67$  | $112756924.36$   |
|  **BF**   |  $-38.06$   |  $-352046.27$   |



## (2/2) Vertical Deflection Requirement

I calculated the vertical deflection for E,B,F, which also accounts for C,G due to symmetry. A and D do not deflect because they are supported.

The unit load method solves for deflection at the joint and in the direction where the unit load is applied via
$$
\delta_{\text{joint}}=\sum\limits_{i=1}^{n} \ \frac{T_{i}k_{i}L_{i}}{E_{i}A_{i}}=\sum\limits_{i=1}^{n}\frac{T_{i}k_{i}L_{i}}{EA_{i}}
$$
where
- ${} T: {}$ internal tension
- $k:$ "internal load" in each unit load case
- $L:$ member length
- $E:$ Young's modulus
- $A:$ member cross sectional area

Hence I simply plugged in all of these known values and compared which unit load case gave the maximum deflection value.



**Fig. 6. Unit load method FBDs for three possible locations of deflection.**

![Unit-load diagrams at joints E, B, and F for the deflection calculations]({{ "/assets/images/fig4_1.png" | relative_url }})

![Unit-load diagrams with support reactions for the E, B, and F deflection cases]({{ "/assets/images/fig4_2.png" | relative_url }})

Same as before, the horizontal reactions are zero.

Taking $\sum \ \vec{F}\cdot \hat{\jmath}= 0$ and ${} \sum \vec{M}\cdot \hat{k}$ for all three we find the left vertical reactions:

$$
R_{(E,G),l}=\frac{5}{6} \quad \quad \quad R_{(B,C),l}=\frac{2}{3} \quad \quad \quad R_{\delta F}=\frac{1}{2}
$$



The truss with these loadings can again be analyzed using method of joints shown in Fig. 3. 




**Fig. 7. Tables solving for deflection.** 

![Table of member forces and unit-load contributions used to calculate deflection]({{ "/assets/images/fig7.png" | relative_url }})

Maximum magnitude of deflection: $\delta_{\text{max}}=0.0118 \text{ m}$.

This satisfies the design specification:

$$\displaylines{
\delta_{\text{fail}}=0.025 \text{ m} \quad \quad \text{FoS}=2.0
\\ \delta_{\text{allowed}}= \frac{\delta_{\text{fail}}}{\text{FoS}}=0.0125 \text{ m}
\\[8px] \delta_{\text{max}}\leq\delta_{\text{allowed}} \quad✓
}$$

Hence, the limiting specification is internal tension and not truss deflection.

## Solving cross section dimensions & weight

$$\displaylines{
A=0.000108 \text{ m}^2=\pi r^2
\\ r=\sqrt{ \frac{A}{\pi} } = 0.00587 \text{ m} = 0.587 \text{ cm}
}$$

$$\displaylines{
m_{\text{truss}}=\sum\limits_{i=1}^{n} \ \rho AL_{i}=19.4 \text{ kg}
}$$

This is the mass of one truss. The bridge has two trusses total, one on either side.
$$m_{\text{bridge}}=38.8 \text{ kg}$$


# Final Design

**Fig. 8. Final design with dimensions.**

![fig8]({{ "/assets/images/fig8.png" | relative_url }})

$$A=1.08 \text{ cm}^2 \quad \quad r= 0.587 \text{ cm} \quad \quad m = 38.8 \text{ kg} \quad \quad \text{width}=2.0 \text{ m}$$


# Next steps

This is the minimum area and weight found assuming an idealized truss. In reality, this truss will bend due to the members' self-weight, and real joints are not idealized pins, so joints will additionally contribute bending moment. The conclusion is that steel is incredibly strong in tension for requiring so slim a member to support dozens of pedestrians. I would recommend doing further analysis factoring in bending and buckling for precaution.

# References

Unit Load Method: [https://www.youtube.com/watch?v=YukBzM74a1Q](https://www.youtube.com/watch?v=YukBzM74a1Q)
