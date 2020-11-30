### INTRODUCTION
Choosing an electric machine is an integral part of designing an electric motorcycle. This selection process comes down to a few different important factors, size, weight, cost, and output performance. Selecting a machine that can balance these aspects can be difficult, mainly due to the limited online selection available without being a custom-built machine. 

### SELECTION
The EMRAX 228 Axial Flux motor [8] offers a small package with a powerful continuous output of 50kW. This motors dimensions make it a great choice for a motorcycle. It has a total diameter of 9 inches and a width of 3.38 inches allowing it to easily fit within the selected chassis. See the table below for more information as well as the entire motor datasheet hosted in the Github repository [here](https://github.com/hughest6/ECE497_bike_project/blob/master/emrax_228_technical_data_table_graphs_5.4.pdf).

|![specs](https://github.com/hughest6/ECE497_bike_project/blob/master/wiki_images/228%20info.PNG)|
|:--:|
|*Fig 1, EMRAX 228 Quick Specs*|

|![dimensions](https://github.com/hughest6/ECE497_bike_project/blob/master/wiki_images/emrax_228-768x323.png)|
|:--:|
|*Fig 2, EMRAX 228 Dimensions*|

### RATIONAL
The 228 is offered in a few different cooling modes, air, mixed, and water cooling only. For this machine, it seems that air cooling would offer the greatest advantage due to not having to waste mechanical power on additional pumping and cooling equipment. The air-cooled model is also the cheapest, coming in at $2490.00. While this is quite expensive, the benefits gained from the package size and performance are vast. EMRAX also offers larger models like the 268, but this model is almost twice as expensive at $4,490.00. Due to this large price gap, it seems the most practical solution is the 228, at least for the first iteration of vehicle. 

Another great advantage is the size and weight of the motor. The entire package is 228x86 mm or ~9x3.36 inches which will easily fit on a motorcycle chassis. The motor also only weighs 12 kg or ~26.5 lbs which is lighter even than typical motorcycle motors. This weight will be greatly increased by the battery pack, but overall, the vehicle weight should remain roughly its original design weight with an internal combustion engine. The 228’s power output is also impressive, with a peak torque output of 228 Nm and a continuous torque rating of 96 Nm. This gives a continuous horsepower of 74.1 at 5500 rpm, and a peak horsepower of 178. Compared to modern sport bikes, these results are impressive. The 2020 Kawasaki Ninja 650 develops 67 hp at 8000 rpm. The Ninja is also claimed to have a 0-60 time of 3.5 seconds. The acceleration and quarter mile timing results for the electric motorcycle can be found in the simulation section of this wiki.

### EFFICIENCY
The EMRAX 228 also offers a great efficiency curve over most of its continuous torque rating. The motor is able to achieve ~95% efficiency from 1000 rpm to 5500 rpm. The 228 also keeps an efficiency rating of at least 90% for most of its torque rpm combinations. See the chart below provided from the EMRAX datasheet for more information.

|![Eff](https://github.com/hughest6/ECE497_bike_project/blob/master/wiki_images/228%20eff.PNG)|
|:--:|
|*Fig 3, Motor Efficiency*|