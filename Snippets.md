
Navigate to a directory  
`cd "<FULL_PATH_TO_REPO>"`

Initialize a node project  
`npm init`


Initialize a git repo  
`git init`


Setup a git remote  
`git remote add origin "<YOUR_REPO_URL>"`


Add all changed files  
`git add --a`


Make a git commit  
`git commit -m "<YOUR_COMMIT_MESSAGE>"`


Push changes to remote  
`git push`


Push changes and link branches  
`git push -u origin <YOUR_BRANCH_NAME>`


Create an empty file  
`echo "" > index.js`

Basic nodejs server  
```
const http = require('http');

const requestListener = function (req, res) {
  res.writeHead(200);
  res.end('Hello, World!');
}

const server = http.createServer(requestListener);
server.listen(8080);
```

Install vue cli globally  
`npm install -g @vue/cli`

Setup a vue project in an existing npm project  
`vue create .`

Start vue development server  
`npm run serve`

Install backend packages  
`npm install concurrently dotenv express nodemon body-parser`

Sample express server  
```
require("dotenv").config();
const express = require("express");
const bodyParser = require("body-parser");

const DIR = "dist";
const PORT = process.env.PORT || 8080;

const app = express();
app.use(express.static(DIR));

app.use(bodyParser.urlencoded({ extended: false }));
app.use(bodyParser.json());

app.get("/api/test", function(req, res) {
  console.log("Received request");
  res.send("Test successful!");
});

app.listen(PORT, () => {
  console.log(`listening on ${PORT}`);
});
```

Vue config file  
```
require("dotenv").config();

const PORT = process.env.PORT || 8080;

module.exports = {
  devServer: {
    proxy: {
      "/api/": {
        target: `http://localhost:${PORT}/`,
        logLevel: "debug",
      },
    },
  },
};
```

Build vue project for production  
`npm run build`

