2D Unsteady Diffusion of Pollutant in a Water Body using FDM
->Project Overview
This project focuses on analysing the time-dependent spread of a pollutant in a 2D water body using the diffusion equation and solving it numerically using the Finite Difference Method (FDM) in MATLAB.
The pollutant concentration distribution is obtained when:
• Mass conservation is satisfied
• Diffusion process follows Fick’s Law
• Concentration varies with time and space
This project demonstrates how numerical methods and grid-based computation can be used to analyse unsteady transport phenomena efficiently.
->Objective
The main objectives of this project are:
• To understand 2D diffusion process
• To apply Fick’s Second Law
• To convert PDE into finite difference form
• To simulate pollutant spread in water
• To visualize concentration variation with time
• To analyse transient behavior
->Problem Description
A pollutant is introduced in a 2D rectangular water body.
The system consists of:
• A uniform grid (x–y plane)
• Initial localized pollutant source
• Diffusion in both directions
Assumptions:
• No chemical reaction
• No flow (pure diffusion)
• Constant diffusion coefficient
->Mathematical Formulation
Governing Equation (2D Diffusion Equation)
$$
\frac{\partial C}{\partial t} =
D \left( \frac{\partial^2 C}{\partial x^2} + \frac{\partial^2 C}{\partial y^2} \right)
$$
->Finite Difference Formulation
Time derivative:
$$
\frac{\partial C}{\partial t} =
\frac{C_{i,j}^{n+1} - C_{i,j}^n}{\Delta t}
$$
Space derivatives:
$$
\frac{\partial^2 C}{\partial x^2} =
\frac{C_{i+1,j}^n - 2C_{i,j}^n + C_{i-1,j}^n}{\Delta x^2}
$$

$$
\frac{\partial^2 C}{\partial y^2} =
\frac{C_{i,j+1}^n - 2C_{i,j}^n + C_{i,j-1}^n}{\Delta y^2}
$$
->Final Discretized Equation
$$
C_{i,j}^{n+1} =
C_{i,j}^n +
\lambda_x (C_{i+1,j}^n - 2C_{i,j}^n + C_{i-1,j}^n) +
\lambda_y (C_{i,j+1}^n - 2C_{i,j}^n + C_{i,j-1}^n)
$$
->Stability Condition
$$
\lambda_x + \lambda_y \leq 0.5
$$
->Initial Condition
$$
C(x,y,0) =
\begin{cases}
C_0 & \text{at source location} \\
0 & \text{elsewhere}
\end{cases}
$$

->Boundary Conditions
• Edges have zero concentration OR insulated boundaries
• Can assume:
C=0at boundariesC = 0 \quad \text{at boundaries}C=0at boundaries 
->Methodology
1.	Define grid size (x, y) 
2.	Set initial pollutant location 
3.	Apply boundary conditions 
4.	Use FDM equation 
5.	Iterate over time 
6.	Plot concentration distribution 
->Results
• Pollutant spreads gradually in all directions
• Peak concentration decreases over time
• System approaches uniform distribution
->Key Concepts Demonstrated
• Fick’s Second Law
• 2D diffusion
• Finite Difference Method
• Stability criteria
• Numerical simulation
->Engineering Significance
This model is useful in:
• Water pollution analysis
• Environmental engineering
• Chemical transport systems
• River and lake modeling
->Project Summary
This project demonstrates how 2D unsteady diffusion can be analysed using finite difference methods, providing insight into pollutant transport in water bodies.
