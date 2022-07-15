> This algorithm is designed for overtaking in [head-to-head competition](https://icra2022-race.f1tenth.org/rules.html) only.  

Open `node/ML_overtaking_red.py` file, there are three places you can modify:

- `size_of_input` indicates how many LiDAR data in each prediction. Larger `size_of_input` means the model will have more information of the past movement, vice versa. Here, more information not necessarily means the performance will be better.

- I selected some good models and putted in `overtaking_model` dictionary. You can select one of them by editing `load_model(rospack.get_path("f1tenth_simulator_two_agents")+'/overtaking_models/model_RNN_12_3')` .

- After get the predict value from model, which is a 3D array (shape=[1, size_of_input, 2]) and first element is speed, second element is steering angle. You can try different scale factor in `ack_msg.drive.steering_angle = command[0, -1, 1] * 0.192` and `ack_msg.drive.speed = command[0, -1, 0] * 16`. When training a model, steering angle is divided by 0.192 and speed is divided by 16. 

By default, the algorithm is applied to red car, and press `U` key or `left` button on a controller to start the algorithm. 

If you would like to know how to create those models, please see [here](https://github.com/JZ76/Training-Overtaking-Algorithm).

> If you cannot load the model, try the .h5 version.

![](https://user-images.githubusercontent.com/6621970/176659102-7a56f1a0-d849-4b13-9b5c-ddbde6702443.gif)