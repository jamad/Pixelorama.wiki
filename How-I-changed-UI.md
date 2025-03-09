## The summary of the changes done so far

* [removed move, zoom and pan button](https://github.com/jamad/Pixelorama/wiki/removed-move,-zoom-and-pan-button) 
  * side effect during investigation [removed many languages](https://github.com/jamad/Pixelorama/wiki/removed-move,-zoom-and-pan-button#then-verified-the-result-change-and-committed-the-change)
* [removed the buttons to move frame](https://github.com/jamad/Pixelorama/wiki/How-to-change-UI#so-tried-to-use-toggle-visibility-then-i-could-have-what-i-wanted)
* trying to make the tile mode as default ( and want to make dummies a bit darker ) but found grid makes a difference from the core
* ![image](https://github.com/user-attachments/assets/35fb7f1b-c3bc-4ba8-b95e-ac5938722661)
 


### then submitted the change
* ![image](https://github.com/user-attachments/assets/7cccd3f9-f0b3-46ef-8355-a257d0048a2a)


### now, I want to remove 2 buttons
* ![image](https://github.com/user-attachments/assets/1a566b9b-2c46-461e-b993-aaf6d365655a)
* In the same manner, double clicked the buttons then reached the UI themselves
* ![image](https://github.com/user-attachments/assets/70018cef-3fea-4f04-882f-956445ae499c)

### then deleted them, but this time, rebuild failed with many errors
* ![image](https://github.com/user-attachments/assets/3a1d0a2a-020b-4e74-ac1d-4852e6427abc)
* ![image](https://github.com/user-attachments/assets/ba558010-baf2-4bcf-90d2-6585bf6f8f6f)

### reverted the change , then the errors stopped
* ![image](https://github.com/user-attachments/assets/1b06c3c6-64ae-4513-927c-a7907197d809)

### so, tried to use toggle visibility, then I could have what I wanted
* ![image](https://github.com/user-attachments/assets/1c3e0e85-fa9e-4e51-8c62-a2931e56ce30)
* ![image](https://github.com/user-attachments/assets/58b85c32-a0b9-46a0-a829-6979ffb6abdd)

### now, I want to have the tiling mode as default
* ![image](https://github.com/user-attachments/assets/b504cf1d-8ce6-4a0b-892b-685b0de372a6)

### then found the code by find file in files 
* ![image](https://github.com/user-attachments/assets/6a8142a5-7f86-4cb8-b5fb-52c852664dac)

### then searched by Tiles.MODE.BOTH found above
* ![image](https://github.com/user-attachments/assets/13ca6a97-e938-4788-9581-42ce850fe7b1)


### then searched by Global.current_project.tiles.mode found above 
* ![image](https://github.com/user-attachments/assets/1d05e9e9-864a-4bd4-bdfc-d53419aa4610)

### then came back to the following and realized it was the place to set default value
* ![image](https://github.com/user-attachments/assets/bf362d3c-a68a-46fe-97e4-19b3242beff8)
* ![image](https://github.com/user-attachments/assets/a0bd3579-0ff3-4e91-bc10-5bd06ac6d294)

### but I did not see any tiling effect after the change, also tried the following but no change seen after it, too
* ![image](https://github.com/user-attachments/assets/9ae21953-23cf-4a9a-89f8-464dc7853a88)




