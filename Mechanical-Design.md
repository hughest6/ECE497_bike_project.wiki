### INTRODUCTION
The frame of the bike is a crucial part for designing an electric motorcycle. The frame should be easy to modify with the new electric components and have the room to fit them. Cost is also important because it keeps the price of the total bike down and allows for a better motor and battery. 

### SELECTION
Honda's CMX250C, also called Honda Rebel, is an affordable, cruiser style bike that meets the criteria for our electric motorcycle. This frame can easily be found online priced anywhere between $150-$400. The cruiser style frame offers a large area to fit the electric modifications and still has a competitive aerodynamic body. 

|![bike](https://github.com/hughest6/ECE497_bike_project/blob/master/wiki_images/Hondarebel250.jpg)|
|:--:|
|*Fig 1, Honda CMX250C*|

|<img src="https://github.com/hughest6/ECE497_bike_project/blob/master/wiki_images/Hondarebel250.jpg" alt="drawing" width="200"/>|
|:--:|
|*Fig 1, Honda CMX250C*|

|![frame](https://github.com/hughest6/ECE497_bike_project/blob/master/wiki_images/s-l300.jpg)|
|:--:|
|*Fig 2, Honda CMX250C Frame*|

### SPECIFICATIONS
The 2009 Honda Rebel has the following specifications as an ICE:
* Power: 19.04 HP @ 8250 RPM 
* Torque: 17.30 Nm @ 5500 RPM
* Top Speed: 70 mph [1]
* Acceleration: 0-60mph in 11 seconds [2]
* Curb mass: 311 lbs
* Chassis weight:  ~80 lbs (Engine weight: 84.9 lbs) [3]

## OPPOSING FORCES
### ROLLING RESISTANCE
For this bike, the rolling resistance and aerodynamic resistance will be considered. This calculation seems to be more straight forward than trying to produce EPA coefficients. A coefficient of rolling resistance is needed to determine the total rolling resistance opposing force. This is estimated from [6] to be ~0.005. This number was selected because it falls right between a pedal bike and a full size vehicle, which should be accurate enough for a motorcycle. Using this coefficient, the total rolling resistance can be found from the following equation.

```Matlab
% Rolling Resistance
coeff_rr = 0.005;
rr = coeff_rr * grav * total_mass;
```
where the total mass is 204.2 kg. The mass was calculated using 6 different estimated weights. See the [Quarter Mile](https://github.com/hughest6/ECE497_bike_project/wiki/Quarter-Mile-Results) for more information. The resulting rolling resistance is as follows.
```
Rolling Resistance (N) : 10.0058
```

### AERODYNAMIC DRAG
Aerodynamic drag is not as straight forward as rolling resistance due to the value changing based on speed. Because of this, a Matlab function was created which takes in the current vehicle velocity and produces a resulting drag force. 
```Matlab
function drag_force = drag(vel)
    rho = 1.3;
    cd = 0.25;
    af = 0.5;
    drag_force = 0.5 * rho * cd * af * (vel ^2);
end
```
Rho is the density of air, and cd is the coefficient of drag. Both of these were estimated from information found on the Vehicle Kinematics lecture notes from class. Af is the frontal area of the vehicle, which is estimated to be 1 meter tall by 0.5 meters wide. The following plot was found using the quarter mile information and shows the aerodynamic drag starts to increase greatly as speed increases.

|![drag](https://github.com/hughest6/ECE497_bike_project/blob/master/wiki_images/drag_info.jpg)|
|:--:|
|*Fig 3, Drag Force vs Velocity*|

## SELECTION INFLUENCE
### ELECTRIC MACHINE

### BATTERY PACK

### CAD MODEL
An AutoCAD model of the Rebel 250 chassis was created to better understand how to make the best use of the chassis. This model was created by importing a side looking image of the chassis into CAD, and then scaled to size using the known wheelbase dimensions. Having a CAD model of the chassis will help when trying to determine size and placement of the motor, battery, and other supporting components. See the chassis image below for frame dimensions. This schematic came in handy when trying to determine a reasonable battery pack to fit the frame. To see how the battery pack came out, check out the [Battery Design](https://github.com/hughest6/ECE497_bike_project/wiki/Battery-Design) section for more information. The CAD file is also available in the repository for anyone who would like to use it as a starting point for future projects.

|![CAD model](https://github.com/hughest6/ECE497_bike_project/blob/master/wiki_images/chassis%20dimensions.PNG)|
|:--:|
|*Fig 4, CAD Model*|

