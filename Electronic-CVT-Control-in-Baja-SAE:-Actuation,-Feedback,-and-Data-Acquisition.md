
# CVTs in Baja SAE: Why We Use Them and Why We Control Them Electronically

In Baja, we have to make the most of the engine we have. The same car needs to accelerate, climb hills, pull a sled, and run through an endurance course. Those jobs put very different demands on the drivetrain. A transmission lets us change how the engine's power reaches the wheels, and a CVT is a practical way to do that without adding a conventional shifting gearbox.

## 1. Why a transmission is essential

The basic problem is that the engine and wheels need to run at different speeds. An engine has a minimum speed below which it stalls (turns off), and its power output changes with RPM. The wheels need to go from stopped to full speed.

Reduction connects those requirements:

- **More reduction:** lower wheel speed, higher wheel torque. This helps with initial launch, climbing up hills, and pulling.
- **Less reduction:** higher wheel speed for the same engine RPM. This lets the car carry speed once it's moving.

For example, an ideal 3:1 reduction gives three times the torque at one-third the speed, trading speed for torque. No transmission is 100% efficient, losses reduce the power that reaches the output.

One fixed ratio only works well over a limited range. In theory, there is only one peak power RPM and any given ratio is best only for one specific speed. How close to "perfect" you want to be is up to the designer. Changing ratios lets us keep the engine near peak power as the car speeds up or the load changes. A method to disengage the drive at a stop so the engine can keep running is also necessary. A mechanical CVT's engagement mechanism can handle that clutching function. [1, 3]

<img width="700" height="394" alt="image_2026-11-05_101456682" src="https://github.com/user-attachments/assets/a42a23b8-353c-49b5-acbd-666711acadac" />

## 2. Why a CVT makes sense for Baja

A belt CVT has a primary pulley connected to the engine and a secondary connected to the gearbox. Each pulley has two conical faces called sheaves. Moving a sheave changes the radius where the belt rides.

At launch, the belt sits low on the primary and high on the secondary, giving more reduction. As we shift out, the primary belt radius increases and the secondary radius decreases. This lets vehicle speed increase while engine RPM stays relatively constant. [1]

Compared with the alternatives:

| Transmission | What it provides | Costs |
| --- | --- | --- |
| Manual | Efficient gear drive and direct ratio selection | Clutch operation, shifting hardware, and driver workload. Not humanly possible given the sudden shock loads a Baja car might see. |
| Conventional automatic | Automatic gear selection | Torque converter, clutch packs, and hydraulic controls. Overkill complexity and weight, and not robust enough to survive off roading. |
| Belt CVT | Continuous automatic ratio changes with simple hardware | Belt losses, heat, wear, and tuning |

Note: A CVT is also an automatic transmission. 

For Baja, simplicity and serviceability matter. A belt CVT avoids a separate gear-selection mechanism, shifts without driver input, and uses a replaceable belt. Companies like CVTech and Gaged provide established starting points that allow teams to just plug and play. [1, 2] Keeping the pulleys aligned, the belt cool, and the clamping force appropriate is what makes that setup reliable.

<img width="577" height="378" alt="image_2026-11-05_101553530" src="https://github.com/user-attachments/assets/0eac40b0-6388-4e2f-8dec-5f1427f1f606" />

## 3. The efficiency tradeoff

A belt CVT transmits torque through friction between the belt and sheaves. Belt deformation and sliding consume power and generate heat, even when the belt isn't visibly slipping. A geared transmission avoids those belt-specific losses. [11]

Using **95% for a geared transmission and 85% for a belt CVT** as a round-number comparison, 10 kW going in becomes 9.5 kW versus 8.5 kW coming out. The EPA uses 95% as a manual-transmission modeling assumption; 85% is our example CVT operating point. Actual efficiency changes with operating conditions. [10]

## 4. Why mechanical tuning takes time

A mechanical CVT controls itself through a balance of forces. The primary responds to engine speed through flyweights, while the secondary responds to transmitted torque through its spring and helix. [3]

<img width="700" height="394" alt="image_2026-11-05_101652369" src="https://github.com/user-attachments/assets/0d7ad105-4156-4c59-97ca-456f8bce7730" />

The main tuning parameters are:

- **Primary spring stiffness and preload:** affect engagement and resistance to shifting.
- **Flyweight mass and mass distribution:** determine the force and leverage available as RPM increases.
- **Ramp profile:** determines how that force changes through the shift.
- **Secondary spring and helix:** affect belt clamping and backshifting under load.

All of these factors interact and have cross-coupling; fixing engagement can change the shift response somewhere else. Spring and ramp changes require taking the clutch apart. [12] Every hardware change then needs another test.

UCLA's CVT modeling work addresses this directly: understand the force balance so tuning becomes more systematic. [3]

## 5. What our electronic actuation changes

At UCLA, we use a motor-driven ball screw to move the primary's movable sheave. Motor rotation produces linear movement, and position feedback lets the controller track the actuator. [4, 5]

<img width="700" height="394" alt="image_2026-11-05_101831281" src="https://github.com/user-attachments/assets/70aec821-65c6-4d4c-9df3-46f9d25687c3" />


This moves much of the tuning into software. We can change the target RPM, controller gains, shift-speed limits, and operating maps without swapping springs or flyweights, and procedures that normally take 30+ minutes become as simple as uploading new PID constants. [7],[8]

## 6. Different behavior for different events

Electronic control lets us develop strategies around the event that otherwise would not be possible with a mechanical transmission, as it is strictly forbidden to mechanically alter the car after it has passed technical inspection. Thus, having a transmission whose behavior can be controlled via software provides a whole new level of controlled customizability. 

- **Acceleration:** hold the engine near peak power.
- **Sled pull:** maintain useful wheel torque as resistance increases, while avoiding bogging and excessive wheelspin.
- **Endurance:** balance response, belt temperature, and recovery after obstacles.

A torque-targeting strategy needs measured or estimated torque, plus an understanding of the available traction. Software gives us control over the response within the hardware's ratio and force limits.

## 7. Better testing and system identification

System identification means applying a known input and measuring the response. Electronic actuation makes that much easier: we can command an actuator movement, record what happens, and repeat it under different loads.

Useful DAQ channels include actuator position, velocity, and current; both shaft RPMs; input and output torque; and temperature. Together, these provide the operating ratio, response delay, and efficiency.

UCLA's secondary-load experiments demonstrate why measured resistance belongs in the tuning model. [9] With repeatable actuator commands, we go further: identify the system, compare control settings, and use data analysis to justify why one tune works better using the graphs of engine RPM over time. 

## References

1. CVTech-IBC. [Our range of products: How it works](https://cvtech-ibc.com/home/our-products/our-range-of-products/).

2. Gaged Engineering. [GX9 CVT System](https://www.gagedengineering.com/gx9-systems/).

3. Anderson, Brendon. [Analysis and Tuning of a Flyweight-Actuated Continuously Variable Transmission](https://brendon-anderson.github.io/files/projects/cvt_tuning.pdf). Bruin Racing, Baja SAE at UCLA, February 4, 2017. See also *Steady-State Analysis and Computational Tuning of a Flyweight-Actuated Continuously Variable Transmission*, June 22, 2017, supplied team report `CVT_Report_V3.pdf`.

4. Bruin Racing Baja. [ECVT-Control: Model 19 and Model 20 documentation](https://github.com/Bruin-Racing-Baja/ECVT-Control#model-20).

5. Hadidi, Alex. [Custom Linear Actuator - Bruin Racing Baja SAE](https://ahadidi.github.io/actuator.html).

6. Rufer, Simon. *Mathematical Determination of Actuating Forces*. July 15, 2017. UCLA team report, supplied in the UCLA CVT BIBLE archive as `ECVT_actuatingForceNumericalAnalysis_V1.pdf`.

7. Hardy, Alec William; Bernick, Jessalyn Leora Ann; Capdevila, Nicholas Esteban; and Perry, Tristan Charles. [Electronic CVT - Controls](https://digitalcommons.calpoly.edu/mesp/500/). California Polytechnic State University, San Luis Obispo, July 2019.

8. Connel, Tyler Lee; Antes, Will Daniel; Balboni, Matt Stephen; Colard, Benjamin James; and Finburgh, Julian Edward. [Baja SAE eCVT Mechanical Design](https://digitalcommons.calpoly.edu/mesp/501/). California Polytechnic State University, San Luis Obispo, August 2019.

9. Kim, SeJun; Rufer, Simon; and Lim, He Kai. *Experimental Determination of Resistive Torque Load on CVT Secondary Pulley*. Brendon Anderson, student research advisor. Bruin Racing, Baja SAE, UCLA, April 6, 2017. Supplied UCLA CVT BIBLE team report.

10. Nam, Edward K., and Giannelli, Robert. [Fuel Consumption Modeling of Conventional and Advanced Technology Vehicles in the Physical Emission Rate Estimator (PERE)](https://nepis.epa.gov/Exe/ZyPURL.cgi?Dockey=P1001D6I.TXT). U.S. EPA, draft technical report EPA420-P-05-001, February 2005, “Transmissions: Efficiency.”

11. Chen, T. F., and Sung, C. K. [Design considerations for improving transmission efficiency of the rubber V-belt CVT](https://www.inderscience.com/info/e_inarticle.php?artid=5195). *International Journal of Vehicle Design*, 24(4), 320-333, 2000. DOI: 10.1504/IJVD.2000.005195.

12. Dalton Industries. [DUV PRX-21 clutch kit installation and tuning guide](https://daltonindustries.com/images/catalog/DUV%20PRX21%20new%20includes%20others%281%29.pdf).

*AI acknowledgement: assisted with research and outlining.*

