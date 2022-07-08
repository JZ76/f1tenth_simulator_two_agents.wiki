> I use MPC to follow a minimum time trajectory waypoints, but you don't have to, you can use MPC to follow any goal point you set. 

Open `node/MPC_red.py` 

`class bicycle_model()` has the equations of vehicle model, almost same as equations in `src/vehicle_model.cpp` file. If you changed equation in `src/vehicle_model.cpp`, remember to do the same changes in `bicycle_model()` class also. Because this class will be used in `casadi`, so you have to use casadi syntax for some mathematical operation, such as fmod() instead of mod(), fabs() instead of abs(), if_else() instead of if elif. For details please see [the document](https://web.casadi.org/python-api/). However, these functions have negative effects on solving time to some extent, this is the reason why `class bicycle_model()` looks simpler than `src/vehicle_model.cpp`.  

`class NFTOCPNLP()` is the core of MPC, including building search space, setting boundary, loss function, etc. Usually nothing need to be changed here.

## If you plan to use minimum time trajectory

**If you haven't got waypoints for your racetrack, please follow [this tutorial](https://github.com/JZ76/Racetrack-Preparation) first.**  

- After you got the csv file, rename it to "map name + _minTime.csv", and copy into `maps/` dictionary.  
- Change `map_name` in `params.yaml` file to your map name.  
- Run the simulator, you should see a yellow reference line, although the position maybe not correct.  
- In `node/simulator.cpp` file, find `void publish_reference_line()` function, and edit `int weight_x` and `int weight_y` to the same number as `scale` in map_to_centerline.py you used. Edit `int bias_x` and `int bias_y` to shift the reference line. If your map origin is (0, 0), you can try to change `int bias_x = 0` and `int bias_y = [-resolution*width]`.  
- Once you find the correct value, open `node/MPC_red` file, find `weight_x`, `weight_y`, 'bias_x`, and `bias_y`, change them to same number as in `node/simulator.cpp` file.  
- You can start the simulator now, and see whether the car theta is same as goal theta at the beginning or not. There are some loginfo code around `line 532`, you can comment off `goalt` and `ct` where output goal theta and car theta. If they are not similar when the simulator started, for example, goal theta is 0, but car theta is 2pi. Find this line `goal_theta = reference_line_x_y_theta.iloc[pointer, 2] + 2*math.pi`, and change `2*math.pi` to a correct value, this number should be integral multiple of 2pi, i.e. -2pi, 0, 2pi, 4pi, etc.   

## If you are not going to use minimum time trajectory

You can safely delete every line that related to `reference_line_x_y_theta` or `reference_line_raw`, almost all the code between `line 317` and `line 530`. And put your own goal in the main loop, so that the goal will be updated constantly. Also need to change `goal_msg` and `xRef_dy`.  

# tweak parameters of MPC  

After you have given a goal to the MPC repeatedly, you can open the simulator and press `G` key or `up` button to start MPC algorithm. You may find the behaviour is not what you expected. The behaviour of MPC is controlled by some parameters:  

- `N`: How many predicted waypoints between current position and goal position.
- `Qf_dy`: the cost value for car state, corresponding to the elements in car state, [0: x, 1: y, 2: theta, 3: velocity x, 4: velocity y, 5: angular_velocity]. If you increase the corresponding number in `Qf_dy`, for example, increasing first two numbers, means position x and y of waypoint becomes more important, the MPC will try to strictly follow the waypoints.  
- `bu`: Boundary of driving command. The output from MPC will not exceed this value. Sometimes you need to give higher boundary.   
- `bias_index`: Indicated how far from goal position. Your goal shouldn't too far from current position, because MPC cannot avoid obstacles, if the goal is far from the car, MPC will assume there is no obstacle between goal and car, thus, very easy to hit the racetrack.

It will take sometime to find a best combination.   

![2022-05-31 10 39 47](https://user-images.githubusercontent.com/6621970/178051903-37796636-405a-4771-b599-ef530db06ba4.gif)
