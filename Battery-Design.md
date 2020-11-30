### INTRODUCTION
Selecting a battery cell depends greatly upon the size of the package compared to its available voltage and amp hour output. Along with these, size, mass and cost should also be considered. There are many different battery options available, from individual cells to entire battery packs. Individual cells will be used for this study since these will allow for the greatest space efficiency by packing the cells into a tight configuration according to the chassis dimensions.

### SELECTION / REASONING
The Samsung 35E 18650 is a great choice for creating a battery pack. This cell offers 3500 mAh of capacity in the 18650 package size. The 35E also offers a continuous output of 8 Amps which is slightly less than similar batteries. However, this storage capacity of this battery is much higher than similar batteries which is important for longer operation of the electric machine. Another great part of this battery is the price. The 35E only costs $3.55 when bought in bulk in a quantity of 400-999. This is a very reasonable price for this battery spec when compared to similar batteries [here](https://www.18650batterystore.com/collections/18650-batteries).  


|![specs](https://github.com/hughest6/ECE497_bike_project/blob/master/wiki_images/battery%20specs.PNG)|
|:--:|
|*Fig 1, Battery Specifications*|

Samsung 35E 18650 Battery, 3500mAh, 8A, 3.6V, Grade A Lithium-ion (INR18650-35E)
[Battery Retailer](https://www.18650batterystore.com/collections/18650-batteries/products/samsung-35e)
Datasheet in github repo

### PACK DESIGN
Designing the battery pack involves consideration of size and total power output. The selected EMRAX 228 motor requires 500 volts for the selected application mode. Therefore at 3.6 volts per battery, the number of batteries in series must be at least 139. For easier pack design and to account for some voltage drop through the system, a total of 144 batteries will be used for combined output of 518.4 volts. Each cell can store 3500 mAh of charge, so for 144 batteries, the total available storage is 1.81 kWh. This may seem significant, but a Tesla P100D has a total storage capacity of 100 kWh. Therefore, parallel combinations of this series capacity must be employed. A total of 6 sets of series batteries will offer a pack capacity of 10.88 kWh which is plenty of power to do trials with. The EMRAX 228 operates at 50kW continuous, so the bike could be under acceleration for a total of ~13 minutes. 

|![packinfo](https://github.com/hughest6/ECE497_bike_project/blob/master/wiki_images/pack2.PNG)|
|:--:|
|*Fig 2, Designed Pack Specs*|

With 6 sets of 144 batteries, a total of 864 batteries will have to be fit onto the bike chassis. To see how this could work, the bike chassis has been modeled in AutoCAD 2020 using a side profile image and the dimension of the wheelbase. From this, the chassis can be modeled and used to see how the motor and battery could fit. The image below shows the results of this process. The pack contains 216 batteries along its length and height, while it is 4 batteries deep into the frame. This gives the correct total number of batteries at 816. The battery pack shown does not consider a fill factor, so all the batteries are packed together touching. In this configuration, the side area of the pack is 117 square inches. With a fill factor of 1.2, the resulting area would come to be 140 square inches, which should easily fit in the remaining space in the frame. The motor is also shown to be the circle near the rear tire. There is a frame member through the motor that would have to be adjusted to properly fit the motor, but the whole frame will need to be modified anyways to add supports for the motor, battery, and supporting equipment. There is also plenty of space left over on top of the frame where a fuel tank would be which could support more batteries or other equipment as well. To see a more in depth look at the Matlab code used to find these results, please see the [Battery Calculations](https://github.com/hughest6/ECE497_bike_project/wiki/Battery-Calculations) page and check out the code in the repository.

|![battery](https://github.com/hughest6/ECE497_bike_project/blob/master/wiki_images/batterypack.PNG)|
|:--:|
|*Fig 3, Battery Pack Chassis Fit*|

