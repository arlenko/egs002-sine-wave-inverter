# EGS002 Pure Sine Wave Inverter

A 12 V DC to 220 V AC pure sine wave inverter based on the EGS002 (EG8010) SPWM driver module, designed in KiCad.

![PCB render](assets/render.png)

## How it works

1. **DC-DC boost stage.** An SG3525 PWM controller drives IRF1404 MOSFETs in push-pull into an ET42 ferrite transformer. The output is rectified by MUR460 fast diodes and filtered on 150 µF / 450 V capacitors to give the high-voltage DC bus.
2. **DC-AC stage.** The EGS002 module drives an H-bridge of IRFP450 MOSFETs with SPWM. An LC output filter turns that into a 50 Hz sine wave.

## ⚠️ Safety

This circuit produces **lethal voltages** (about 360 V DC on the bus and 220 V AC at the output) and its capacitors stay charged after power is removed. Build and test it only if you have experience with mains-voltage electronics.
