# On Controls Tuning and ECVTs in Baja SAE

On our ECE 180 rover we drive the TT motors by changing motor duty, and the feedback we get is wheel speed. On a Baja electronic continuously variable transmission (ECVT), we use a motor to move a pulley, and what we care about is whether the engine recovers. With the TT motor we can follow the command all the way from the Pi to the tire, which makes it a good place to start.

## Closing the loop on the rover

[![TT gearmotor with two motor leads, a yellow gearbox and a white output shaft](https://cdn-shop.adafruit.com/970x728/3777-00.jpg)](https://www.adafruit.com/product/3777)

For a wheel-speed controller we use a Raspberry Pi, one channel of an L298N bridge per TT motor and a slotted optical encoder. Connect the motor to the bridge outputs, give the bridge a motor supply and tie its ground to Pi ground. With the enable jumper on, hold one direction input low and pulse the other. A 30% pulse-width modulation (PWM) duty means on for 30% of the period, although what speed we get at that setting depends on the load. We feed the encoder pulses back to a 3.3 V-compatible Pi input, then try just one wheel with the car raised and check which channel counts. C and D on ours go with encoders 4 and 3, respectively. [1]

The wheel diameter is 5.08 cm and we get 20 ticks per revolution, about 0.8 cm of travel per tick. At the default 12 cm/s target we should see an edge every 67 ms. We calculate speed from the time between edges and check how old the last edge is. The code runs every 20 ms, so seeing no new edge for one update is just what we'd expect at that speed. [1]

At a given duty we can get quite different speeds in the air and on the floor. The little gearbox gives us torque at the cost of speed, but the motor still needs current to make that torque. If the battery sags when four motors try to start, all four can receive the commanded duty and still be slow to get moving. A robot arm holding a load out at full reach can run out of holding torque the same way. At its current limit, the motor has already supplied the torque available for the joint. [1], [2]

The part we find difficult about tuning our Baja car is getting the same conditions twice. It's similar to the robot car project, and really any controls system tuning, but it's especially bad on the dirt track. The throttle cable and pedal vibrate all the time, and driver behavior varies too, especially with off-roading. Send the same person back out with the same instructions and what are the odds they hit that rut the same way with their foot in exactly the same spot? Now say we changed a spring between those two runs and the second run felt better. How much did we actually learn about the spring?

## Why does the car need to shift at all?

On a bike, the sprocket and chain ratios connect our legs to the wheel. Starting uphill in the gear we rode down in takes considerable effort just to turn the pedal. Shifting down lets our legs turn faster while the wheel pushes harder against the ground. A Baja drivetrain makes the same trade.

Internal combustion engines rely on the momentum from one combustion cycle to get to the next one, and if the engine speed drops too low the engine will stall. Our belt CVT can release the belt at idle. Once the car is moving, an ideal 3:1 reduction gives us three times the torque at one-third the speed. That takes care of getting up the hill, while changing out of that ratio is what lets us go fast once we're over it. [3], [4]

The crux is that engines produce their maximum power over a limited range of speeds. Look at the restricted Kohler CH440. It makes 18.5 ft-lb at 2,400 revolutions per minute (RPM) but only 16.6 at 3,000. It seems backwards to aim for 3,000 until we consider that at the same vehicle speed we can use 25% more reduction with the engine turning that much faster. Then 16.6 × 1.25 is 20.75 on the same basis as the 18.5. We get more push at the tires. [5]

How close to peak power we want to be is up to the designer. According to that same sheet we're talking 9.5 hp at 3,000 RPM and 9.3 at 3,600. A few hundred RPM on that part of the curve costs relatively little power. Driving into a ditch and having to wait for the engine to pick up again is where the shift timing starts to matter. [5]

## Selecting the available ratios

Our continuously variable transmission (CVT) runs a belt around a primary pulley on the engine and a secondary pulley on the gearbox. Each pulley splits down the middle into two cone-shaped faces called sheaves. Move one face toward the other and the belt has to go farther out to fit between them. The pulley itself stays the same diameter the whole time. Table 1 follows one shift. [3]

| During a run | Primary belt radius | Secondary belt radius | What the driver gets |
| --- | --- | --- | --- |
| Launch | Small | Large | Lots of reduction to get the car moving |
| Shifting through the power band | Increasing | Decreasing | The car picks up speed with the engine sitting at about the same RPM |
| Full shift | Largest usable | Smallest usable | Out of pulley travel, so road speed and engine RPM rise together |

*Table 1. From launch to full shift, based on CVTech's explanation of belt travel [3].*

Say we want to do 5 m/s with a tire radius of 0.25 m. That's 191 RPM at the wheel. Put an 8:1 fixed gearbox in front of it and now we're looking for 1,528 RPM at the secondary. Our CVT needs to divide 3,000 by 1,528, or about 1.96:1. At 10 m/s it's 0.98:1. Both fit inside the 3.90:1 to 0.90:1 range Gaged lists for one GX9 setup. This is why teams buy from places like CVTech or Gaged. If we want more reduction for pulling and we also want to keep that top speed, custom pulley geometry lets us choose both ends. [3], [6]

Why use a CVT when a manual is more efficient? At 10 kW in, 95% through gears versus 85% through a belt is an entire kilowatt more at the output. The 95% is an EPA modeling assumption and we're using 85% as a belt comparison point. What we get on the car depends on belt bending, clamping and slip at that particular load. With a manual someone still has to pick a gear in the middle of a turn. With a conventional automatic we're trying to fit clutch packs, a torque converter and hydraulics in a single-seater. A mechanical CVT shifts by itself and we can carry a spare belt. [3], [7], [8]

## Mechanical and electronic backshifting

Take that ditch again. As the car loads up, the helix (a spiral ramp) and spring on the secondary squeeze its sheaves together. As engine RPM falls, the primary flyweights quit pushing so hard on their ramps and the primary spring can open the pulley. The belt goes back down the primary. We're backshifting, which gives us the extra reduction we need as the car slows. The question is how soon it happens. [4]

Primary spring stiffness and preload, flyweight mass and distribution, ramp shape, secondary spring and helix angle all affect that timing. Move some mass farther from a flyweight's pivot and it's a different tune even though the part weighs exactly what it did before. Swapping the primary spring means taking the clutch apart and putting it back together. And if that spring gets us the backshift we wanted, we still have to check launch because it's the very same spring the weights fight to grab the belt from a stop. Anderson's UCLA paper works through the force balance for that adjustment. [4], [9]

On UCLA's M25 design a motor turns a ball screw that moves a fork, which pivots on a bearing and pushes the movable primary sheave. We keep the belt and the mechanical secondary. On that same dip in RPM, the controller can command the fork to open the primary. To see what happens if it starts backshifting sooner we can change the setting and run it again. Figure 1 shows the feedback path. Cal Poly San Luis Obispo split the work between two senior projects. Their mechanical report covers building the ECVT, and their controls report covers the controller they got running on the bench. [10], [12], [14], [15]

```text
RPM target → controller → motor and ball screw → fork → movable sheave
                ↑                                           |
                └────── engine RPM as the ratio changes ────┘
```

*Figure 1. Engine-speed loop, simplified from UCLA's controls repository and actuator designs [10], [11], [12].*

[![2022 UCLA Baja car with the actuator above the primary pulley and the drive belt running to the secondary](https://ahadidi.github.io/assets/images/MountedActuatorFinal.jpg)](https://ahadidi.github.io/actuator.html)

Trying a different target takes a software change. How quickly the sheave follows still depends on the force available at the fork. Rufer calculated 477 N just to hold full shift on level ground in one UCLA setup and 927 N on a 15-degree incline. Hadidi's later UCLA actuator shifted 2.8 times as fast as the commercial actuator it replaced. [11], [13]

[![UCLA Baja actuator on a stand with its motor to the left and ball screw extending to the right](https://ahadidi.github.io/assets/images/AssembledActuator.jpg)](https://ahadidi.github.io/actuator.html)

## Event tuning

For sled pull we're interested in wheel torque as the sled digs in. At some point the tires just spin, so a useful torque target needs traction as well as a torque sensor or an estimate from engine torque and ratio. Acceleration is where we'd go after peak power. For endurance we also care if the motor is chasing every bump and how hot the belt gets over the run.

## Tuning the loaded wheel

On the rover we can try those changes in response one wheel at a time. Once we find a base duty that gets the wheel near the speed we want, we add a proportional correction for the difference between target and actual speed. At 12 cm/s requested and 10 measured, our proportional gain of 0.65 with speed in m/s adds 0.013 to the duty. Try a small speed step with integral gain at zero. Increase proportional gain for a faster response, back it off if the wheel keeps overshooting, then add integral gain for error that persists. Limit that accumulation whenever the output is already at its limit and the error would push it further. That's the rolling proportional-integral (PI) loop. [1]

Starting takes a separate boost, but once the wheels got rolling on two forward and two reverse floor runs, the averages were 11.5–12.1 cm/s at a 12 cm/s target. That tells us how the wheels performed once rolling, but it took a separate check to find the supply sag during later startup problems. [1], [2]

## Future work on backshift testing

Back on the dirt track, we'd log throttle at the engine along with primary and secondary RPM, the command we sent, and what the motor encoder saw. Putting those on one clock would show whether the throttle closed first or the engine bogged at wide-open throttle. The M25 notes mention play in the fork and missed Hall sensor pulses due to spacing. Miss one pulse and, for that interval, an RPM calculation based on the time between edges reads half what it should. The same trap exists on the wheel encoders on our class rover. [12]

For system identification we'd take the driver out of one test entirely. Put a brake on the secondary, use UCLA's coast-down and incline measurements to pick a realistic load, command a small position change, then see how long the measured shaft ratio takes to follow. That's a delay we can put in a model and measure again with a hot belt. To compare two tunes we'd give them the same step in load and time how long each takes to recover to within 5% of the target RPM. [16]

We'd start the rover's follow-up test with the same wheel-speed step on the stand and on the floor. Seeing supply voltage and duty next to encoder speed would tell us whether the controller was slow to react or the motor was already getting all the power available. [1], [2]

## References

1. ECE 180 Team 3. *Rover motor and sensor bench tests*. November 2026. Wheel calibration and PI controller in `bench/wiring.py` and `bench/driving.py`. Suspended-start sweep and four floor passes in `suspended-start-power-6fbc8489.json` and `floor-12cm-dma.jsonl`.

2. L. Law. *ECE 180DA Individual Reports*, Weeks 7 and 9. UCLA, Fall 2026. Project performance summary and post-handoff troubleshooting notes.

3. CVTech-IBC. [Our range of products: How it works](https://cvtech-ibc.com/home/our-products/our-range-of-products/).

4. Anderson, Brendon. [Analysis and Tuning of a Flyweight-Actuated Continuously Variable Transmission](https://brendon-anderson.github.io/files/projects/cvt_tuning.pdf). Bruin Racing, Baja SAE at UCLA, February 4, 2017. See also *Steady-State Analysis and Computational Tuning of a Flyweight-Actuated Continuously Variable Transmission*, June 22, 2017, supplied team report `CVT_Report_V3.pdf`.

5. Kohler. *Baja SAE Engine Performance*. Corrected torque and power data for the restricted CH440, supplied engine performance sheet.

6. Gaged Engineering. [GX9 CVT System](https://www.gagedengineering.com/gx9-systems/).

7. Nam, Edward K., and Giannelli, Robert. [Fuel Consumption Modeling of Conventional and Advanced Technology Vehicles in the Physical Emission Rate Estimator (PERE)](https://nepis.epa.gov/Exe/ZyPURL.cgi?Dockey=P1001D6I.TXT). U.S. EPA, draft technical report EPA420-P-05-001, February 2005, “Transmissions: Efficiency.”

8. Chen, T. F., and Sung, C. K. [Design considerations for improving transmission efficiency of the rubber V-belt CVT](https://www.inderscience.com/info/e_inarticle.php?artid=5195). *International Journal of Vehicle Design*, 24(4), 320-333, 2000. DOI: 10.1504/IJVD.2000.005195.

9. Dalton Industries. [DUV PRX-21 clutch kit installation and tuning guide](https://daltonindustries.com/images/catalog/DUV%20PRX21%20new%20includes%20others%281%29.pdf).

10. Bruin Racing Baja. [ECVT-Control: Model 19 and Model 20 documentation](https://github.com/Bruin-Racing-Baja/ECVT-Control#model-20).

11. Hadidi, Alex. [Custom Linear Actuator - Bruin Racing Baja SAE](https://ahadidi.github.io/actuator.html).

12. UCLA Baja. *Summer KT: ECVT Basics*. M25 actuator layout and lessons learned, team technical slides, slides 8–16.

13. Rufer, Simon. *Mathematical Determination of Actuating Forces*. July 15, 2017. UCLA team report, supplied in the UCLA CVT BIBLE archive as `ECVT_actuatingForceNumericalAnalysis_V1.pdf`.

14. Hardy, Alec William; Bernick, Jessalyn Leora Ann; Capdevila, Nicholas Esteban; and Perry, Tristan Charles. [Electronic CVT - Controls](https://digitalcommons.calpoly.edu/mesp/500/). California Polytechnic State University, San Luis Obispo, July 2019.

15. Connel, Tyler Lee; Antes, Will Daniel; Balboni, Matt Stephen; Colard, Benjamin James; and Finburgh, Julian Edward. [Baja SAE eCVT Mechanical Design](https://digitalcommons.calpoly.edu/mesp/501/). California Polytechnic State University, San Luis Obispo, August 2019.

16. Kim, SeJun; Rufer, Simon; and Lim, He Kai. *Experimental Determination of Resistive Torque Load on CVT Secondary Pulley*. Brendon Anderson, student research advisor. Bruin Racing, Baja SAE, UCLA, April 6, 2017. Supplied UCLA CVT BIBLE team report.

## Photographs

- The yellow TT gearmotor shows the two motor leads and the gearbox output shaft that takes the wheel. [Adafruit, TT Motor](https://www.adafruit.com/product/3777)
- Both UCLA photos are from Alex Hadidi's actuator project. The installed view shows the belt beside the primary, while the stand exposes the coupling between the motor and ball screw. Hadidi dates the competition installation to 2022. [Alex Hadidi, Custom Linear Actuator](https://ahadidi.github.io/actuator.html)

## Related course articles

- Team 8 on the motor command. [Pulse-width modulation](https://github.com/UCLA-ECE180DA-W-2026-27/Team8/wiki/Pulse%E2%80%90Width-Modulation-%28PWM%29%3A-How-Microcontrollers-Control-LEDs-and-Motors)
- Team 5 on cleaning up the feedback. [Sensor noise and filtering](https://github.com/UCLA-ECE180DA-W-2026-27/Team5/wiki/Why-Is-Sensor-Data-Noisy,-and-How-Can-We-Filter-It%3F)

