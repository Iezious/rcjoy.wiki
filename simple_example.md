## Delta wing example

The simple minimal configuration for 4 channel delta wing

### Configuration

![example](../downloads/Example.gif)

###Description

First important thing here is the main tab switcher. You can see 2 tabs here and those tabs actually are models. This configuration contains 2 models : "Maxi swift" delta wing and "Twinstar". Current opened model is "Maxi swift".

On main design field you can see several connected blocks. 

Leftmost is Joystick block, it is configured to work with "Saitek F.L.Y. 5" joystick. This block has only output link nodes: 
 * 5 <font color="red">**Axis**</font> nodes of ailerons (X) , elevator (Y), Rudder (Twist), Throttle ans Slider.
 * 14 button nodes of type <font color="red">**Button**</font>
 * 1 Hat node of <font color="teal">**Value**</font> type

Right most is PPM output block with 8 input channels.

Now you can see 2 Exponent blocks, one for Ailerons control and one for Elevator control. Both exponent blocks has 1 input and 1 output link nodes of type <font color="darkblue">*Axis*</font>. Input nodes are connected to the corresponding joystick output. Also you can see that one of Exponent blocks has checked "EEPROM" checkbox. It means that exponent level of this block is variable and can be changed through board GUI.


Next 2 blocks are Trimmers. Both of them take corresponding exp output as input and some joystick button as "increase" and "decrease" commands. Every click of those buttons will change the trimmer value. Also both trimmers have "EEP" checkbox marked, and it means that trimmer value will be saved in flash/eeprom and restored on next board start.

Last block for ailerons and elevator channels is Delta mixer. It takes outputs of trimmers and prepares 2 output elevon channels. The aileron efficiency is also marked as variable and can be adjusted later.

The throttle channel has much more simple logic - it has only inverter, since the value of joystick throttle axis has opposite direction.

And the last channel is camera turn channel. It's controlled by joystick HAT and  has 5 predefined positions: full left, half-left, center, half-right and full right. You can see the conversion block which covert input HAT value to the axis compatible value (_from 0 for full left to 1000 for full right_). Last block is value->axis converter. It's required since input node of ppm channel block is of "Axis" type and can't be connected with "Value" type of converter block.