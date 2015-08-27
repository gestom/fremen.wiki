###How to try FreMEn ?

The FreMEn is implemented as a ROS-based action server <b>[FremenServer](http://github.com/gestom/fremenserver)</b>, which is also part of the [STRANDS project software release](http://strands.acin.tuwien.ac.at/software.html).
If you manage to download and build it, you can quickly try it in a few steps:

0. Don not forget to source your environment.
1. Run the fremen server: <b>rosrun fremenserver fremenserver</b>.
2. Run the action client: <b>rosrun actionlib axclient /fremenserver</b>
3. Add four measurements of the state 'Door' using the action client
        - fill the <i>operation</i> field with 'add' - this indicates that you are new adding observations,
        - fill the <i>id</> field with 'Door' - this is the name of the new state,
        - fill the <i>times</i> field with '0,3600,7200,10800' - this means that the observations were done consecutively hour after hour,
        - fill the <i>states</i> field with '0,1,0,1' - this means that the state changed every hour,
        - press <i>Send goal</i>.
        - You should see a result stating that the measurements were added.

4. Try predictions:
        - fill the <i>operation</i> field with 'predict' - this indicates that you want to predict the given state,
        - fill the <i>id</i> field with 'Door' - this indicates that you want to predict the 'Door' state,
        - fill the <i>times</i> field with '12600,14400,16200,1800' - this indicates that you want to predict the 'Door' state,
        - press <i>Send goal</i>.
        - you should get a probabilities field filled with [0.5, 0.5, 0.5, 0.5], this is because you are using FreMEn order 0, i.e. with no periodic nodes.
        - Change the <i>order</i> field to '1', this will cause the predictions to use one periodicity,.
        - press <i>Send goal</i>.
        - you should get the <i>probabilities</i> field filled with [0.5, 0.0, 0.5, 1.0], which means that the FreMen identified the 1 hour period in the added observations.

5. Try adding real-world data.
        - get a
