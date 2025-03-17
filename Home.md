# What I changed so far
* https://github.com/jamad/Pixelorama/wiki/How-I-changed-UI-in-the-fork

# Note on what is done when started to use Pixelorama

## reopening file
* drag-drop the .pxo file was the easiest to continue the work
  * ![image](https://github.com/user-attachments/assets/bc9c73d3-25d9-47e7-9ac2-5b08d3ad1553)

## layout change
* showed all panels
  * ![image](https://github.com/user-attachments/assets/3b07d0f0-ac90-4eae-9939-7a36a4375b70)
* tested mirror mode
  * ![image](https://github.com/user-attachments/assets/2c981e8a-f9c6-443d-972a-1039bbae280f)  ![image](https://github.com/user-attachments/assets/6c16a76b-5123-4f03-8232-de43457f3872)

* then I could get the red and blue colors are associated to the icon around pointer 
  * ![image](https://github.com/user-attachments/assets/2af66b67-afe4-4a6f-9d36-2036fa825f53)

* also learned the rect represents the size of the Eraser etc
  * ![image](https://github.com/user-attachments/assets/24369111-4e52-4c5d-abba-60caed5d4c8b) by ![image](https://github.com/user-attachments/assets/a5daf3d7-bb3e-44fb-8113-dd6cf72fbc87)

## for my use, pixel perfect should be always on
  * ![image](https://github.com/user-attachments/assets/447691a3-9427-40a7-8167-16ff6f819974)

## .png is saved by export as ...
  * ![image](https://github.com/user-attachments/assets/1b0851d8-46d6-4cb4-856b-c15a3a4d4b2f)

## rotate animation
  * clone several frames ![image](https://github.com/user-attachments/assets/d9b37a14-b7d6-4871-942f-8e0805e5e8fe)
  * then effect > transformation > rotation ![image](https://github.com/user-attachments/assets/c90097c9-1e6d-4fe4-9123-b02fbd16a754)
  * apply rotaion for all frames ![image](https://github.com/user-attachments/assets/a0d80aa0-e83e-4893-ba7f-039dc052c02a)
  * then the animation is made ![image](https://github.com/user-attachments/assets/5636388e-3d66-4ea6-9d4c-d4e0f9d85fc6)
  * then export as ... to save the sequential png files ![image](https://github.com/user-attachments/assets/a3f9cf72-f916-4c71-9fac-68f89bd5d320)
  * ![image](https://github.com/user-attachments/assets/79e48b73-fdee-427c-a80a-1e3f1247359e)

# ymd20250310 tested 3D layer ( ref : `https://youtu.be/V2VMZWrcCjs?list=PLnql7HGBVNywwxyjMR9TkLauwOJkSYCdX&t=111`)
* ![image](https://github.com/user-attachments/assets/307b9ee4-7ee0-4e96-be9e-e33d82926b0c)
* ![image](https://github.com/user-attachments/assets/3f2d0437-6575-4933-9ada-f079b1d0766a)
* oh, the tool got a crash ...
* so, temporarily disabled this change https://github.com/jamad/Pixelorama/wiki/removed-move,-zoom-and-pan-button
* then the tool did not get the crash
* ![image](https://github.com/user-attachments/assets/ede0dd5b-35c6-4d5d-887d-2afa68e4588d)
* will continue it later ...




# Some notes  >> [already done](https://github.com/jamad/Pixelorama/wiki/How-I-changed-UI) 
* it doesn't make any sense to show float for the zoomed pixel. Maybe I need to modify the strangeness. The grid did not behave pixel perfect
  * ![image](https://github.com/user-attachments/assets/14eb0e49-cf95-41c7-868f-17814b405214)  ![image](https://github.com/user-attachments/assets/05e87f31-e856-4ff9-957d-2c110669e579)
* actually, float is not necessary for pixel, I try to have it as integer
  * ![image](https://github.com/user-attachments/assets/528b64f4-c456-4c81-bf85-4aab1bacb4b3)



