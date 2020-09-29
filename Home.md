Welcome to the Arduino-Vape wiki!
# It's my own vape based on arduino and lcd5110.
* fire buttton -   arduino pin D8
* Mosfet -         arduino pin D6
* Voltage sensor - arduino pin A3
* PowerDisplay -   arduino pin A4
* left button -    arduino pin A0
* right button -   arduino pin A1
* center button -  arduino pin A2
* arduino to lcd nokia5110 wiring you can find in code)
> Each pin can be reassigned, but you need to specify this in the code, do not forget that the mosfet must be connected to the PWM pin
## Support only 1s li-ion or li-po battery(3.2-4.2v)
Battery sensor can measure only up to 5v. For more, you need add a voltage divider and indicate this in code.
## ATTENTION, protection against short circuit and overcharge is not present! for now) Overdischarge since 1.2.0.beta
now latest version is 1.8.1.1.beta