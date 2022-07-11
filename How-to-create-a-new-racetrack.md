> Apart from the existing maps in `maps/` dictionary, there is [a repository](https://github.com/f1tenth/f1tenth_racetracks) contains a lot of map you can use.

Create a new png file, using Gray colour space. Starting with a whole black image, set colour of brush to white, and draw a racetrack. White colour indicates a pixel is free space. Save your racetrack, and copy to `maps/` dictionary. Create a new yaml file, with same name to your racetrack.  

In the new yaml file, write few lines:
   
    image: new_racetrack_name.png
    resolution: 0.050000
    origin: [0, 0, 3.141592653589793]
    negate: 0
    occupied_thresh: 0.65
    free_thresh: 0.196

`resolution` is a scale factor, if resolution is 1, means 1 pixel is 1 meter. If `resolution` is 0.05, means 20 pixels is 1 meter.  

`origin` is the position of the racetrack in simulation world, first element is x coordinate in meters, second element is y coordinate in meters, third element is rotation in radians. 

Done.