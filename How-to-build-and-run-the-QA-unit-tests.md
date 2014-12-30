1) git clone this repo: 

```
git clone git@github.com:TeamMentor/TM_4_0_Design.git
```

![image](https://cloud.githubusercontent.com/assets/656739/5581636/7fd5ed96-9055-11e4-9c87-ed72a7450dee.png)

2) cd into TM_4_0_Design and run npm install
```
cd TM_4_0_Design/
npm install
``` 
![image](https://cloud.githubusercontent.com/assets/656739/5581661/c63c2a20-9055-11e4-8a38-41a2ac684679.png)
![image](https://cloud.githubusercontent.com/assets/656739/5581662/ce3a4a90-9055-11e4-889a-656e86201d86.png)

3) start TM

```
npm start
```

![image](https://cloud.githubusercontent.com/assets/656739/5581680/14f80508-9056-11e4-9c7a-e0e0b7a5c66d.png)

4) open a new Terminal window and open TM UI in a browser to confirm that it is running ok

```
open http://127.0.0.1:1337
```

![image](https://cloud.githubusercontent.com/assets/656739/5581733/cb626c16-9056-11e4-976d-5790fe2deb67.png)

![image](https://cloud.githubusercontent.com/assets/656739/5357706/b12a5cb0-7fa2-11e4-812e-f7d47dcb8393.png)

5) back in the repo root, cd into the QA folder and run npm install
```
cd ~/GitHub_REPOS/_QA_Tests/30-dec-2014/TM_4_0_Design
cd QA
cd npm install
```

![image](https://cloud.githubusercontent.com/assets/656739/5581784/6cd4277e-9057-11e4-924c-b14616b9c052.png)

![image](https://cloud.githubusercontent.com/assets/656739/5581785/74ede1ca-9057-11e4-884f-8c4f253631bb.png)

6)run tests (with a chrome/NWR window opening up)
```
npm test
```
![image](https://cloud.githubusercontent.com/assets/656739/5581804/bfd5f358-9057-11e4-8ca4-2bdf97143107.png)

Note: there might be a couple tests that are failing, but most should pass

![image](https://cloud.githubusercontent.com/assets/656739/5581814/d6c2e68e-9057-11e4-833e-faa29dd8328a.png)

There are two possible reasons for these tests:

1. you need to also install and run the graphDb, see [[How to build and run the GraphDB]]
2. this has not been done [Add special test to 'wake-up' TeamMentor 3.5 server](https://github.com/TeamMentor/TM_4_0_Design/issues/172) 