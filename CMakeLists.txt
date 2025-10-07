cmake_minimum_required(VERSION 3.8)
project(cpp_sub)

find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(std_msgs REQUIRED)

add_executable(subscriber src/subscriber.cpp)
ament_target_dependencies(subscriber rclcpp std_msgs)

install(TARGETS
  subscriber
  DESTINATION lib/${PROJECT_NAME})

ament_package()

