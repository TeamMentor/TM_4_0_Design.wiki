This is how to install the [TM_4_0_GraphDB](https://github.com/TeamMentor/TM_4_0_GraphDB) on OSX/Linux/Windows (On Windows use the Git Bash shell for the steps below)

0. On Windows only, if running npm for the first time create an npm directory in AppData\Local
```
mkdir /Users/<Username>/AppData/Local/npm
```

1. clone repo and install dependencies

```sh
git clone git@github.com:TeamMentor/TM_4_0_GraphDB.git
cd TM_4_0_GraphDB
npm install
```

2. Generate .tm.conifg.json config file with the right github library repository in a directory below TM_4_0_GraphDB

```
cd ..
vi .tm.config.json
```

Copy and paste the below into the config file. 

Note that this sets the library to be Lib_UNO, for which you will need appropriate github credentials. You may also replace it with Lib_Vulnerability library, which is our free version.

Also note that this will put the cached content into TM_4_0_GraphDB/.tmCache/_TM_3_5_Content

```
{
  "tm_3_5_Server": "https://tmdev01-uno.teammentor.net",
  "content_Folder": "./.tmCache/_TM_3_5_Content",
  "default_Repo": "https://github.com/TMContent/Lib_UNO.git",
  "current_Library": "Lib_UNO"
}
```

3. Save the config file, cd to the TM_4_0_GraphDB directory and run tests

```
cd TM_4_0_GraphDB
npm test
```

If you are using Lib_Uno, you will be asked for github credentials. Input them when requested. The tests will download the library and make all the necessary preparations to run the server. 

4. Validate that tests completed successfully. You should see that none of the tests failed.
,,,
  ․ utils | Data-Import-Util.test core graph_From_Data: 0ms
  ․ utils | Data-Import-Util.test core graph_From_Data (subject with long string): 0ms

  163 passing (26s)
  2 pending
```

5. Start the server

```
npm start
```

If you are still having issues, take a look at the "Errors with the GraphDB" section of [[Troubleshooting running QA scripts]]


###prune TM 3.5 db for test users log data

Here is a script that does it

```csharp
var userName   = "autotest2"; //"tm4bot"
var tmUser     = userName.tmUser(); 
tmUser.UserActivities.Clear();
tmUser.Sessions.Clear();
return tmUser. event_User_Updated();

//using TeamMentor.CoreLib;
//O2Ref:TeamMentor.Schemas.dll
//O2Ref:TeamMentor.Users.dll
//O2Ref:TeamMentor.Asmx.dll

//https://tmdev01-uno.teammentor.net/rest/tbot/run/User_Raw?user=tm4bot
```