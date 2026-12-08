---
title: "FAQ"
description: "Frequently asked questions"
---
Here a collection of common questions/problems people had while trying to develop new functionalities for PMC-VIS

### Development Questions:
#### How do I add another visualization to PMC-VIS?
You can write an independent visualization-tool that can be opened in the browser (we recommend something based on node), and interact with the rest of PMC-VIS in the following way:
1. Load information about the current model via the Restful https connection. The interface can provide detailed information about single states, specific sub-graphs as well as the entire model if necessary.
2. Attach to the websocket if you need to share more information with the other visualization-tools
More in [Communication](structure/communication.md)

#### How do I start single parts of PMC-VIS separately?
Assuming you installed all tools [locally](/user/install.md).

First, you will need to start the backend, since all other components rely on the information transmitted from there. This can be dealt with by running first the script `src/backend/server/bin/initdb` to initialize the database (this only needs to be done once), and then running `src/server/bin/run` to start the server.

Afterwards you can start the vis-tools in a separate terminal. 

#### Where do I start with adding features to the backend?
The source-code for the backend can be found in `src/backend/server/src/main/java/prism`. 
- `core/Project.java` and `core/Model.java` gather all the functions that can be called for a project/model in the project. 
- `resources` contains the specifications for the REST-full communication. If you need new functions, add them here to access them from the frontend.
- `api` contains all the objects that are transmitted (in `json` format created by *jackson*) via the resources.
- `server` contains the lifecycle of the backend. The class that initializes the server is `PRISMServerApplication`.

#### How do I add further analysis tools to the backend?
There exists an interface for this purpose in `core/Computation/DataProvider.java` and `core/Computation/DataProviderTask.java`. Simply follow these steps:

1. Install your tool that needs to be called in `src/backend/<Toolname>`.
2. Implement an extension of the abstract `DataProviderTask`. Here you need to specify how to call your tool, what the potential min and max values are your tool might return, and how to recognize that your tool is running properly. Use the provided function `writeToDatabase` to write your tool output to the persistent storage.
3. Add your tool to the configuration file you are running with (which is normally `src/backend/server/DockerDefault.yml` for Docker calls, and `src/backend/server/PRISMDefault.yml` for local installation). 

After these steps, the frontend should now show a new category in the sidebar, where PMC-VIS can run your tool, and add the results to the PCP. Overwrite other functions of `DataProviderTask` for more functionality. You can find some examples in the package.

### Common Problems and Errors:
#### During Runtime, Model Checking does not seem to finish
This normally happens when the backend runs into an unknown error during model-checking or writing into the database. Check the backend logs to find out what broke.
#### At startup, the backend throws a database error
This sometimes happens when trying to connect to an existing database, which no longer confirms to the current state of PMC-VIS (normally because the backend server did not shut down properly). Delete the postgres database (found in `src/backend/server/db`), and run the script `src/backend/server/bin/initdb` to initialize a fresh database.

