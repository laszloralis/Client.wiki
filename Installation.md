# First steps

You should install **Node.js**. I suggest you also install an IDE (e.g. **Visual-Code**).
You will also need Git to download the repository (Alternatively, you can download the source as a zip file).

# Vite

We will use vite to create the project. If Node.js is installed, you can create the project with the following command in the terminal:

![_1](https://github.com/laszloralis/Client/assets/77840450/8d569d4c-e636-40c5-90c5-b4363e823e7b)

You will be asked for a project name:

![_2](https://github.com/laszloralis/Client/assets/77840450/f89fe09f-496f-42d1-ba8d-8180798ac49f)

Next you can select the framework (please select **React**):

![_3](https://github.com/laszloralis/Client/assets/77840450/3359ce4b-d2a6-48d1-883c-7c5b732629bd)

Variant (please select **JavaScript**):

![_4](https://github.com/laszloralis/Client/assets/77840450/a3d546cb-cc6e-40d2-bef8-e433db0a1e86)

The project will be created in a few seconds. 

![_5](https://github.com/laszloralis/Client/assets/77840450/7f1f4be5-f1d5-497d-9cfa-178fc0a2b09d)

After creating the project, you should open the project directory and install the dependencies with

`npm install`

# Additional libraries

After the project creation you should install some additionl libraries...

## Chakra (user interface components)

You can install it from the console:

`npm i @chakra-ui/react @emotion/react @emotion/styled framer-motion`

## Websocket (websocket communication library)

`npm install websocket`

# The git repository

Instead of cloning, we should fetch the repository, because our destination directory is not empty.

## Preparations

- go to the project directory
- delete the following directories: '**public**', '**src**'
- also delete the file '**index.html**'

## Git-Bash

Start the git bash in the project directory and use the following commands:

`$ git init`

`$ git remote add origin https://github.com/laszloralis/Client.git`

`$ git fetch`

`$ git checkout master`


That's it!

# Run (development)
 
You can run a development build with

`npm run dev`

(The **Server** must be running on your computer!)

# Run (latest build)

You can find the latest build at the following link:

[**Latest build**](https://the-key-test-application.netlify.app/)

(The **Server** must be running on your computer!)
