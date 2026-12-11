---
title: "Editor"
description: "VS-Code Plugin"
---

The editor for PMC-VIS is a Visual Studio Code extension that provides syntactic and semantic highlighting to model specification, allows the user to manage the existing projects and the models within, and adds additional highlighting information depending on the state of other frontend tools.

The source files for the editor can be found in `src/editor`. If you add the folder as a project in vs-code, the editor itself should already provide you with the capability to start the extension in debug mode. For more information about general API of vs-code extension, see [here](https://code.visualstudio.com/api).

The package mainly consists of the following files:

```
src
├── communication.js        # Manages the websocket, by which the frontend tools communicate with each other.
├── connectionView.js       # Manages the TreeView that shows the current Projects and available files in the backend
├── constants.js            # Stores constant values used in multiple other files
├── decorations.js          # Establishes Color highlighting and Hover over Information provided by the current state
├── main.js                 # The main file that vs-code accesses to initialize the package. Add all new components to the subscriptions here, so vs-code can access them
├── stateView.js            # Shows the currently selected states in other frontend application. Use to control witch highlighting is shown
├── tokens.js               # Tokenizer that provides semantic highlighting to PRISM files
└── virtualFile.js          # Implements the virtual filesystem used to access and modify files in the backend.
```


When making changes to the subscriptions in `main.js`, always make sure to apply the changes graphically in `package.json`.