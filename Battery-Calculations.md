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

%% PERFORMANCE CHARACTERISTICS
op_time = (pack_kwh/cont_power) * 60;
price = pack_count * bat_price;
weight = pack_count * bat_weight / 1000; %kg
```

### RESULTS
