1) git clone this repo: 

```
git clone git@github.com:TeamMentor/TM_4_0_Design.git
```

![image](https://cloud.githubusercontent.com/assets/656739/5357555/f4336fda-7fa0-11e4-8d80-ed6dc66563b3.png)

2) cd into TM_4_0_Design and checkout Issue_80_Jade_Cleanup branch
```
cd TM_4_0_Design/
git checkout Issue_80_Jade_Cleanup 
```

![image](https://cloud.githubusercontent.com/assets/656739/5357605/800e8238-7fa1-11e4-8e02-32fcd7b0d81b.png)

3) confirm that commits match [lasted commits on GitHub](https://github.com/TeamMentor/TM_4_0_Design/commits/Issue_80_Jade_Cleanup)

```
git log graph --pretty=oneline -10
```

![image](https://cloud.githubusercontent.com/assets/656739/5357609/892e4a74-7fa1-11e4-91e2-fe75eca84ce6.png)

4) run npm install
```
npm install
``` 

![image](https://cloud.githubusercontent.com/assets/656739/5357645/0a0da572-7fa2-11e4-8944-d73b0d72ef93.png)

5) go into the build folder and also npm install
```
cd build
npm install
```
![image](https://cloud.githubusercontent.com/assets/656739/5357675/5185d852-7fa2-11e4-9d4d-c11bf057df03.png)

6) run build

```
npm run build
```

![image](https://cloud.githubusercontent.com/assets/656739/5357684/675fb7e2-7fa2-11e4-8da9-26ec401b1927.png)

7) go back to root, confirm that we have a new 'static' folder and start TM UI

```
cd ..
ls static
npm start
```
![image](https://cloud.githubusercontent.com/assets/656739/5357694/90a6f322-7fa2-11e4-93b8-5adca4d6f56a.png)

8) open a new Terminal window

![image](https://cloud.githubusercontent.com/assets/656739/5357729/f7c6a82c-7fa2-11e4-9c8c-e18ea7a235e9.png)

9) open TM UI in a browser to confirm that it is running ok
```
open http://127.0.0.1:1337
```
![image](https://cloud.githubusercontent.com/assets/656739/5357706/b12a5cb0-7fa2-11e4-812e-f7d47dcb8393.png)

10) back in the repo root, cd into the QA folder and run npm install
```
cd ~/GitHub_REPOS/_QA_Tests/9-dec-2014/TM_4_0_Design
cd QA
cd npm install
```
![image](https://cloud.githubusercontent.com/assets/656739/5357769/61ac751e-7fa3-11e4-9317-bc1771629674.png)

![image](https://cloud.githubusercontent.com/assets/656739/5357772/7a12757c-7fa3-11e4-8350-0efbc3308e32.png)

11) run tests
```
npm test
```
![image](https://cloud.githubusercontent.com/assets/656739/5364582/a4e24000-7fdc-11e4-81c4-5ce8a0753a01.png)

