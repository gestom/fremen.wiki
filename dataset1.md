<!DOCTYPE html>
<html>
	<head>
        <title>MHT Building RGB-D and laser dataset</title>
	</head>

	<body>
	<h2>MHT Building RGB-D and laser dataset</h2>
	<h1>THIS DATASET is not finished yet!</h1>
	
	The MHT building dataset was collected for purposes of testing RGB-D mapping of changing environments.
	The dataset consists of 2D (laser scanner) and 3D (Asus Xtion) data collected by a SCITOS-G5 mobile robot.
	We provide the gathered data in form of rosbags.
	<hr/>

	<h3>Download</h3>
		<table border="0" align="center">
		<tr><td>
		<table border="1" align="center"> 
		<tr><td colspan="2" align="center">August 2013</td></tr>
		<tr><td  align="center">2D data</td><td align="center">3D data</td></tr>
		<tr><td align="right"><a href="MHT/2D_2013-08-23.zip">2D_2013-08-23</a>	</td><td><a href="MHT/3D_2013-08-23.zip">3D_2013-08-23</a></td></tr>
		<tr><td align="right"><a href="MHT/2D_2013-08-24.zip">2D_2013-08-24</a>	</td><td><a href="MHT/3D_2013-08-24.zip">3D_2013-08-24</a></td></tr>
		<tr><td align="right"><a href="MHT/2D_2013-08-25.zip">2D_2013-08-25</a>	</td><td><a href="MHT/3D_2013-08-25.zip">3D_2013-08-25</a></td></tr>
		<tr><td align="right"><a href="MHT/2D_2013-08-26.zip">2D_2013-08-26</a>	</td><td><a href="MHT/3D_2013-08-26.zip">3D_2013-08-26</a></td></tr>
		<tr><td align="right"><a href="MHT/2D_2013-08-27.zip">2D_2013-08-27</a>	</td><td><a href="MHT/3D_2013-08-27.zip">3D_2013-08-27</a></td></tr>
		<tr><td align="right"><a href="MHT/2D_2013-08-28.zip">2D_2013-08-28</a>	</td><td><a href="MHT/3D_2013-08-28.zip">3D_2013-08-28</a></td></tr>
		<tr><td align="right"><a href="MHT/2D_2013-08-29.zip">2D_2013-08-29</a>	</td><td><a href="MHT/3D_2013-08-29.zip">3D_2013-08-29</a></td></tr>
		<tr><td align="right"><a href="MHT/2D_2013-08-30.zip">2D_2013-08-30</a>	</td><td><a href="MHT/3D_2013-08-30.zip">3D_2013-08-30</a></td></tr>
		</table>
</td><td width="30"></td><td>
		<table border="1" align="center"> 
		<tr><td colspan="2" align="center">September 2013</td></tr>
		<tr><td  align="center">2D data</td><td align="center">3D data</td></tr>
		<tr><td align="right"><a href="MHT/2D_2013-09-01.zip">2D_2013-09-01</a>	</td><td><a href="MHT/3D_2013-09-01.zip">3D_2013-09-01</a></td></tr>
		<tr><td align="right"><a href="MHT/2D_2013-09-01.zip">2D_2013-09-02</a>	</td><td><a href="MHT/3D_2013-09-01.zip">3D_2013-09-02</a></td></tr>
		<tr><td align="right"><a href="MHT/2D_2013-09-01.zip">2D_2013-09-03</a>	</td><td><a href="MHT/3D_2013-09-01.zip">3D_2013-09-03</a></td></tr>
		<tr><td align="right"><a href="MHT/2D_2013-09-01.zip">2D_2013-09-04</a>	</td><td><a href="MHT/3D_2013-09-01.zip">3D_2013-09-04</a></td></tr>
		<tr><td align="right"><a href="MHT/2D_2013-09-01.zip">2D_2013-09-05</a>	</td><td><a href="MHT/3D_2013-09-01.zip">3D_2013-09-05</a></td></tr>
		<tr><td align="right"><a href="MHT/2D_2013-09-01.zip">2D_2013-09-06</a>	</td><td><a href="MHT/3D_2013-09-01.zip">3D_2013-09-06</a></td></tr>
		<tr><td align="right"><a href="MHT/2D_2013-09-01.zip">2D_2013-09-07</a>	</td><td><a href="MHT/3D_2013-09-01.zip">3D_2013-09-07</a></td></tr>
		</table>
</td><tr>
				</table>

	<hr/>
	<h3>Why and how was the dataset gathered</h3>
	<p>The intended use was to create a dataset to benchmark spatio-temporal representations of changing environments.
	The robot was patrolling a small office (see the video below) every 5 minutes.
	Each patrol started and ended at a charging station.
	During each patrol, the robot continuously collected its laser scans and odometric data.
	Moreover, it stopped at three different locations, took snapshots using its RGB-D sensor and attempted to detect people presence.</p>

	<br/>
	<table border="1" align="center">
	<tr><td>	 
	<iframe width="640" height="360" src="https://www.youtube.com/embed/_tXOevb51rc?feature=player_detailpage" frameborder="1" allowfullscreen></iframe>
	</td></tr>
	<tr><td align="center">MHT office night collections with 3D sweeps</td></tr>
	</table>
	<hr/>
	
	<h3>Dataset organisation</h3>
	<p>The provided archives contain rosbags, which are zipped into separate files according to the day of the data collection and data type.  
	Each rosbag with a 3D prefix contains a depth/color image, camera information, robot position, tf data, laser scan and person detection gathered by the robot at a location and time that is encoded in the rosbag name, which contains day, month, year, hour, minute and location id. For example, <i>3D_23-08-13-15-20_place_2.bag</i> contains data gathered at location 2 on August 23 2013 at 15:20 o'clock.
	Each rosbag with a 2D prefix contains AMCL position estimates, robot odometry, tf data and laser scans. Day, month, year, hour and minute are part of the bag file name.
	</p>
	<hr/>

	<h3>Dataset use</h3>
	If you use the dataset for your research, it is mandatory to cite our <a href="MHT/paper.pdf">paper</a> that describes the data collection in detail.
	We attached a <a href="MHT/paper.bib">bibtex</a> record for your convenience.
	</body>
</html>
