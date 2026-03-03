# DS28EA00 Sensorlet

Sensorlet using the 1-Wire Digital Thermometer [DS28EA00][1].
With an IDC connecter these are meant to be permanently attached with to a long three wire cable run.
Includes an LED on a PIO pin for locating each sensor in a chain.
These can be used with an i<sup>2</sup>c bus master like [DS2484][2].
~100 of these were flown on PICTURE-C flight in 2025 connected 10 [DS2484][2] 1-wire bus masters that were readout with a raspberry pi via an [i<sup>2</sup>c hat][3]


[1]: https://www.analog.com/en/products/ds28ea00.html
[2]: https://www.adafruit.com/product/5976
[3]: https://github.com/kuravih/rp0_gpio_qwiic_hat

## Schematic
<p align="center">
  <img src="images/sensorlet_ds28ea00-sch.svg"  title="Schematic" alt="Schematic" width="720">
</p>

## PCB

<p align="center">
  <img src="images/sensorlet_ds28ea00-pcb.svg"  title="PCB" alt="PCB" width="400">
</p>

## Photos

<p align="center">
  <img src="images/PXL_20260302_152523036.MACRO_FOCUS.jpg" title="Front" alt="Front" height="200px">
  <img src="images/PXL_20260302_152536934.jpg" title="back" alt="back" height="200px">
</p>

<p align="center">
  <img src="images/PXL_20260302_194220512.jpg" title="Usage" alt="Usage" height="200px">
  <img src="images/PXL_20260302_194228160.jpg" title="Usage" alt="Usage" height="200px">
  <img src="images/PXL_20260302_194442952.jpg" title="Usage" alt="Usage" height="200px">
  <img src="images/PXL_20260302_194450497.MACRO_FOCUS.jpg" title="Usage" alt="Usage" height="200px">
</p>


The included `sensorlet_ds28ea00_kikit_5x6_panel.json` can be used to panelize 25 sensors to one board.

```bash
kikit panelize -p sensorlet_ds28ea00_kikit_5x6_panel.json sensorlet_ds28ea00.kicad_pcb panel.kicad_pcb
```

<p align="center">
  <img src="images/PXL_20241105_131321286.jpg" title="Panelized Front" alt=" Panelized Front" width="200px">
  <img src="images/PXL_20241105_131308902.jpg" title="Panelized Back" alt="Panelized Back" width="200px">
</p>
