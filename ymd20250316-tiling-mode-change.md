## what I got
* ![image](https://github.com/user-attachments/assets/ed3f8735-a246-4c1b-b2da-d89e06ccf1fb)

## what I did for it
* I wanted to have tiling mode always on , plus one more addition around the current tiling
* then found the following
  * ![image](https://github.com/user-attachments/assets/50c27bd6-e6c7-4388-8259-4672a9f9a898)
* and changed it as 
  * ![image](https://github.com/user-attachments/assets/57e44062-070b-4a8d-8d54-cbd6e17e89ba)
* diff
  * ![image](https://github.com/user-attachments/assets/e05893e5-21b9-4917-a756-a84562e818c0)
  * https://github.com/jamad/Pixelorama/commit/d44fe7fa6265c3524299d266a798f4d236e1a3d6

### then wondered why the duplicated line here
* ![image](https://github.com/user-attachments/assets/0a8ff369-1c99-411b-aa0e-6d851331591f)
* anyway, tried to fix the value
* ![image](https://github.com/user-attachments/assets/c724c892-f6f5-42a2-89ca-4e043f36d846)
* actually tried to toggle the visibility
  * ![image](https://github.com/user-attachments/assets/e92e26a9-e659-4b68-8ac5-0ae2a4c2a2a0)
* then saw the dialog for my first time
  * ![image](https://github.com/user-attachments/assets/0742b0be-9813-4e6b-aac3-7b56fa05cb09)
* and tested its behavior and decided to remove it for my use
  * ![image](https://github.com/user-attachments/assets/1902e2fb-c0a5-462c-b213-484199700a5a)
  * ![image](https://github.com/user-attachments/assets/353ed701-fd97-4ef3-8d4b-35250d7b7ad0)
* cleaned the menu option by commenting out the line
  * ![image](https://github.com/user-attachments/assets/c7c248cf-26dd-4008-9f91-7b2c5238f8a4)
  * ![image](https://github.com/user-attachments/assets/82bbb919-6ef5-46e2-9088-a87897860714)
  * https://github.com/jamad/Pixelorama/commit/7443c234540b7654bfe813ad320e5d87199b7628
* later, found the menu seems broken in terms of the index because mirror mode was on by show grid
  * ![image](https://github.com/user-attachments/assets/e4bf0b16-b463-4301-93ec-22108b464609)
* so reverted it temporarily and will nuke it properly in the future 
  * ![image](https://github.com/user-attachments/assets/9eeb8e88-8ed4-46f6-b985-ce72cda0df35)


---

* then when I made the tiling mode on, I wanted to show the grid only for the center area
  * ![image](https://github.com/user-attachments/assets/16a39549-fb94-407c-b084-37968b41c4fa)
* investigated the found the following
  * ![image](https://github.com/user-attachments/assets/0fa605d5-1c4c-48e6-83df-42ee31f8a95c)
* and removed most of the lines
  * ![image](https://github.com/user-attachments/assets/2e13e220-96cc-47f3-a7cf-cbf36420293a)
  * https://github.com/jamad/Pixelorama/commit/a04c6e5047cc21c5627a9b67954f35922b0ad638
* the result was fine for me
  * ![image](https://github.com/user-attachments/assets/a966ada4-2394-41d3-b702-d513f786bfa8)


