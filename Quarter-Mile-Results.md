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


### LOSSES


### SIM LOOP


### RESULTS