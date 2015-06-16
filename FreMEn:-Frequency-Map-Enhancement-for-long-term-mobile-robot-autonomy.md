### What is FreMEn ?

The concept of Frequency Map Enhancement (FreMEn) allows to introduce the notion of dynamics into most spatial models used in the mobile robotics domain. The concept is based on an assumption that from a mid- to long-term perspective, some of the environment dynamics are periodic. To reflect that, FreMEn models the uncertainty of elementary environment states by combination of periodic functions rather than by a constant probability, which is usual in classic environment models.

### How is that useful ?

Modeling the uncertainties as probabilistic functions of time allows integration of long-term, diverse  observations of the same environment into memory-efficient spatio-temporal models. These models can **predict the future environment states** with a given level of confidence. The predictive power of the FreMEn models improves the ability of mobile robots to operate in changing environments for long periods of time. In several long-term experiments, FreMEn [1] demonstrated to improve localization [2], path planning [3], robotic search [4], patrolling [5] and exploration [6].

### How does it work ?

The concept is based on the idea of frequency transforms, which represent functions of time by the frequencies that make them up. FreMen simply takes a given sequence of long-term observation of a particular environment state, calculates its frequency spectra by the Fourier transform and stores the most prominent spectral components. These components correspond to the observed periodicities of the given environment state. Knowledge of the spectral components allows to calculate the probability of the environment state for a given time. 

The picture below illustrates the use of FreMEn for visual localization in changing environments. The long-term observations of a particular image feature visibility (red,centre), are transferred to the spectral domain (left). Transferring the most prominent spectral components (left, green) to the time domain provides an analytic expression (centre) representing the probability of the feature being visible at a given time (green, centre). This allows to predict the feature visibility at a time when the robot performs self-localization (blue). In this case, the FreMEn model is applied to all features visible at a given location, which allows to predict its appearance for a specific time. Click the picture to see a video containing a detailed explanation.

[![FreMEn for Visual Localization](https://raw.githubusercontent.com/wiki/gestom/fremen/pics/features.png)](https://www.youtube.com/watch?v=aTr9KD4XMGc"FreMEn for Visual Localization")

### Does it apply only to image features ?

No, the concept is quite universal - it works with any environment models that represent the environment by a set of discrete components with binary states. Another examples of such models are occupancy grids with cells that are occupied or free or topological map with edges that are traversable or not. The classic models represent the uncertainty of these states by probability, which is constant unless updated through direct observation. FreMEn represents the uncertainty by combination of periodic functions obtained through frequency analysis. Examples of FreMEn-enabled models are presented in [8].

================
1. T.Krajnik, J.P.Fentanes, G.Cielniak, C.Dondrup, T.Duckett: <b>[Spectral Analysis for Long-Term Robotic Mapping.](http://raw.githubusercontent.com/wiki/gestom/fremen/papers/fremen_2014_ICRA.pdf)</b> ICRA 2014.
2. T.Krajnik, J.P.Fentanes, O.M.Mozos, T.Duckett, J.Ekekrantz, M.Hanheide: <b>[Long-term topological localisation for service robots in dynamic environments using spectral maps.](http://raw.githubusercontent.com/wiki/gestom/fremen/papers/fremen_2014_IROS.pdf)</b> IROS 2014.
3. T.Krajnik, J.M.Santos, B.Seemann, T.Duckett: <b>[FROctomap: An Efficient Spatio-Temporal Environment Representation.](http://raw.githubusercontent.com/wiki/gestom/fremen/papers/fremen_2014_TAROS.pdf)</b> TAROS 2014.