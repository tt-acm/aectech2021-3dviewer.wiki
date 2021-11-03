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

Check out the branch here: https://github.com/tt-acm/aectech2021-3dviewer/tree/workshop-start

## Setup a node server
Set up the most basic http server.  

<details>
<summary>Click to see the steps</summary>

- [Set up a node project](https://www.youtube.com/watch?v=GDzM9iZ7eKI&start=0)
- [Initialize git repository](https://www.youtube.com/watch?v=GDzM9iZ7eKI&start=36)
- [Set up a node server](https://www.youtube.com/watch?v=GDzM9iZ7eKI&start=128)
</details>

Check out the branch here: https://github.com/tt-acm/aectech2021-3dviewer/tree/workshop-node-server  
`npm i`  
`npm start`  

## Setup a Vue project
Set up a Vue project with proxy to connect to backend server.  

<details>
<summary>Click to see the steps</summary>

- [Set up vue for the project](https://www.youtube.com/watch?v=ZEl3vwB5AF4)
- [Set up vue proxy](https://www.youtube.com/watch?v=mxIndWlo1tg)
- [Connect frontend and backend](https://www.youtube.com/watch?v=FIwH-dAiRp8)
</details>

Check out the branch here: https://github.com/tt-acm/aectech2021-3dviewer/tree/workshop-vue-setup  
`npm i`  
`npm run dev`  

## Integrate threejs viewer
Add a Vue component for a threejs viewer.

<details>
<summary>Click to see the steps</summary>

- [Threejs introduction](https://www.youtube.com/watch?v=sOyg-7FIkiI)
- [Create a vue component for threejs](https://www.youtube.com/watch?v=URSJLT-Y0rw)
- [Update scene on click](https://www.youtube.com/watch?v=Y7H_m9LScSA)
- [Load 3D models to the scene](https://www.youtube.com/watch?v=1JtSRkAINkY)
</details>

Check out the branch here: https://github.com/tt-acm/aectech2021-3dviewer/tree/workshop-threejs-setup  

## Integrate UI framework
Setup Vuetify on the front end to create new UI elements. see: [Install Vuetify npm package](https://vuetifyjs.com/en/getting-started/installation/#vue-cli-install)

Check out the branch here: https://github.com/tt-acm/aectech2021-3dviewer/tree/workshop-vuetify-setup

## 3js Viewer Settings
Setup UI elements for updating viewer settings.

Check out the branch here: https://github.com/tt-acm/aectech2021-3dviewer/tree/workshop-viewer-settings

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

Check out the branch here: https://github.com/tt-acm/aectech2021-3dviewer/tree/workshop-3dm-loader

## Connect to a firebase setup
Setup firebase auth, db, and storage for authentication and uploading/downloading models.

<details>
<summary>Click to see the steps</summary>

- Install firebase(v8), firebaseui(v5) npm package. `npm install firebase@8.10.0 firebaseui@5.0.0`
- Add firebase reference to vue store.
- Consume Firebase Auth for authentication, see [here](https://firebase.google.com/docs/auth/web/firebaseui)
- Consume these references on SiteNav.vue for authentication.
</details>

Check out the branch here: https://github.com/tt-acm/aectech2021-3dviewer/tree/workshop-firebase-setup

## Upload a 3dm model
Build an upload UI, and then upload the referenced file to firebase storage.

<details>
<summary>Click to see the steps</summary>

- Implement Vuetify's [file upload UI](https://vuetifyjs.com/en/components/file-inputs/) to dashboard.vue. Entire upload dialog can be found [here](https://github.com/tt-acm/aectech2021-3dviewer/wiki/Snippets#upload-dialog)
- Upload selected rhino file to firebase storage. [Code Snippets](https://github.com/tt-acm/aectech2021-3dviewer/wiki/Snippets#upload-a-file-to-storage)
- Save the record in firestore(Database). [Code Snippets](https://github.com/tt-acm/aectech2021-3dviewer/wiki/Snippets#insert-a-db-record)
</details>

## Download a 3dm model into the viewer
Retrieve an uploaded 3dm model from firebase storage, and load it into the viewer.

<details>
<summary>Click to see the steps</summary>

- Create a dialog showing all available models
- Use id extracted from user-selected model to find the corresponding record in firestore(database)
- Retrieve a link to download from such database record. [See Snippets](https://firebase.google.com/docs/storage/web/download-files#cors_configuration)
- Setup correct firebase storage permission to bypass CORS error to enable download directly from our vue front end.
- Load the downloaded rhino file into the viewer.
</details>

Note: you might run into CORS error while downloading the file in the browser, check out [this documentation](https://firebase.google.com/docs/storage/web/download-files#cors_configuration) or our snippets (in case if you failed to download Google Cloud SDK). A walkthrough video is also available at the link below.  
[AECTech2021 Workshop - Firebase storage CORS settings](https://youtu.be/MeiDNhehStY)

Check out the branch here: https://github.com/tt-acm/aectech2021-3dviewer/tree/workshop-storage-setup

## Manage sharing and access control through firebase db
Build out a simple control to toggle the visibility of models.

<details>
<summary>Click to see the steps</summary>

- Create a toggle for model visibility using [Vuetify Switches](https://vuetifyjs.com/en/components/switches/). [See snippets](https://github.com/tt-acm/aectech2021-3dviewer/wiki/Snippets#model-sharing-dialog)
- Save the toggle value into a local variable called `isPublic`.
- Update the corresponding record from firestore using value from `isPublic`. [See snippets](https://github.com/tt-acm/aectech2021-3dviewer/wiki/Snippets#update-a-db-record)
</details>

Check out the branch here: https://github.com/tt-acm/aectech2021-3dviewer/tree/workshop-access-control

## Deploy to firebase hosting
- Install firebase CLI by running  `npm install -g firebase-tools`
- Log in by running `firebase login`
- Setup hosting by running `firebase init hosting`, then choose one of your firebase project.
- Answer questions in the following way:
```
? What do you want to use as your public directory? dist
? Configure as a single-page app (rewrite all urls to /index.html)? Yes
? Set up automatic builds and deploys with GitHub? No
? File dist/index.html already exists. Overwrite? Yes
```
- Firebase init finished running, you can build your project by running `npm run build`, to compile all of your code into the dist folder.
- Finally, deploy your website by running `firebase deploy --only hosting` !

[Enable third party cookies for Google login](https://youtu.be/_Lp6Z9Npr74)
