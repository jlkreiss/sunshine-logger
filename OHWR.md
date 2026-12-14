# Sunshine Logger

Sunshine Logger (Compteur de soleil) is an open bench design by TRM Open Hardware Studio for comparing light at a specific indoor spot behind a window. It records two matched VEML7700 channels on a Raspberry Pi Pico, one shaded and one exposed, to a raw CSV over USB. Version 0.4 has not been prototyped or tested on physical hardware. Seven software tests use simulated buses. The public window test protocol is meant to check whether the signals can distinguish direct sun, diffuse light and reflections; automated classification and weekly display are not implemented.
