# KIT building instructions
Kit from hamshop.cz - https://www.hamshop.cz/radio-accessories-c25/ft817-ft818-dual-tune-i393/
## HW
1. Solder pin headers to Arduino NANO
2. Solder buzzer from bottom side
3. Solder TACT switch
4. Solder RJ45 connector to main PCB
5. Solder Arduino to main PCB

Schematic:


![SCH](https://raw.githubusercontent.com/ok1cdj/FT817-satmode/master/schematic.png)

PCB:


![PCB](https://raw.githubusercontent.com/ok1cdj/FT817-satmode/master/pcb.png)


## How to make cable 
![ACC](https://raw.githubusercontent.com/ok1cdj/FT817-satmode/master/FT817-ACC.png)

**MASTER Radio:**

MINI DIN  to  RJ45

 `+13.8V   ->     1`

  `GND     ->     2`

  `TX D     ->    3`

  `RX D     ->    4` 



**SLAVE RADIO:**

MINI DIN  to  RJ45

  `GND     ->     7`

  `TX D     ->    5`

  `RX D     ->    6` 


You can use heat shrink tube to protect cable and mark master and slave radio. 

 
![cable](https://raw.githubusercontent.com/ok1cdj/FT817-satmode/master/cable.jpg)


## SW Compilation and Upload
1. Download FT-817.zip from Github: https://github.com/ok1cdj/FT817-satmode/raw/master/FT817.zip
2. Open Arduino IDE
3. Go to menu Sketch -> Include library -> Add ZIP library
4. Download https://raw.githubusercontent.com/ok1cdj/FT817-satmode/master/FT817-SAT.ino
5. Open FT817-SAT.ino
6. Select board in menu Tools -> Board -> Arduino Nano
7. Now compile and upload sketch

## Testing 
1. Set CAT speed in FT817 to 9600 
2. Connect master radio and slave radio  
3. Open serial monitor in Arduino IDE and select speed 9600
4. You will see frequency of master and slave radio in serial monitor

## Usage
Short press of button will start, stop tracking

Long press of button will start inverted tuning




