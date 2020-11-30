### INITIAL STEPS
Matlab was used to complete the battery pack design. This allowed for rapid design changes and easy to read calculations. The following section will cover the Matlab design in more detail and include code snippets for important sections. First the battery information is stored as new variables. After this, individual packs of cells were designed to get the resulting series combination of batteries to produce enough voltage.

```Matlab
% Battery
% Samsung 35E 18650
len = 65 * 0.0393701;
circ = 18 * 0.0393701;
voltage = 3.6;
amp_hours = 3.5;
watt_hours = voltage * amp_hours;
bat_price = 3.45; %USD
bat_weight = 50; %grams
```
```Matlab
%% CELL PACK 
cell_len = circ * 12;
cell_width = len * 4;
cell_height = circ * 3;
cell_vol = cell_len * cell_width * cell_height;
cell_vol_fill = cell_vol * fill_factor;
cell_count = 3 * 4 * 12;
cell_wh = watt_hours * cell_count;
```
### PACK SPECS
With the individual packs designed, the entire battery pack can be made using multiple smaller packs in a parallel combination. Doing so increases the available watt hours of storage. The final pack also considers weight, and size including a fill factor. 

```Matlab
%% BATTERY PACK
num_cells = 6;
pack_vol = cell_vol_fill * num_cells;
pack_width = cell_width;
pack_len = cell_len;
pack_height = cell_height * num_cells;
pack_count = cell_count * num_cells;
pack_kwh = pack_count * watt_hours / 1000;
pack_voltage = cell_count * voltage;
pack_amps = num_cells * 8;

%% PERFORMANCE CHARACTERISTICS
op_time = (pack_kwh/cont_power) * 60;
price = pack_count * bat_price;
weight = pack_count * bat_weight / 1000; %kg
```

### RESULTS
Results for this battery pack are interesting. The pack is able to operate under load for ~26 minutes which is more than enough time for testing over longer periods of time. The pack volume is also promising at only 1332 cubic inches which includes a fill factor of 1.2. The pack is expensive at $2980 but any battery pack of this size would cost a similar if not more amount depending on the type of batteries used. 
```Matlab
Pack kWh (kWh)        : 10.89.
Pack Voltage (v)      : 518.40.
Pack Amperage (A)     : 48.00.
Pack Length (in)      : 8.50.
Pack Width (in)       : 10.24.
Pack Height (in)      : 12.76.
Pack Volume (in^3)    : 1332.46.
Pack Count (num cells): 864.00.
Pack Weight (kg)      : 43.20.
Pack Cost (USD)       : 2980.80.
Pack Op Duration (min): 26.25.
```