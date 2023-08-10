# Installation

## First steps

You should install Node.js. I suggest to install an IDE (for example Visual-Code) too.


## Vite

we will use vite for the project creation.
You can create the project with the following command in the terminal:

![_1](https://github.com/laszloralis/Client/assets/77840450/8d569d4c-e636-40c5-90c5-b4363e823e7b)

you will be prompted for a project name:

![_2](https://github.com/laszloralis/Client/assets/77840450/f89fe09f-496f-42d1-ba8d-8180798ac49f)

After the name you can select the the framework (please select React with the cursor buttons, and submit it with enter):

![_3](https://github.com/laszloralis/Client/assets/77840450/3359ce4b-d2a6-48d1-883c-7c5b732629bd)

variant (please select JavaScript):

![_4](https://github.com/laszloralis/Client/assets/77840450/a3d546cb-cc6e-40d2-bef8-e433db0a1e86)

The project will be created in a few seconds. 

![_5](https://github.com/laszloralis/Client/assets/77840450/7f1f4be5-f1d5-497d-9cfa-178fc0a2b09d)

after the project creation you should open the project directory and install the dependencies with

`npm install`

## Additional libraries

After the project creation you should install some additionl libraries:

### 1.) Chakra (user interface)

You can install it from the consol:

`npm i @chakra-ui/react @emotion/react @emotion/styled framer-motion`

### 2.) Websocket (for the websocket communication)

`npm install websocket`

## Git Repo

### Preparations

- go to the project directory
- delete the following directories: 'public' and 'src'
- also delete the 'index.html' file

### Git-Bash

start the git bash in the project directory and use the following commands:

`$ git init`
`$ git remote add origin https://github.com/laszloralis/Client.git`
`$ git fetch`
`$ git checkout master`


Thats it! You can start run a development-build with

`npm run dev`










