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
#### 指定したtopicを記録
```bash
rosbag record /topic1 /topic2
```
#### 保存するファイル名指定
```bash
rosbag record -O file.bag
```


#### 2倍速再生
```bash
rosbag play robot_bag.bag -r 2.0 --clock
```
#### ループ再生
```bash
rosbag play robot_bag.bag -l
```
#### rosbag play lego-loam
```bash
rosbag play *.bag --clock --topic /velodyne_points
```