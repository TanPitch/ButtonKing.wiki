![Diagram](https://user-images.githubusercontent.com/47109201/61056863-4f6c9100-a41e-11e9-8ada-d1a4a41981ed.jpg)

picture above : ButtonKing diagram chart (up to [ButtonKing version 1.0.2](https://github.com/TanPitch/ButtonKing/releases/tag/1.0.2))

## ButtonKing Machine Stage

you can select the stage that you wants to read here, or just read through all stages.

* [Stage 0](#stage-0)
* [Stage 1](#stage-1)
* [Stage 2](#stage-2)
* [Stage 3](#stage-3)
* [Stage 4](#stage-4)
* [Stage 5](#stage-5)
* [Stage 6](#stage-6)
* [Stage 7](#stage-7)

### Stage 0
* stage that wait for button be pressed.
* if button was **pressed**, stage will become **1**.
**source code**
```c
case 0: //Wait for 1st click
  if( digitalRead(Button_Pin) == LOW ){ Timer01 = millis(); Bt_Mode = 1; } //Button was pressed
break;
```

### Stage 1

* this stage will wait for button debouncing by delaying the time. ([see setTimeDebounce](https://github.com/TanPitch/ButtonKing/wiki/Reference-Manual#setTimeDebounce))
* after the delaying, ButtonKing will read the button input stage again.
  * if button was **pressed**, stage will become **2**.
  * if button was **released**, stage will return to **0**. (because after the debounce, button input stage could be he same as before debounce.)
* **source code**
```c
case 1: //Wait for debounce
  if(millis() - Timer01 >= debounce_time){
    if( digitalRead(Button_Pin) == LOW ){ Timer01 = millis(); Bt_Mode = 2; } //Button still pressed after debounce
    else if( digitalRead(Button_Pin) == HIGH ){ Bt_Mode = 0; } //Return
  }
break;
```

### Stage 2

* stage will wait for a short time ([see setTimeShort](https://github.com/TanPitch/ButtonKing/wiki/Reference-Manual#setTimeShort)) to decide button be long pressed or just a simple click.
* after waiting for a short time, ButtonKing will read the button input stage again.
  * if button still **pressed**, stage will become **3**. (this means button start long press.)
  * if button was **released**, stage will become **4**. (just a simple click.)
* **source code**
```c
case 2: //Wait for long press
  if(millis() - Timer01 >= short_time){
    if( digitalRead(Button_Pin) == HIGH ){ Timer01 = millis(); Bt_Mode = 4; } // Simple Click
    else{ Serial.println("Start 1st Button Pressing"); Timer01 = millis(); Bt_Mode = 3; } //Long Press
  }
  else{
    if( digitalRead(Button_Pin) == HIGH ){ Timer01 = millis(); Bt_Mode = 4; } // Simple Click
  }
break;
```