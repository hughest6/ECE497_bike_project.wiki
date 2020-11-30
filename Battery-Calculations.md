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