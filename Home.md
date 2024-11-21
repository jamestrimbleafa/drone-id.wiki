# Overview
Drone ID reads the GPIO pins to return an ID for the drone and the state of a push button.  There is a C version and a Python version.  The C version uses libgpiod and the python version uses gpio zero to interface with GPIO.

## Connections

* Connect a DIP switch from 3.3V to pins GPIO 17 (MSB),27,and 22 (LSB).
* Connect a momentary push button from 3.3V to ping GPIO 5.

All inputs use the internal pull-down resistor.

## Install libraries

`make configure` will install the required packages and libraries

## Building

`make` will compile the C program.

## Running
### C
`./drone-id` will print the drone ID and button state.  `./drone-id -v` will output only the drone ID with no extra text.  This is useful for capturing the value from stdout or piping to other programs.

### Python
`python drone-id.py` will print the drone ID and button state.