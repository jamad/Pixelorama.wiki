## The summary of the changes done so far
* ymd20250316 
  * I wanted to have tiling mode always on  https://github.com/jamad/Pixelorama/wiki/ymd20250316-tiling-mode-change
* ymd20250310 
  * I wanted zoom min as 100% 
  * https://github.com/jamad/Pixelorama/wiki/ymd20250315-zoom-min-as-100%25  
  * I also think rotation can be snapped to 15 degrees in the future
    * ![image](https://github.com/user-attachments/assets/5ab4fb36-e883-4705-8ad7-78d8863fd2e7)
* ymd20250310 
  * [I did not like ruler, so simplified the code](https://github.com/jamad/Pixelorama/wiki/How-I-changed-UI#ymd20250310-cleaning-ruler) 
  * ![image](https://github.com/user-attachments/assets/b7f0bf24-a1da-4c03-a46c-0b3da9c0c3c9)
* removed move, zoom and pan button https://github.com/jamad/Pixelorama/wiki/ymd20250316-removed-move,-zoom-and-pan-button 
  * ![image](https://github.com/user-attachments/assets/2c006ba8-d5ad-4876-886d-74570a351ac8)
  * removed many languages https://github.com/jamad/Pixelorama/wiki/ymd20250316-removed-move,-zoom-and-pan-button#then-verified-the-result-change-and-committed-the-change << side effect during investigation
* [removed the buttons to move frame](https://github.com/jamad/Pixelorama/wiki/removed-the-buttons-to-move-frame)



## WIP 
* trying to make the tile mode as default ( and want to make dummies a bit darker ) but found grid makes a difference from the core
* ![image](https://github.com/user-attachments/assets/35fb7f1b-c3bc-4ba8-b95e-ac5938722661)
 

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



### ymd20250310 cleaning ruler
* focused on the dirty ruler, so cleaned it up
* ![image](https://github.com/user-attachments/assets/ba39a323-9238-4822-b74e-40783174fb01)
* ![image](https://github.com/user-attachments/assets/280c140e-15eb-4eba-9947-7e9852442563)
* ![image](https://github.com/user-attachments/assets/4f052c07-2d9b-456f-93a2-ed13326af328)
* then also made the figure as integer
* ![image](https://github.com/user-attachments/assets/442385cd-f128-422d-af61-c2e2a3fbb75f)
* ![image](https://github.com/user-attachments/assets/e2c33eae-c3f0-4345-a578-55d72a62c4b4)
* then I liked the change
* ![image](https://github.com/user-attachments/assets/4830e2eb-f0bf-4997-af87-dca2dacc8a17)




