---
title: "Communication"
description: "Communication between the parts"
---

The communication between the different PMC-VIS parts is split between two different protocols: Http-request based communication for potentially data-heavy traffic between frontend and backend, and websocket communication for light reports on the state of the system between the frontend applications.

#### HTTP-Requests
The backend hosts a RESTful HTTP server on the port `8080`, to which all frontend tools can send requests. The webserver answer in general with JSON objects that contain requested information.

**Requests**
 - `/<project-id>/status`
Sends a short status Message + a list of all currently running computation tasks.

 - `/<project-id>/node:<node-id>`
Returns info about a specific node in the graph (state or transition). Acts as a single node graph.

 - `/<project-id>/initial`
Returns all initial states of the model as a subgraph.

 - `/<project-id>/outgoing`
Returns a subgraph containing all outgoing transitions and reachable states from a specified state. Query Parameter `id` specifies the source state. Multiple instances of `id` return the combined subgraph.

 - `/<project-id>/subgraph`
Returns a custom subgraph between a specified set of states. States are specified with the query parameter `id`. Transistions between specified states are also returned.

 - `/0/projects`
Returns a list of all existing projects in the backend.

 - `/<project-id>/files`
Returns a list of all files in the project, that are stored in the backend.

 - `/<project-id>/file:<path>`
Returns the textual content of a file stored in the backend.

 - `/<project-id>/upload-model`
Loads a new model description to the backend. This is a POST request, requiring to post the file that is to be uploaded. If no project with the stated id exists, creates a new project as well.
This function is also used to overwrite existing files. This will create a new version of the model, which is then used as the active version.

 - `/<project-id>/upload-property`
Loads a new property description to the backend. This is a POST request, requiring to post the file that is to be uploaded. 
This function is also used to overwrite existing files. This will create a new version of the model, which is then used as the active version.

 - `/<project-id>/check`
Runs the model checking process. Takes a property as a query parameter to identify, which property should be checked. Will return a completion message, that signifies that the model checking process has been registered, not that it has started. Processes are finished at a first come first served basis.
You can attach multiple properties. This will lead to all of them being registered, and worked on one by one.

 - `/<project-id>/clear`
Dumps the current database for the project, and clears all active references to it in the backend. This will lead to every persistent information about the project, besides the stored files, to be removed. 


**Common Query Parameter**
 - `version`: When a users uploads a change to the model, the graph and database entries for the old models are not immediatly deleted. Instead you can access them via the `version` parameter. While all calls by default access the newest model, this parameter instead then targets a specified older version instead.

**The subgraph**
Many Requests return a subgraph as a result. This subgraph is returned as a JSON object, with the following structure:
```
    info:                       # global Information about the graph
        id: ...                 # project identifier
        stateInformation        # info about details of state nodes
        transitionInformation   # info about details of transition nodes
        schedulerInformation    # info about scheduler
    nodes:[
        {
            id: ...     # id of node. Comprised of a letter short for the type, followed by a unique number
            type: ...   # type of the node. Varies between state and transition
            name: ...   # name or label of the node. Optional
            details:    # Attached information for the pcp. Can be further identified with the stateInformation and transitionInformation fields
        },
        ...
    ]
    edges:[
        {
            source: ... # source node
            target: ... # target node
            label: ...  # visible label
        },
        ...
    ]
```
It is important to note that states and transitions are both nodes in the subgraph object. Edges in this graph run from a state to an outgoing transition with the chosen action as label, and from a transition to an outcome state with the probability of the outcome as its label.

#### Websocket

For communication with the frontend applications, the backend hosts a websocket on port `8082`. Here, every tool can send information about certain processes as a signal flag, and every other connected application will be notified of the event. Currently defined events include:
- `STATE_SELECTED`: The graph explorer notifies when a new state has been selected. Information includes the ids of all selected nodes