# Create a C++ file in the node dictionary

> I would recommend that put all [nodes](https://wiki.ros.org/ROS/Tutorials/UnderstandingNodes) files in `/node` dictionary, due to that we already implemented for loops in `CMakeLists.txt` file where it can compile and install nodes automatically. 

Create a new file end with .cpp in the node dictionary, and give it a name you like.  
Copy the code below into it.  

    #include <ros/ros.h>

    int main(int argc, char ** argv) {
        ros::init(argc, argv, "node_name");
        ros::NodeHandle n = ros::NodeHandle("~");

        while (ros::ok()){
            ros::spinOnce();
            // do something
        }
        // or simply say
        // ros::spin();
        return 0;
    }

If you want the node keep doing something in the spin loop after launched, you can use `while (ros::ok()){}` and put your code in it. Otherwise, you can use `ros::spin();`

# Launch it

Open `/launch/simulator.launch` file, copy the code below to the bottom of the file, change the file name `node_name` to yours

    <node pkg="f1tenth_simulator_two_agents" name="node_name" type="node_name" output="screen">
      <rosparam command="load" file="$(find f1tenth_simulator_two_agents)/$(arg parameters_file)"/>
    </node>

And `catkin_make`, then `roslaunch f1tenth_simulator_two_agents simulator.launch` in the terminal. You shouldn't see any errors, which means your new node launched successfully, although it is doing nothing.

> Sidenote: If you have performance issue, you can comment off driving algorithm nodes where doesn't have effects on the simulator running, such as MPC or overtaking algorithm.  

# Do some works

Let's add [a Publisher and Subscriber](https://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28c%2B%2B%29) to it.  

There are so many topics in the simulator, but the most important two topics are `drive_topic` and `scan_topic`. I guess you want to develop an algorithm that output drive command by processing LiDAR data. Therefore, let's write a publisher for `drive_topic` and a subscriber for `scan_topic`.   

Copy the code below and paste after `ros::NodeHandle n = ros::NodeHandle("~");`.

    std::string scan_topic_red;
    n.getParam("scan_topic_red", scan_topic_red);
    ros::Subscriber scan_sub_red = n.subscribe(scan_topic_red, 1, &LiDAR_callback);

    std::string drive_topic;
    n.getParam("drive_topic_red", drive_topic);
    ros::Publisher drive_pub_red = n.advertise<ackermann_msgs::AckermannDriveStamped>(drive_topic, 10);

Don't forget import packages

    #include <sensor_msgs/LaserScan.h>
    #include <ackermann_msgs/AckermannDriveStamped.h>

Usually an autonomous algorithm will be tested on the red car, so, I used red car's topic as example here.  

## Subscriber

For the Subscriber, how do we get LiDAR data after subscribed the topic? We can write a callback function which can automatically process a message once received a message. Copy the code and put it before `int main(int argc, char ** argv){}`    

    std::vector<double> LiDAR_raw_array = std::vector<double>(1081);

    void LiDAR_callback(const sensor_msgs::LaserScan & msg){
        std::vector<float> scan = msg.ranges;
        for (size_t i = 0; i < scan.size(); i++) {
            LiDAR_raw_array[i] = scan[i];
    //      ROS_INFO_STREAM(i << " " << LiDAR_raw_array[i]);
        }

    }
 
So, after the subscriber received a LiDAR data from other node, it will turn the data into a double type vector. If you want to have a look at the data, using `ROS_INFO_STREAM(i << " " << LiDAR_raw_array[i]);` to print data to the terminal. `ROS_INFO_STREAM()` is very very helpful for debugging.  
> Sidenote: message type is defined by ROS, and can be passed between C++ and Python, it is language independent.

## Publisher

After we get the LiDAR data, it can be used as input of an algorithm. Assuming you already have such an algorithm called `your_algorithm()`, it will output a vector, first element is steering angle, second element is speed.  

Copy the code into the `while` loop:

    std::vector<double> command = your_algorithm(LiDAR_raw_array);
        
    ackermann_msgs::AckermannDriveStamped drive_st_msg;
    drive_st_msg.header.stamp = ros::Time::now();
    drive_st_msg.drive.steering_angle = command[0];
    drive_st_msg.drive.speed = command[1];
    drive_pub_red.publish(drive_st_msg);

Because your algorithm is in the loop, it will constantly output driving command, and the publisher will publish it to the topic. Well done! Let's have a review of the node:  

    #include <ros/ros.h>

    #include <sensor_msgs/LaserScan.h>
    #include <ackermann_msgs/AckermannDriveStamped.h>

    std::vector<double> LiDAR_raw_array = std::vector<double>(1081);

    void LiDAR_callback(const sensor_msgs::LaserScan & msg){
        std::vector<float> scan = msg.ranges;
    
        for (size_t i = 0; i < scan.size(); i++) {
            LiDAR_raw_array[i] = scan[i];
            // ROS_INFO_STREAM(i << " " << LiDAR_raw_array[i]);
        }
    }

    int main(int argc, char ** argv) {
        ros::init(argc, argv, "node_name");
        ros::NodeHandle n = ros::NodeHandle("~");

        std::string scan_topic_red;
        n.getParam("scan_topic_red", scan_topic_red);
        ros::Subscriber scan_sub_red = n.subscribe(scan_topic_red, 1, &LiDAR_callback);

        std::string drive_topic;
        n.getParam("drive_topic_red", drive_topic);
        ros::Publisher drive_pub_red = n.advertise<ackermann_msgs::AckermannDriveStamped>(drive_topic, 10);

        while (ros::ok()){
            // do something
            ros::spinOnce();

            std::vector<double> command = your_algorithm(LiDAR_raw_array);
        
            ackermann_msgs::AckermannDriveStamped drive_st_msg;
            drive_st_msg.header.stamp = ros::Time::now();
            drive_st_msg.drive.steering_angle = command[0];
            drive_st_msg.drive.speed = command[1];
            drive_pub_red.publish(drive_st_msg);
        }
    
        return 0;
    }

> In this while loop, the working frequency is as fast as possible, but the simulator is working at a certain frequency (200FPS as default). So, you may want to control how fast the while loop can run. For simplifying the example I didn't put code here, you can have a look at the `ros::Rate loop_rate(10);` in [this tutorial](https://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28c%2B%2B%29).     

# Almost there

There are two problem with the current version, 
- Due to all the nodes are running asynchronously, this node may start earlier than a node that publishing LiDAR data, which means `your_algorithm` will get an empty array. You can add some null pointer checking code in your algorithm, or add this code before the `while` loop: `ros::topic::waitForMessage<sensor_msgs::LaserScan>(scan_topic_red);`.   

- The second problem is that probably you don't want your algorithm constantly driving the car, there should be a switch that controlling  which algorithm can drive the car.  

**This part can be a little tricky, please follow the instruction step by step**

1. Open `params.yaml` file. Add a new mux index in `Mux index` section. Add a joy index or/and a keyboard char in `Joy index` or/and `Keyboard chars` section respectively. Add a node topic in `Topics` section. All your new key-value pairs have to be unique.

2. Open `node/behavior_controller.cpp` file. In private, create a mux index, a button index or/and a key index variable name. In public, firstly, using `n.getParam()` in `BehaviorController()` constructor to get the value of those new variables you just created. First argument is the key in `params.yaml` file, second argument is your variable name.   
Second, in `joy_callback()` or/and `key_callback()`, add a new if_else statement, and put corresponding variable name in it.

3. Open `node/mux.cpp` file. All you need to do is add a new `Channel` in the bottom of `Mux()` constructor. The `new_drive_topic` is your node topic and the `drive_topic_colour` is either `drive_topic_blue` or `drive_topic_red`.

4. Finally, in your new node file, change argument in `n.getParam("your_node_topic", drive_topic);` to your node topic, so that the mux node can hear from you.

Till now, you have created a totally new node, you can control it by pressing key or button.