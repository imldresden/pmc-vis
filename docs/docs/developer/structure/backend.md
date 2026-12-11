---
title: "Backend"
description: "PMC-Vis Backend"
---

The Backend server functions as the manager of information about the MDP, be it its textual description, its graph or attached properties and model checking results. The server is a RESTful http-server with an integrated database for persistent storage of model info.

The source files can be found in `src/backend/server`. The rest of the `src/backend` directory is intended for applications that may be run by the server, like PRISM. It should be structured something like this:

```
├── bin
│   ├── initdb  # Script that initializes the db
│   └── run     # Script starting the Backend
├── db          # The postgres db. Does not exist without running initdb
├── lib         # External Libraries
├── src         # The java src files
│   └── main
│       ├── documentation   # Generated java documentation
│       └── java            # Core source files
│           └── prism
│               ├── api     # Specification for JSON Objects used for http communication
│               ├── cli     # Client side calls
│               ├── core    # Core functions
│               │   ├── Computation # Interface for attaching other computation
│               │   ├── Property    # Specification for Properties
│               │   ├── Scheduler   # Specification for Scheduler
│               │   ├── Utility     # Misc Utility Functions
│               │   ├── Model.java          # Class handling all Functionality for a single MDP
│               │   ├── ModelChecker.java   # Interface to the PRISM model checker
│               │   ├── ModelParser.java    # Parsing Methods
│               │   ├── Namespace.java      # Static class containing shared keywords between classes
│               │   └── Project.java        # Class handling all functionality of a Project (consisting of one or more MDPs)
│               ├── db      # Database Functions
│               │   └── mappers     # Mapping Functions outputting database Rows into specific formats
│               ├── misc
│               ├── resources   # Specification of HTTP interface
│               └── server      # Lifecycle control
├── target      # The directory maven builds everything in. Does not exist without running mvn
├── volume      # The storage location for project files
│   ├── 0       # The default Project. Should always exist
│   └── ...     # More Project may exist here
├── Dockerfile          # Dockerfile for Starting the backend in Docker
├── DockerDefault.yml   # Configuration used by the Dockerfile
├── PRISMDebug.yml      # Configuration with additional log output
├── PRISMDefault.yml    # Default Configuration
├── README.md           
└── pom.xml             # Maven specification
```
