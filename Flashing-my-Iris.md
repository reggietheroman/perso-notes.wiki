# Flashing My Iris

### If flashing for the first time
1. Make sure that EE_HANDS has been defined in the config.h file
2. Flash the left hand side with  
```
avrdude -p atmega32u4 -P $(COM_PORT) -c avr109 -U eeprom:w:"./quantum/split_common/eeprom-lefthand.eep"
```
3. Flash the right hand side with  
```
avrdude -p atmega32u4 -P $(COM_PORT) -c avr109 -U eeprom:w:"./quantum/split_common/eeprom-righthand.eep"
```

### Steps
1. If needed, edit the keymap @ `qmk_firmware/keyboards/keebio/iris/keymaps/hazzula/keymap.c`  
(_https://github.com/reggietheroman/qmk_firmware/tree/master-new/keyboards/keebio/iris/keymaps/hazzula_)
2. When done, run  
```
make ./keebio/iris:hazzula:avrdude
```  
_(Do this for each side of the split keyboard.)_

### References
1. [QMK lets split](https://github.com/qmk/qmk_firmware/tree/master/keyboards/lets_split#flashing)
2. [QMK Iris](https://github.com/qmk/qmk_firmware/tree/master/keyboards/keebio/iris)