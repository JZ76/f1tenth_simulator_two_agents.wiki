# Main interface

After the simulator is launched, you should see Rviz interface as below. There is a toolbar at the top, a `Displays` panel on left-hand side that shows all the elements in the Rviz, a graphic visualisation on right-hand side.

<img src="https://user-images.githubusercontent.com/6621970/177759605-17502f7b-a2e9-446e-9883-aa6da083dc68.png" width="700" height="700"> 

# Graphic visualisation

- Hold left-click and drag can rotate the camera.  
- Use scroll wheel can zoom-in or zoom-out.   
- Click `Focus Camera` in the toolbar can change the centre point of rotation.  
- `Fixed Frame` in `Global Options` in `Displays` panel can make the camera following a certain frame.  
- Change `Frame Rate` in `Global Options` in `Displays` panel to your screen fresh rate. Real time FPS can be found at bottom right corner.   

# `Displays` panel

- You can select/unselect an element to enable/disable visualisation.  
- You can expand an element to see more details. You can edit some of them, for example, you can change `Color` and `Size` of LiDAR data.

<img src="https://user-images.githubusercontent.com/6621970/177791785-9110bbee-00e8-40c6-909d-662322f27650.png" width="400" height="500">

- If you have created a new Marker and want to display it, you can click `Add` button at the bottom of `Displays` panel, and click `By topic`. If your implementation is correct, you should see your topic listed here, click your topic, and click `OK`. You should see your new `Marker` shown in the world.  

<img width="450" src="https://user-images.githubusercontent.com/6621970/177793334-d0c6b351-a04f-46d2-8b83-e86bf3cf5b38.png">

- If something wrong, there will be a red/yellow warning sign on that element.  

# Toolbar

- The only thing you need to know is click `File` and click `Save Config`, it will save current configuration into `launch/simulator.rviz` file.   