to compile run: esphome run UPS_back_up_05_08_2024_a.yaml

To prepare the environment, read: https://esphome.io/guides/installing_esphome.html

works using:
>>esphome version
Version: 2024.7.1

>>python --version
Python 3.12.4

Description: The idea behind that device is that BMS is a protection system, not part of the charger. To avoid overcharging lithium batteries in case of BMS failure, charger device has to decide on its own should it charge battery or not.  That script monitors battery voltage and turns off the charger device using a simple relay. In addition, it is possible to configure hysteresis to select for how long it won't start again. Plus, it is possible to configure auto-charge in case if battery SoC (state of charge) is lower than xx% and many other options. (temperature monitoring, fan control based on temperature, etc..)