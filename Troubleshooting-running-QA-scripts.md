Here are a number of issues that can occur when running [[How to build and run the QA unit tests]]

### Error: "Chosen tab does not support inspection"

This means that there is already an running browser under the control of an QA script. The Browser (i.e. chrome as wrapped by [node-webkit-repl](https://github.com/o2platform/node-webkit-repl)) is currently set to listen on port 57777. The problem is that there is an limitation with Chrome Dev tools where only one connection is allowed.

To confirm the issue you can run ```curl http://127.0.0.1:57777/json``` and if the result should be something like:

```
[ {
   "description": "",
   "id": "9B18C94F-3446-87CC-0668-12268C167AA3",
   "title": "TEAM Mentor 4.0 (Html version)",
   "type": "page",
   "url": "http://localhost:1337/"
} ]
```
For reference, when all is good (and you are able to connect to the open browser window), you should see something like:

```
[ {
   "description": "",
   "devtoolsFrontendUrl": "/devtools/devtools.html?ws=127.0.0.1:57777/devtools/page/9B18C94F-3446-87CC-0668-12268C167AA3",
   "id": "9B18C94F-3446-87CC-0668-12268C167AA3",
   "title": "TEAM Mentor 4.0 (Html version)",
   "type": "page",
   "url": "http://localhost:1337/getting-started/index.html",
   "
```
