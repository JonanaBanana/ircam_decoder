cmake_minimum_required(VERSION 3.8)
project(ircam_decoder)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# ---- ROS 2 dependencies ---------------------------------------------------
find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(sensor_msgs REQUIRED)

# ---- FFmpeg dependencies (via pkg-config) ----------------------------------
find_package(PkgConfig REQUIRED)
pkg_check_modules(AVCODEC  REQUIRED IMPORTED_TARGET libavcodec)
pkg_check_modules(AVUTIL   REQUIRED IMPORTED_TARGET libavutil)
pkg_check_modules(SWSCALE  REQUIRED IMPORTED_TARGET libswscale)

# ---- Decoder node ----------------------------------------------------------
add_executable(ircam_decoder src/decode_node.cpp)
target_include_directories(ircam_decoder PRIVATE
  ${AVCODEC_INCLUDE_DIRS}
  ${AVUTIL_INCLUDE_DIRS}
  ${SWSCALE_INCLUDE_DIRS}
)
ament_target_dependencies(ircam_decoder
  rclcpp
  sensor_msgs
)
target_link_libraries(ircam_decoder
  PkgConfig::AVCODEC
  PkgConfig::AVUTIL
  PkgConfig::SWSCALE
)
install(TARGETS ircam_decoder
  DESTINATION lib/${PROJECT_NAME}
)

ament_package()

