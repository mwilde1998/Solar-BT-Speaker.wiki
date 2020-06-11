# Solar Rechargeable Portable Speaker Amplifier
### Mason Wilde - Power Electronics (ENGR460) Project - Walla Walla University
## Project Overview
Welcome to the Wiki for my project, a portable, lithium-ion battery powered speaker amplifier with both solar and USB charging capability. This project was created to satisfy the project requirements for ENGR460, and was inspired by the suggestion to use a solar cell that was provided to us as well as a personal love for music and DIY audio projects. The ultimate intention for this project was to attach a Bluetooth audio receiver to the board, thereby creating my own portable Bluetooth speaker with solar charging.

## Hardware
### Overview
To realize this project, there were four major components to be designed:
* A Li-ion battery charging circuit capable of taking both USB and solar power input: Being able to take solar power as an input meant that an IC capable of some form of power point tracking would be required.
* Battery protection: While most battery charging ICs can provide overcharge protection, not all are able to provide protection from other things that could damage a lithium battery, such as overdischarge, which can damage a lithium battery permanently. Thankfully, many battery protection ICs exist on the market that will disconnect a battery from the rest of the circuit if a dangerous condition is detected.
* Audio amplifier: Considering this project is a portable speaker amplifier, this part is a given. It was desired to use a speaker amplifier IC with adequate power output, wide voltage input range, and good efficiency. 
* Voltage booster: While there are speaker amplifier IC's capable of operating using low voltage input, such as the typical 3.7-4 volts one might see off of a lithium battery, many of the amplifiers with significant power output only achieve those power output values with voltage inputs of about 9-12V, so the voltage from the lithium ion battery would need to be boosted in some way. 
### Block Diagram
