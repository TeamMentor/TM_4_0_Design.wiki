The installation and running of TM 4.0 Under windows is a bit more involved than running it in Linux or OSX. This instructions explain how to run TM 4.0 as a user, in a console window. It does not explain how to set up TM 4.0 as a service.

## Installation on Windows Server 2012 requires:
1. Install NodeJS (v0.10.33 at time of writing)
2. Create a directory in C:\Users<UserName>\AppData\Roaming\npm
3. Install Microsoft Visual Studio Express 2013 for Windows and all related components. Do not bother to actually run it or activate it.
4. Install Python version 2.x.x (2.7.8 at time of writing) DO NOT install 3.x.x series.
5. Clone the TM-GrapDB repo: https://github.com/TeamMentor/TM_4_0_GraphDB
6. Clone the NodeTM repo: https://github.com/TeamMentor/TM_4_0_Design
7. Run npm install in both the GraphDB and NodeTM directories you cloned above
8. GraphDB can be started with npm start
9. NodeTM needs to be started with the following line
node.exe node_modules/supervisor/lib/cli-wrapper.js -i node/tests/ --extensions 'coffee,js' node/server.js
10. Latest data from tm-uno is cached by calling
GrapDB-URL:1332/data/tm-uno
11. Following step 7 (npm install - compilation of all the dependencies) the cloned directories can be copied to a different server, without VS Studio Express or Python Installed (NodeJS still needs to be installed). Everything will still run as long as the server architecture is the same as it was compiled on. 