# Create a Python file in the node dictionary

> I would recommend that put all [nodes](https://wiki.ros.org/ROS/Tutorials/UnderstandingNodes) files in `/node` dictionary, due to that we already implemented for loops in `CMakeLists.txt` file where it can compile and install nodes automatically. 

Create a new file end with .py in the node dictionary, and give it a name you like.  
Copy the code below into it.  

    #!/usr/bin/env python
    import rospy

    if __name__ == '__main__':
        rospy.init_node("name", anonymous=True)

        while not rospy.is_shutdown():
            # do something

        # or simply say
        # rospy.spin()

If you want the node keep doing something in the spin loop after launched, you can use `while not rospy.is_shutdown():` and put your code in it. Otherwise, you can use `rospy.spin()`

# Launch it

Open `/launch/simulator.launch` file, copy the code below to the bottom of the file, change the file name `node_name` to yours

    <node pkg="f1tenth_simulator_two_agents" name="node_name" type="node_name.py" output="screen">
      <rosparam command="load" file="$(find f1tenth_simulator_two_agents)/$(arg parameters_file)"/>
    </node>

And `catkin_make`, then `roslaunch f1tenth_simulator_two_agents simulator.launch` in the terminal. You shouldn't see any errors, which means your new node launched successfully, although it is doing nothing.

> Sidenote: If you have performance issue, you can comment off driving algorithm nodes where doesn't have effects on the simulator running, such as MPC or overtaking algorithm.  

# Do some works

Let's add [a Publisher and Subscriber](https://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28python%29) to it.  

There are so many topics in the simulator, but the most important two topics are `drive_topic` and `scan_topic`. I guess you want to develop an algorithm that output drive command by processing LiDAR data. Therefore, let's write a publisher for `drive_topic` and a subscriber for `scan_topic`.   

Copy the code below and paste after `rospy.init_node("name", anonymous=True)`.

    scan_topic_red = rospy.get_param("~scan_topic_red")
    rospy.Subscriber(scan_topic_red, LaserScan)

    drive_topic = rospy.get_param("~drive_topic_red")
    drive_pub_red = rospy.Publisher(drive_topic, AckermannDriveStamped, queue_size=10)

Don't forget import packages

    from sensor_msgs.msg import LaserScan
    from ackermann_msgs.msg import AckermannDriveStamped

Usually an autonomous algorithm will be tested on the red car, so, I used red car's topic as example here.  

## Subscriber

For the Subscriber, how do we get LiDAR data after subscribed the topic? We can write a callback function which can automatically process a message once received a message. Copy the code and put it before `if __name__ == '__main__':`    

    import numpy as np

    LiDAR_raw_array = []

    def LiDAR_callback(data):
        global LiDAR_raw_array

        LiDAR_raw_array = data.ranges
        LiDAR_raw_array = np.asarray(LiDAR_raw_array)
        LiDAR_raw_array = np.reshape(LiDAR_raw_array, (1,-1))
        # rospy.loginfo(LiDAR_raw_array)

And put the `LiDAR_callback()` in the Subscriber: `rospy.Subscriber(scan_topic_red, LaserScan, LiDAR_callback)`  
So, after the subscriber received a LiDAR data from other node, it will turn the data into numpy array. If you want to have a look at the data, using `rospy.loginfo(LiDAR_raw_array)` to print data to the terminal. `rospy.loginfo()` is very very helpful for debugging.  
> Sidenote: message type is defined by ROS, and can be passed between C++ and Python, it is language independent.

## Publisher

After we get the LiDAR data, it can be used as input of an algorithm. Assuming you already have such an algorithm called `your_algorithm()`, it will output a numpy array, first element is steering angle, second element is speed.  

Copy the code into the `while` loop:

    command = your_algorithm(LiDAR_raw_array)
        
    ack_msg = AckermannDriveStamped()
    ack_msg.header.stamp = rospy.Time.now()
    ack_msg.drive.steering_angle = command[0]
    ack_msg.drive.speed = command[1]
    drive_pub_red.publish(ack_msg)

Because your algorithm is in the loop, it will constantly output driving command, and the publisher will publish it to the topic. Well done! Let's have a review of the node:  

    #!/usr/bin/env python3

    import rospy
    from sensor_msgs.msg import LaserScan
    from ackermann_msgs.msg import AckermannDriveStamped
    import numpy as np


    LiDAR_raw_array = []


    def LiDAR_callback(data):
        global LiDAR_raw_array

        LiDAR_raw_array = data.ranges
        LiDAR_raw_array = np.asarray(LiDAR_raw_array)
        LiDAR_raw_array = np.reshape(LiDAR_raw_array, (1,-1))
        # rospy.loginfo(LiDAR_raw_array)


    if __name__ == '__main__':
        rospy.init_node("name", anonymous=True)

        scan_topic_red = rospy.get_param("~scan_topic_red")
        rospy.Subscriber(scan_topic_red, LaserScan, LiDAR_callback)

        drive_topic = rospy.get_param("~drive_topic_red")
        drive_pub_red = rospy.Publisher(drive_topic, AckermannDriveStamped, queue_size=10)
    
        while not rospy.is_shutdown():
            command = your_algorithm(LiDAR_raw_array)
        
            ack_msg = AckermannDriveStamped()
            ack_msg.header.stamp = rospy.Time.now()
            ack_msg.drive.steering_angle = command[0]
            ack_msg.drive.speed = command[1]
            drive_pub_red.publish(ack_msg)

> In this while loop, the working frequency is as fast as possible, but the simulator is working at a certain frequency (200FPS as default). So, you may want to control how fast the while loop can run. For simplifying the example I didn't put code here, you can have a look at the `rate = rospy.Rate(10)` in [this tutorial](https://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28python%29).  

# Almost there

There are two problem with the current version, 
- Due to all the nodes are running asynchronously, this node may start earlier than a node that publishing LiDAR data, which means `your_algorithm` will get an empty array. You can add some null pointer checking code in your algorithm, or add this code before the `while` loop: `rospy.wait_for_message(scan_topic_red, LaserScan)`.   

- The second problem is that probably you don't want your algorithm constantly driving the car, there should be a switch that controlling  which algorithm can drive the car.  

**This part can be a little tricky, please follow the instruction step by step**

1. Open `params.yaml` file. Add a new mux index in `Mux index` section. Add a joy index or/and a keyboard char in `Joy index` or/and `Keyboard chars` section respectively. Add a node topic in `Topics` section. All your new key-value pairs have to be unique.

2. Open `node/behavior_controller.cpp` file. In private, create a mux index, a button index or/and a key index variable name. In public, firstly, using `n.getParam()` in `BehaviorController()` constructor to get the value of those new variables you just created. First argument is the key in `params.yaml` file, second argument is your variable name.   
Second, in `joy_callback()` or/and `key_callback()`, add a new if_else statement, and put corresponding variable name in it.

3. Open `node/mux.cpp` file. All you need to do is add a new `Channel` in the bottom of `Mux()` constructor. The `new_drive_topic` is your node topic and the `drive_topic_colour` is either `drive_topic_blue` or `drive_topic_red`.

4. Finally, in your new node file, change argument in `rospy.get_param("~your_node_topic")` to your node topic, so that the mux node can hear from you.

Till now, you have created a totally new node, you can control it by pressing key or button.