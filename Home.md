# EE5900 - Introduction to Robotics
Prof: Jeremy Bos   
Project 4: Mapping and Patrolling

***

## Contributors
* James Radwill
* Derek Chopp
* Surya Kiran Chittiboyana

***
## Objective and Steps
* Map the Jackal Race World using your (or someone else's) mapping code from Project #3. 
* Save your best map. Edit the map image so that it includes the (approximate) keep-out region shown in the image above. Dilate the occupancy map slightly so that the navigation stack maintains some distance from all obstacles. For example, for the feature on the left, the Jackal should stay near to the midpoint between the barriers. Let me know if this portion of the project becomes problematic.
* Setup patrol waypoints in the course. There are two goals for these waypoints:
* Minimize the number of waypoints
* Minimize the time required to recreate the map with the same fidelity as the original map.
* Launch your Jackal at a random location in the world and navigate to the closest waypoint. You can implement the random spawning however you like. The only requirement being that no region of the world be explicitly preferred/avoided. Explain your methodology in your presentation. 
* Use rosbag to record laserscan (/scan) and /tf topics during a single patrol.
* Play the patrol sequence back while running gmapping
* In your presentation compare the new map to your randomly produced map.

***

## Instructions to run
### Patrol
* Clone repository `git clone https://github.com/suryakiran-kanna/friendly-succotash.git`
* `cd friendly-succotash/lab_four_ws/`
* `catkin_make`
* `source devel/setup.bash`
* `roslaunch patrolling lab_four_patrol.launch`    

### Replay
* `cd friendly-succotash/lab_four_ws/`
* `source devel/setup.bash`
* `roslaunch patrolling lab_four_replay.launch`