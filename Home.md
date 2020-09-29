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
> Каждый пин можно переназначит, но это нужно указать в коде. Пин мосфета нужно подключить к пину с поддержкой ШИМ.
## Support only 1s li-ion or li-po battery(3.2-4.2v)
Ардуина может считывать напряжение только то 5В! Если хотите больше диапазон - ставьте делитель напряжения, нужно поправить код.
## ВНИМАНИЕ, есть защита от перезаряда; Защиты от кз нету!!) Защита от переразряда начиная с 1.2.0.beta
_Последние прошивки были написаны в среде PlatformIO. Непосредственно сам файл прошивки находиться в "папка_прошивки/src". нужно поменять расширение файла на .ino, то-есть с "main.cpp" на "main.ino", затем вы сможете открыть его через ArduinoIDE. Не забудьте установить все нужные библиотеки, которые находяться в папке "library"._