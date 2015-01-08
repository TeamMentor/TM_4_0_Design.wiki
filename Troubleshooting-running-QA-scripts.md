Here are a number of issues that can occur when running [[How to build and run the QA unit tests]]

### "Errors with the GraphDB"

When having issues with the GraphDB (which is a bit temperamental at the moment), start by checking the state of its graphs. Namely:

1) http://localhost:1332/data/tm-uno/queries/graph-wide

![image](https://cloud.githubusercontent.com/assets/656739/5665237/eacb45a6-974e-11e4-81d3-78289d146f77.png)

and

2) http://localhost:1332/data/tm-uno/query/graph-wide?show=Logging

![image](https://cloud.githubusercontent.com/assets/656739/5665173/875fce38-974e-11e4-871e-731a6d0b42a9.png)

note the numbers on the edges (they are important since they represent the articles that exist on each 
query). If you see NA here, there is something wrong with the data loaded:

![image](https://cloud.githubusercontent.com/assets/656739/5665211/b8d3a7dc-974e-11e4-9019-9ac92d1cba5f.png)


If your graphs don't look like the images above, you might need to reload the data, see instructions here [How to build and run the GraphDB](https://github.com/TeamMentor/TM_4_0_Design/wiki/How-to-build-and-run-the-GraphDB)

Also check if you have the **.tm-Config.json** file,as described in [Support storage of auto tokens in local config file](https://github.com/TeamMentor/TM_4_0_Design/issues/178). If you don't, your local server will not be able to download content from the up-stream TM server, and you should get an error similar to [Error in TM_4_0_GraphDB : cannot call next() after end()](https://github.com/TeamMentor/TM_4_0_Design/issues/219)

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
