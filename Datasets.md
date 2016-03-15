# Witham Wharf RGB-D dataset

The Witham Wharf was collected for purposes of testing RGB-D localization in changing environments. The dataset consists of one training set and three testing sets that cover changes of eight locations in an open-plan office for one year. We provide the gathered data in form of rosbags and color images.

## Download

## Purpose

## Structure

### Rosbags

The provided archives contain rosbags, which are zipped into separate files according to the day of the data collection. Each rosbag contains a depth/color image, camera information, robot position, tf data and laser scan captured by the robot at a location and time that is encoded in the rosbag name, which contains day, month, year, hour, minute and location id. For example, _3D_16-11-13-15-20_place_3.bag_ contains data gathered at location 3 on Nov 16 2013 at 15:20 o'clock. 
