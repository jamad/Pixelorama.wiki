## The summary of the changes done so far
* [removed many languages](https://github.com/jamad/Pixelorama/wiki/How-to-change-UI#then-verified-the-result-change-and-committed-the-change)
* [removed move, zoom and pan button](https://github.com/jamad/Pixelorama/wiki/How-to-change-UI#and-verified-the-bottons-disappeared) https://github.com/jamad/Pixelorama/wiki/removed-move,-zoom-and-pan-button
* [removed the buttons to move frame](https://github.com/jamad/Pixelorama/wiki/How-to-change-UI#so-tried-to-use-toggle-visibility-then-i-could-have-what-i-wanted)
* trying to make the tile mode as default ( and want to make dummies a bit darker ) but found grid makes a difference from the core
* ![image](https://github.com/user-attachments/assets/35fb7f1b-c3bc-4ba8-b95e-ac5938722661)
 

### I want to try to remove the following buttons that I won't use
* ![image](https://github.com/user-attachments/assets/735dcc90-f0c0-4cd7-914c-373e3c0bd3c0)

### tried to double click on tool, then UI seems to become editable
* ![image](https://github.com/user-attachments/assets/a85a9f30-fb7d-4c2c-ab3b-af5556c8d739)
* ![image](https://github.com/user-attachments/assets/d2953e19-38e2-4a7e-94de-8045144a4c3d)

### then double clicked again for the area Tools sit
* ![image](https://github.com/user-attachments/assets/3172642f-ffc0-4acb-923e-53b6399c2077)
* ![image](https://github.com/user-attachments/assets/84e171d9-f456-4a84-94c3-bdf9d61c0579)

### then checked script side
* ![image](https://github.com/user-attachments/assets/d3c7c216-69ac-44cf-9ca5-9525c31f0143)

### I could not find the code for 3 buttons, so tested to remove some languages
* ![image](https://github.com/user-attachments/assets/f0f2b794-28ff-4545-a3fe-7be0075cd2b4)
* ![image](https://github.com/user-attachments/assets/dec1e7bf-6756-4109-bec4-60043348df59)

### then verified the result change, and committed the change  
* ![image](https://github.com/user-attachments/assets/35af0667-9641-424d-9a04-b2d1390ff2bf)
* ![image](https://github.com/user-attachments/assets/d5b66dbe-b509-44dc-ad1e-999600d8f41c)

### Seeing the effect above, tried to remove the following line, then no changes, so reverted the line. 
* ![image](https://github.com/user-attachments/assets/036d8d8c-93fa-4b0c-8307-e81838c9cf98)


### tried to find the code by string , so chose polygonal that is expected less place to be used, then found the following 
* ![image](https://github.com/user-attachments/assets/034fbf1a-1a20-40fd-a645-9f63d8b33c6d)

### then tried to remove them by the following commenting out
* ![image](https://github.com/user-attachments/assets/18f96566-efbd-4329-bd16-4e2b1330093f)


### and verified the bottons disappeared
* ![image](https://github.com/user-attachments/assets/eeeac9c9-9d39-4fa8-9229-61344db24f69)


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




