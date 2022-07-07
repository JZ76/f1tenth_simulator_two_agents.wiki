Open `launch/simulator.launch` file, find this line `<arg name="map" default="$(find f1tenth_simulator_two_agents)/maps/de-espana.yaml"/>`, and choose one of the racetrack in `maps/` dictionary, replace the yaml file name with the one you want. Done.  

If you find the initial position of the car is not the place what you want, you can edit it in `node/simulator.cpp` file, in `RacecarSimulator()` constructor, initial value of `state_blue` and `state_red`. Remember to `catkin_make`.
