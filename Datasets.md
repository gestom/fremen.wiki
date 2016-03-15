## Witham Wharf RGB-D dataset

The Witham Wharf was collected for purposes of testing RGB-D localization in changing environments. The dataset consists of one training set and three testing sets that cover changes of eight locations in an open-plan office for one year. We provide the gathered data in form of rosbags and color images.

### Download
                <table border="0" align="center">
                <tr><td>
                <table border="1" align="center">
                <tr><td colspan="2" align="center">August 2013</td></tr>
                <tr><td  align="center">2D data</td><td align="center">3D data</td></tr>
                <tr><td align="right"><a href="MHT/2D_2013-08-23.zip">2D_2013-08-23</a> </td><td><a href="MHT/3D_2013-08-23.zip">3D_2013-08-23</a></td></tr>
                <tr><td align="right"><a href="MHT/2D_2013-08-24.zip">2D_2013-08-24</a> </td><td><a href="MHT/3D_2013-08-24.zip">3D_2013-08-24</a></td></tr>
                <tr><td align="right"><a href="MHT/2D_2013-08-25.zip">2D_2013-08-25</a> </td><td><a href="MHT/3D_2013-08-25.zip">3D_2013-08-25</a></td></tr>
                <tr><td align="right"><a href="MHT/2D_2013-08-26.zip">2D_2013-08-26</a> </td><td><a href="MHT/3D_2013-08-26.zip">3D_2013-08-26</a></td></tr>
                <tr><td align="right"><a href="MHT/2D_2013-08-27.zip">2D_2013-08-27</a> </td><td><a href="MHT/3D_2013-08-27.zip">3D_2013-08-27</a></td></tr>
                <tr><td align="right"><a href="MHT/2D_2013-08-28.zip">2D_2013-08-28</a> </td><td><a href="MHT/3D_2013-08-28.zip">3D_2013-08-28</a></td></tr>
                <tr><td align="right"><a href="MHT/2D_2013-08-29.zip">2D_2013-08-29</a> </td><td><a href="MHT/3D_2013-08-29.zip">3D_2013-08-29</a></td></tr>
                <tr><td align="right"><a href="MHT/2D_2013-08-30.zip">2D_2013-08-30</a> </td><td><a href="MHT/3D_2013-08-30.zip">3D_2013-08-30</a></td></tr>
                </table>
</td><td width="30"></td><td>
                <table border="1" align="center">
                <tr><td colspan="2" align="center">September 2013</td></tr>
                <tr><td  align="center">2D data</td><td align="center">3D data</td></tr>
                <tr><td align="right"><a href="MHT/2D_2013-09-01.zip">2D_2013-09-01</a> </td><td><a href="MHT/3D_2013-09-01.zip">3D_2013-09-01</a></td></tr>
                <tr><td align="right"><a href="MHT/2D_2013-09-01.zip">2D_2013-09-02</a> </td><td><a href="MHT/3D_2013-09-01.zip">3D_2013-09-02</a></td></tr>
                <tr><td align="right"><a href="MHT/2D_2013-09-01.zip">2D_2013-09-03</a> </td><td><a href="MHT/3D_2013-09-01.zip">3D_2013-09-03</a></td></tr>
                <tr><td align="right"><a href="MHT/2D_2013-09-01.zip">2D_2013-09-04</a> </td><td><a href="MHT/3D_2013-09-01.zip">3D_2013-09-04</a></td></tr>
                <tr><td align="right"><a href="MHT/2D_2013-09-01.zip">2D_2013-09-05</a> </td><td><a href="MHT/3D_2013-09-01.zip">3D_2013-09-05</a></td></tr>
                <tr><td align="right"><a href="MHT/2D_2013-09-01.zip">2D_2013-09-06</a> </td><td><a href="MHT/3D_2013-09-01.zip">3D_2013-09-06</a></td></tr>
                <tr><td align="right"><a href="MHT/2D_2013-09-01.zip">2D_2013-09-07</a> </td><td><a href="MHT/3D_2013-09-01.zip">3D_2013-09-07</a></td></tr>
                </table>
</td><tr>
                                </table>

### Purpose

### Structure

**Rosbags**

The provided archives contain rosbags, which are zipped into separate files according to the day of the data collection. Each rosbag contains a depth/color image, camera information, robot position, tf data and laser scan captured by the robot at a location and time that is encoded in the rosbag name, which contains day, month, year, hour, minute and location id. For example, _3D_16-11-13-15-20_place_3.bag_ contains data gathered at location 3 on Nov 16 2013 at 15:20 o'clock. 

**Color images**

Color images of the dataset are arranged into eight folders according to the location they were captured at. Images were captured on a regular basis every 10 minutes and their filename corresponds to the time they were captured at. For example _00000.bmp_ was captured at midnight the first day, _00012.bmp_ at 2:10 am on the first day and _00145.bmp_ at 0:10am of the second day of the data collection. Please note that sometimes the robot got stuck and failed to capture an image at a given location. For our method, we needed to substitute these missing images by taking the last previously captured image.

### Conditions of use

If you use the dataset for your research, it is mandatory to cite [[1](#references)] that describes the data collection in detail. 

###References
1. T.Krajnik, J.P.Fentanes, G.Cielniak, C.Dondrup, T.Duckett: <b>[Spectral Analysis for Long-Term Robotic Mapping.](http://raw.githubusercontent.com/wiki/gestom/fremen/papers/fremen_2014_ICRA.pdf)</b> In proceedings of the IEEE International Conference on Robotics and Automation (ICRA), 2014. [<b>[bibtex](http://raw.githubusercontent.com/wiki/gestom/fremen/papers/fremen_2014_ICRA.bib)</b>]