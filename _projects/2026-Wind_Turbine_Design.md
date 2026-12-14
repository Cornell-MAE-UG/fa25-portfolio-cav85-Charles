---
layout: project
title: "Wind Turbine Design"
description: Designed a wind turbine blade using NACA 6412 
technologies: ANSYS, MATLAB, LabVIEW, Fusion 360, Wind Tunnel
image: /assets/images/wind_turbine.jpg
---

# Small-Scale Wind Turbine Blade Design

*MAE 4272 | Cornell University | Fall 2026*

### Project Overview

The objective of this project was to design, manufacture, and experimentally evaluate a small-scale wind turbine blade to maximize long-term power extraction under a given wind speed distribution. Using a Weibull probability distribution, our team identified 4.78 m/s as the most probable wind speed and designed our blades around these operating conditions. The design also needed to satisfy geometric, manufacturing, and rotational speed constraints to ensure compatibility with Cornell’s Big Blue wind tunnel.

### Design Process

Our team evaluated the geometry and experimental performance of eight existing blade designs to establish a baseline. We selected a blade incorporating spanwise twist, taper, and a cambered airfoil due to its favorable aerodynamic characteristics and consistent power production across a broad range of rotational speeds. Using aerodynamic theory and lift-to-drag ratio comparisons, we replaced the original NACA 4412 airfoil with a NACA 6412 airfoil, increasing the maximum camber by 50% while maintaining the original span, twist, and taper. We hypothesized that this modification would improve rotor torque and power output.

<figure style="text-align: center;">
  <img src="/fa25-portfolio-cav85-Charles/assets/images/cad_blades_ 6412.png" width="200">
  <figcaption><b>Figure 1:</b> CAD model comparison of 6412 and 4412 NACA airfoil cross-sections.</figcaption>
</figure>

### Experimental Testing and Results

The redesigned blades were 3D printed and experimentally tested in the Big Blue wind tunnel at five wind speeds ranging from 3 to 6 m/s. Using LabVIEW and a torque braking system, we collected shaft power, rotational speed, and wind velocity data to generate experimental power curves. Our design achieved a maximum shaft power of **1.08 W at approximately 1,717 RPM** and demonstrated a **5.3% increase in measured peak power** compared to the baseline blade at similar wind speeds. Although the results supported our initial hypothesis, variations in wind velocity highlighted the need for more controlled testing to conclusively determine the aerodynamic benefits of increased camber.

<figure style="text-align: center;">
  <img src="/fa25-portfolio-cav85-Charles/assets/images/big_blue.jpeg" width="200">
  <figcaption><b>Figure 2:</b> Setup for blade testing using wind tunnel: Big Blue.</figcaption>
</figure>

<figure style="text-align: center;">
  <img src="/fa25-portfolio-cav85-Charles/assets/images/power_curves_6412.png" width="200">
  <figcaption><b>Figure 3:</b> Power curves for each tested velocity.</figcaption>
</figure> 

### My Contribution

My contributions primarily focused on computational modeling and performance analysis. I used MATLAB to analyze blade stresses, calculate theoretical torque values, and independently generate power curves from experimental data to verify the team's results. Following the completion of our blade design, I also conducted additional simulations in ANSYS to further evaluate the design. Through this project, I gained practical experience integrating theoretical calculations, computational analysis, and experimental data to assess wind turbine performance.