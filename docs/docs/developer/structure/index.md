---
title: "Structure"
description: "PMC-VIS Structure"
---
![A diagram of the architecture of PMC-VIS](/assets/images/architecture.png "PMC-VIS architecture"){ .align-centre }

PMC-VIS is build of a number of interconnected programs that spread the necessary work to visualize between them. These are ordered in two important layers:

- [Backend](structure/backend.md):
The Backend handles all the computation-heavy task and manages all available information about the models. This includes building and storing the states and transitions of the graph built by an MDP, parsing the textual description of model and properties, and running the model checker and storing its results.
    
- Frontend:
    The frontend then consists of a number of tools that allow users to access the information of the backend in an organized way. These currently include:
    - The [Graph Explorer](structure/graph-explorer.md), that allows local exploration of the MDP graph
    - The [Editor](structure/editor.md), that enables creating, changing and inspecting the textual description of the MDP and its properties in the [PRISM description language](https://www.prismmodelchecker.org/manual/ThePRISMLanguage/)

There are two channels of communication between the layers. Data-heavy request are resolved over a REST-full HTTP communication, while status changes between the components are transmitted over a separate websocket protocol. More about this in [Communication](structure/communication.md).

