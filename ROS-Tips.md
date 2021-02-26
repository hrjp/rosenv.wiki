#### パッケージの作成
```bash
catkin_create_pkg rospackage_test roscpp rospy std_msgs tf 
```
#### cmakelist.txtの設定
```bash
add_executable(sample_node src/sample_node.cpp)
target_link_libraries(sample_node ${catkin_LIBRARIES})
```
## rosbag
#### 全てのtopicを記録
```bash
rosbag record -a
```
#### rosbag play lego-loam
```bash
rosbag play *.bag --clock --topic /velodyne_points
```