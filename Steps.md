# Morning Session:
## Introduction
Soft introduction to git, github, web-apps and workshop content.
<details>
<summary>Click to see more info</summary>

- Introductions
- Workshop scope
- Software requirements and account setups
- Project repo, timeline and checkpoints
- Git, Github and Github desktop
</details>

## Setup a node server
https://github.com/amitlzkpa/aectech2021-3dviewer/tree/checkpoint-1  
Set up the most basic http server.

<details>
<summary>Click to see the steps</summary>

### Set up a node project
[Video](https://www.youtube.com/watch?v=GDzM9iZ7eKI&start=0)
<details>
<summary>Code snippets</summary>
Navigate to a directory  
`cd "<FULL_PATH_TO_REPO>"`  

Initialize a node project  
`npm init`  

Initialize a git repo  
`git init`  
</details>

### Initialize git repository
[Video](https://www.youtube.com/watch?v=GDzM9iZ7eKI&start=36)
<details>
<summary>Code snippets</summary>
</details>

### Set up a node server
[Video](https://www.youtube.com/watch?v=GDzM9iZ7eKI&start=128)
<details>
<summary>Code snippets</summary>
</details>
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

## Integrate UI framework
Setup Vuetify on the front end to create new UI elements. see: [Install Vuetify npm package](https://vuetifyjs.com/en/getting-started/installation/#vue-cli-install)

Check out the branch here: https://github.com/tt-acm/aectech2021-3dviewer/tree/dev-vuetify-setup

## 3js Viewer Settings
Setup UI elements for updating viewer settings.

Check out the branch here: https://github.com/tt-acm/aectech2021-3dviewer/tree/dev-viewer-settings

---
# Afternoon Session

## Load 3dm model to the viewer
Add a sample 3dm model to local directory and load it into the 3js viewer.

<details>
<summary>Click to see the steps</summary>

- Add a local 3dm model
- 3dm loader setup (For converting rhino model elements into 3js objects)
- Import geometries from local 3dm model
</details>

Check out the branch here: https://github.com/tt-acm/aectech2021-3dviewer/tree/dev-3dm-loader

## Connect to a firebase setup
Setup firebase auth, db, and storage for authentication and uploading/downloading models.

<details>
<summary>Click to see the steps</summary>

- Install firebase(v8), firebaseui npm package.
- Add firebase reference to vue store.
- Consume these references on main dashboard.vue file.
</details>

## Upload a 3dm model
Build an upload UI, and then upload the referenced file to firebase storage.

<details>
<summary>Click to see the steps</summary>

- Implement Vuetify's [file upload UI](https://vuetifyjs.com/en/components/file-inputs/) to dashboard.vue 
- Upload selected rhino file to firebase storage, and save the record in firestore(Database).
</details>

## Download a 3dm model into the viewer
Retrieve an uploaded 3dm model from firebase storage, and load it into the viewer.

<details>
<summary>Click to see the steps</summary>

- Create a table of uploaded models using [Vuetify components](https://vuetifyjs.com/en/components/data-tables/).
- Use id extracted from user-selected model to find the corresponding record in firestore(database)
- Retrieve a link to download from such database record.
- Setup correct firebase storage permission to bypass CORS error to enable download directly from our vue front end.
- Download the rhino file into memory.
- Load the rhino file into the viwer.
</details>

## Manage sharing and access control through firebase db
Build out a simple control to toggle the visibility of models.

<details>
<summary>Click to see the steps</summary>

- Create a toggle for model visibility using [Vuetify Switches](https://vuetifyjs.com/en/components/switches/).
- Save the toggle value into a local variable called `isPublic`.
- Update corresponding record from firestore using value from `isPublic`.
</details>

## Deploye to firebase hosting