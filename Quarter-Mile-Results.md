### INTRODUCTION
A quarter mile simulation is a great way of understanding the performance of the bike based on the selected components. This simulation is completed in Matlab and calculations are carried out ever 0.1 seconds, giving plenty of resulting data. First, parameters must be set, including the opposing forces and performance of the electric machine. Then the simulation is completed for a quarter mile, with many different performance aspects plotted.

### PARAMETERS
Initial parameters are important to make code easier to modify. The following code block shows some of the most important constants that will be used throughout the code.
```Matlab
% Globals
t_step = 0.1;
grav = 9.8;

% Battery Info
bat_amps = 48;
bat_volt = 518.4;
bat_kwh = 10.88;

% Efficiency
motor_eff = 0.95; % From data sheet
gear_eff = 0.97; % From internet source
sys_eff = motor_eff * gear_eff;

% Bike weight
wheel_mass = 7; %kg
frame_mass = 36; %kg
motor_mass = 12; %kg
bat_mass = 43.2; %kg
elec_mass = 15; %kg
rider_mass = 84; %kg
total_mass = rider_mass + elec_mass + bat_mass + motor_mass + ...
    frame_mass + (2*wheel_mass);

% Bike wheel information
w_diam = 23.92; %inches
w_diam_m = w_diam * 0.0254; %meters
w_circ = w_diam * 3.141 / 12;  %feet
g_ratio = 2.5;
```

### IMPEDING FORCES
The two major impeding forces are the rolling resistance and drag force. The rolling resistance is more straight-forward to calculate due to being constant over the entire range of velocities. See the [Mechanical Design](https://github.com/hughest6/ECE497_bike_project/wiki/Mechanical-Design) section for a more thorough discussion.
```Matlab
% Rolling Resistance
coeff_rr = 0.005;
rr = coeff_rr * grav * total_mass;

The resulting rolling resistance is : 10.0058
```
The drag force is calculated according to the current vehicle velocity.
```Matlab
function drag_force = drag(vel)
    rho = 1.3;
    cd = 0.25;
    af = 0.5;
    drag_force = 0.5 * rho * cd * af * (vel ^2);
end
```
### MOTOR SETUP
The motor is simulated using information pulled from the available datasheet. The graph from the datasheet shows the motor's torque and power usage. Individual torque points where estimated and put into an Excel spreadsheet to be later imported into Matlab. Once imported into Matlab, the values where interpolated to give more available points for simulation. This allowed for finer selection of torque over different rpm ranges. The image below also shows the imported continuous and peak torque output over the motor's usable rpm range.
```Matlab
% Torque info from excel table
torque = readtable('torque.xlsx');
int_rpm = 0:20:5500;
rpm = table2array(torque(:,1)).';
cont = table2array(torque(:,2)).';
peak = table2array(torque(:,3)).';

% Interpolated torque values 
cont_t = interp1(rpm, cont, int_rpm);
peak_t = interp1(rpm, peak, int_rpm);
```
|<img src="https://github.com/hughest6/ECE497_bike_project/blob/master/wiki_images/torque.jpg" alt="drawing" width="600"/>|
|:--:|
|*Fig 1, Peak & Continuous Torque*|

### LOSSES
Losses in the vehicles drivetrain have been included in this simulation. The motor efficiency and gear reduction efficiency have been estimated from the motors spec sheet, and the gear reduction from [5]. 
```Matlab
% Efficiency
motor_eff = 0.95; % From data sheet
gear_eff = 0.97; % From internet source
sys_eff = motor_eff * gear_eff;
```

### SIM LOOP
The simulation is completed using a while loop and multiple arrays are created to hold the pertinent info. Instantaneous acceleration, velocity, and distance are all stored as well as the current torque value being used, and the drag force for the current velocity. The timestep for this simulation is 0.1 seconds and the loop continues until the bike has traveled a quarter mile. Once the quarter mile is complete, the time can be found by dividing the total number of array entries by 10. 


```Matlab
% Initialize values for acceleration, velocity, and distance
total_dist = 0;
vel(1) = 0;
dist(1) = 0;
ac(1) = 0;
tor_info(1) = peak_t(1);
drag_info(1) = 0;
iteration = 1;

% Loop for calculating instantaneous values and storing them
while total_dist < 402.336
    % determine index of current rpm and store in index
    fpm = vel(iteration) * 196.85;
    motor_rpm = (fpm / (w_diam / 12))*g_ratio;
    [val, index] = min(abs(rpm - motor_rpm));
    
    % Use index of current rpm to find current peak torque
    tor = peak_t(index);
    tor_info(iteration+1) = tor;
    
    % Find the net force on the bike
    f_motor = ((g_ratio * tor) / w_diam_m)*sys_eff;
    dra = drag(vel(iteration));
    drag_info(iteration+1) = dra;
    f_net =  f_motor - dra - rr;
    accel = f_net / total_mass;
    
    % Store the current acceleration, velocity, and Distance
    ac(iteration+1) = accel;
    vel(iteration+1) = vel(iteration) + accel*t_step;
    dist(iteration+1) = trapz(t_step, vel);
    
    % Keep running tally of total distance for loop duration
    total_dist = trapz(t_step, vel);
    iteration = iteration + 1;
end
```

### RESULTS
The results of the simulation are promising. The bike is able to complete the quarter mile in 14.6 seconds and only uses 230 watt hours of power. This was calculated from determining the total available drive time at maximum kW consumption, and then using this as a ratio for the time it takes to complete the quarter mile. 

```Matlab
Quarter Mile Time (sec): 14.60.
Motor Max kW: 24.88.
Total Available Run Time (min): 26.23.
Total kWh Available: 10.88.
kWh used: 0.23.
kWh used as percent of total: 2.12%.
```

The following shows a graph of acceleration, velocity, and total distance traveled with respect to time. The bike finishes the quarter mile in 14.6 seconds at a velocity of 118 mph. 
|<img src="https://github.com/hughest6/ECE497_bike_project/blob/master/wiki_images/accel%20results.jpg" alt="drawing" width="600"/>|
|:--:|
|*Fig 2, Accel, Distance, Time*|

The motor rpm is never high enough in this simulation for the motor to leave the constant torque zone.
|<img src="https://github.com/hughest6/ECE497_bike_project/blob/master/wiki_images/torque_info.jpg" alt="drawing" width="600"/>|
|:--:|
|*Fig 3, Motor Torque Output*|


