---
title: "Using PMC-VIS"
description: "Using PMC-VIS"
---

## Using PMC-VIS

PMC-VIS is a web-app, that can be fully interacted with via the browser. It consists of two interacting tools:
1. The graph-view hosted on `http://localhost:3000`
2. The vs-code editor extension hosted on `http://localhost:3002`
----------------------------
### The Editor
Opening `http://localhost:3002` in the browser will open a web version of visual studio code. Beyond the usual capabilities of vs-code, this web version will have an extra tab on the left side for PMC-VIS. This tab gives you an overview of all the projects currently saved in PMC-VIS, the files these projects are made of, and allows you to access further information from the graph view. 

###### Managing Projects

###### Interacting with the Graph-View
----------------------------
### The Graph View
Opening `http://localhost:3002/{Project-ID}` will open the graph exploration for a given project in your browser. Here, the initial view starts with a graph consisting of all the initial states of the model at the top, a Parallel Coordinates Plot about the visible states at the bottom, and visualization options to the right. From here, the model can be explored by the user's discretion. Here are some options the user has to navigate the model:
 - Expand a state:
 - Display details:
 - Select a group of states:
 - Change displayed details:
 - Start Model Checking:
 - Highlight Scheduler:
 - Isolate Scheduler Induced Markov Chain:



