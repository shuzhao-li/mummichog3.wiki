Basic data models are defined in metDataModel (https://github.com/shuzhao-li/metDataModel).

We extend the Experiment class, akin to R style "summarizedExperiment", to wrap userData.

Metabolic model is standalone.

mummichogResult is the new class to house result data:
- pointer to metabolic model used
- pointer to userData used
- sig pathways
- sig modules and activity network
- annotation as in updated empCpd list