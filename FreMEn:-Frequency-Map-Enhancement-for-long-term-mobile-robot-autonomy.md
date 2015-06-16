### What is FreMEn ?

The concept of Frequency Map Enhancement (FreMEn) allows to introduce the notion of dynamics into most spatial models used in the mobile robotics domain. The concept is based on an assumption that from a mid- to long-term perspective, some of the environment dynamics are periodic. To reflect that, FreMEn models the uncertainty of elementary environment states by combination of periodic functions rather than by a constant probability, which is usual in classic environment models.

### How is that useful ?

Modeling the uncertainties as probabilistic functions of time allows integration of long-term, diverse  observations of the same environment into a memory-efficient spatio-temporal model. Most importantly, it allows to **predict the future environment states** with a given level of confidence. 

[![FreMEn for Visual Localization](https://raw.githubusercontent.com/wiki/gestom/fremen/pics/localization.png)](https://www.youtube.com/watch?v=aTr9KD4XMGc"FreMEn for Visual Localization")

### To which model does it apply ?

Many of the environment models that represent the robot describe the environment by a set of discrete components with binary states. For example, cells of an occupancy grid are occupied or free, edges of a topological map are traversable or not, doors are opened or closed, rooms are vacant or occupied, landmarks are visible or occluded, etc. Typically, the state of every model component is uncertain, because it is measured indirectly by means of sensors which are affected by noise. The uncertainty is typically represented by means of a probability, that is normally considered a static variable. Thus, the probability of a particular component being in a particular state remains constant unless the state is being measured by the robot.

### How does it work ?

Frequency Map Enhancement considers the probability of each environment state as a function of time and represents it by a combination of harmonic components. The idea assumes that in populated environments, many of the observed changes are caused by humans performing their daily activities. Therefore, the environment's dynamics is naturally periodic and can be modelled by its frequency spectrum that represent a combination of harmonic functions that correspond to periodic processes influencing the environment. Such a model not only allows representation of environment dynamics over arbitrary timescales with constant memory requirements, but also prediction of future environment states. The proposed approach can be applied to many of the state-of-the-art environment models.
## What is it good for ?

## How can I use it ?


