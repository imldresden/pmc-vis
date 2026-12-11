---
title: "Install"
description: "Installing PMC-VIS"
---
## Install

There are multiple ways one can install PMC-VIS on their own machine.

### Docker Installation (Recommended)
Requirements:
1. Active Docker Daemon (min 2GB RAM, recommended 4+GB RAM)
2. A chromium-based browser (e.g., Google Chrome)
----------------------------
To install follow these steps:
1. Download PMC-VIS
2. Open a terminal in the directory `<Download Path>/src`
3. Run `docker compose up` to start the server. This will take a lot of time on the first start, and will require an active and stable internet connection.
   - Adding the `-d` flag detaches the running system
   - Adding the `--build` flag rebuilds docker images as if you would start PMC-VIS for the first time
   - Running `docker compose down` stops the system
   - Running `docker image prune` removes dangling images, cleaning up some space.
3. Visit `http://localhost:3002` in your Browser to connect to PMC-VIS
   - Some example projects are already included

----------------------------

### Local installation:
Requirements: 
1. GNU make
2. gcc
3. JDK 11
4. git, 
5. NodeJS v. 16+
6. postgres v14
----------------------------
To install follow these steps. All three components need to be installed separately:
1. Download PMC-VIS
2. Install the Backend:
    - new terminal, go to: `src/backend/`
      - run: `git clone https://github.com/prismmodelchecker/prism` to download prism
      - go to: `src/backend/prism/prism`
      - run: `git checkout c541affb994f3`
      - run: `make` to build prism
    - go to: `src/backend/server/`
      - run: `mvn dependency:copy-dependencies` to download dependencies
      - run: `mvn package` to build server
      - run: `./bin/initdb` to initialize the database
      - run: `./bin/run server PRISMDefault.yml` to start server
        - or run: `./bin/run server PRISMDebug.yml` to start sever in debug mode
    - server at `localhost:8080`
3. Install the Graph View:
    - new terminal, go to: `src/frontend/`
      - run: `npm install` to build server
      - run: `npm run dev` to start server
    - web vis at `http://localhost:3000`
4. Install the Editor:
  - install vscode (https://code.visualstudio.com/)
  - new terminal, go to: `src/editor/`
    - run: `npm install` to build the extension
    - run: `vsce package` to package the extension
    - run: `code --install-extension PMC-VIS-0.0.1.vsix` to install the extension to vscode
  - **Note**: Installing pmc-vis like this means the editor extension is integrated into the installed vscode instance instead of a seperate web-app. This means you can replace all mentions of `http://localhost:3002` in further tutorials with the installed vscode instance.

----------------------------