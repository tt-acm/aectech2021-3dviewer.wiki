Welcome to the Build a Web-based 3D Viewer workshop. This workshop will walk you through the process of building a web-based 3D model viewer to visualize and share 3D models with your team. Starting from the ground up, the course will cover how to build a simple nodejs backend server, serving a Vue based frontend with firebase. Next, we set up the database and authentication which will allow users to upload and store 3D models. Finally, with the model in place, the focus will shift to the frontend, building a threejs based model viewer with sharing and commenting functionality. 

Please install the following on your machine before starting.
## Software Requirement
- [Node 14.18.1](https://nodejs.org/en/download/)
- [Visual Studio Code](https://code.visualstudio.com/download)
- [Git](https://git-scm.com/downloads)
- [Rhino](https://www.rhino3d.com/)

## Stack
- node (14.18.1)
- vue (2.6.11)
- firebase (8.10.0)
- firebaseui (5.0.0)
- threejs (0.133.1)


# Steps

## Setup a node server
https://github.com/amitlzkpa/aectech2021-3dviewer/tree/checkpoint-1  
Set up the most basic http server.

<details>
<summary>Click to see the steps</summary>

- [Set up a node project](https://www.youtube.com/watch?v=GDzM9iZ7eKI&start=0)
- [Initialize git repository](https://www.youtube.com/watch?v=GDzM9iZ7eKI&start=36)
- [Set up a node server](https://www.youtube.com/watch?v=GDzM9iZ7eKI&start=128)
</details>

## Setup a Vue project
https://github.com/amitlzkpa/aectech2021-3dviewer/tree/checkpoint-2  
Set up a Vue project with proxy to connect to backend server.

<details>
<summary>Click to see the steps</summary>

- [Set up vue for the project](https://www.youtube.com/watch?v=ZEl3vwB5AF4)
- [Set up vue proxy](https://www.youtube.com/watch?v=mxIndWlo1tg)
- [Connect frontend and backend](https://www.youtube.com/watch?v=FIwH-dAiRp8)
</details>

## Integrate threejs viewer
https://github.com/amitlzkpa/aectech2021-3dviewer/tree/checkpoint-3  
Add a Vue component for a threejs viewer.

<details>
<summary>Click to see the steps</summary>

- [Threejs introduction](https://www.youtube.com/watch?v=sOyg-7FIkiI)
- [Create a vue component for threejs](https://www.youtube.com/watch?v=URSJLT-Y0rw)
- [Update scene on click](https://www.youtube.com/watch?v=Y7H_m9LScSA)
- [Load 3D models to the scene](https://www.youtube.com/watch?v=1JtSRkAINkY)
</details>

## Load 3dm model to the viewer
## Connect to a firebase setup
## Use component framework
## Upload a 3dm model
## Mange sharing and access control through firebase db
## Comment on model element and save to firebase db