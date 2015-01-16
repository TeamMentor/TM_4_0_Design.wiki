This is how to install the [TM_4_0_GraphDB](https://github.com/TeamMentor/TM_4_0_GraphDB) on OSX

1. clone repo, install dependencies and start server

```sh
git clone git@github.com:TeamMentor/TM_4_0_GraphDB.git
cd TM_4_0_GraphDB
npm install
npm run dev
```

2. Create a user and generate an auth token for the user in TM 3.5 backend

To create token.

1. Create the user
2. Execute the below from this link: https://tmdev01-uno.teammentor.net/html_pages/ControlPanel/CSharp_REPL/Repl.html

NOTE: Use the appropriate 3.5 backend URL above and  replace "username" with the username created in the script below, make sure to keep the quotes.

```csharp
var tmUser     = "<username>".tmUser();
var authToken  = tmUser.add_AuthToken();
return authToken;

//using TeamMentor.CoreLib;
//O2Ref:TeamMentor.Schemas.dll
//O2Ref:TeamMentor.Users.dll
//O2Ref:TeamMentor.Asmx.dll
```

3. Put the generated token into the config file .tm-Config in the root directory of GraphDB
File should look like this.

```json
{
  "tm_User": {
                "username": "<tm_userName>",
                "token": "<token>"
             }
}
```


2. trigger a DB load and rebuild (first time this might take about 1m)

```sh
http://127.0.0.1:1332/data/tm-uno
```
which will build the DB and look like this (first time might take about 1 or 2 minutes)

![image](https://cloud.githubusercontent.com/assets/656739/5497163/ad4678f2-8706-11e4-9bf9-7520a527dab3.png)

3. confirm that is loaded ok:
```
http://127.0.0.1:1332/data/tm-uno/queries/graph-wide
```
![image](https://cloud.githubusercontent.com/assets/656739/5497179/db4ecdd0-8706-11e4-9fe3-c43a5f6eaf51.png)


Note: if you are on windows, see [this comment](https://github.com/TeamMentor/TM_4_0_Design/issues/81#issuecomment-65005518) for more detailed instructions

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