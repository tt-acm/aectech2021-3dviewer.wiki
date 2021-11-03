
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