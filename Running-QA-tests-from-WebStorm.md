Once TM Design and TM Graph are installed (see [[How to build and run the QA unit tests]] and [[How to build and run the GraphDB]]) the next step is to set up an IDE to run the tests and write code (this page shows how to setup that environment if using WebStorm)

> See [See http://blog.diniscruz.com/2015/01/achieving-98-code-coverage-by-running.html ](http://blog.diniscruz.com/2015/01/achieving-98-code-coverage-by-running.html) for a video of this environment in action

#### 14 steps to get you writing tests with real-time feedback

1) In WebStorm splash page (or the File menu, if already opened), chose the 'open' option

![image](https://cloud.githubusercontent.com/assets/656739/5581985/479f89aa-905a-11e4-8b2b-32c8a72a55f0.png)

2) pick the folder with the clone from [[How to build and run the QA unit tests]]

![image](https://cloud.githubusercontent.com/assets/656739/5582000/7a775ce0-905a-11e4-853b-dc73c1a8c8c0.png)

3) which should look like this when loaded:

![image](https://cloud.githubusercontent.com/assets/656739/5582003/91ec3918-905a-11e4-8b9d-495030266e41.png)

4) open the menu option **Run** > **Edit Configurations...**

![image](https://cloud.githubusercontent.com/assets/656739/5582014/a3c70ce4-905a-11e4-886b-be9aa154717b.png)


5) add a new mocha test

![image](https://cloud.githubusercontent.com/assets/656739/5582030/d43942f2-905a-11e4-9cbc-0e75a4ec901f.png)

6) with these values:

* Name: **QA Tests**
* ... default values ...
* Extra Mocha options: **--compilers coffee:coffee-script/register**
* Test Directory: (pick the **TM_4_0_Design/QA/tests** folder)

![image](https://cloud.githubusercontent.com/assets/656739/5582054/32760bb6-905b-11e4-95a1-14db4775147a.png)

7) run tests 

![image](https://cloud.githubusercontent.com/assets/656739/5582058/46f2de34-905b-11e4-9218-b0e238483800.png)

8) which should open a runner window at the bottom on the screen

![image](https://cloud.githubusercontent.com/assets/656739/5582063/63c4fbc8-905b-11e4-9eba-8c371ad89d8a.png)

9) resize the WebStorm and [NWR](https://github.com/o2platform/nwr) so that they are side by side like this:

![image](https://cloud.githubusercontent.com/assets/656739/5582073/9502a1d6-905b-11e4-9770-e4e522f8c3bf.png)

10) ensure that the GraphDB is running (which is why there were a couple failed tests above)

![image](https://cloud.githubusercontent.com/assets/656739/5582104/eb803adc-905b-11e4-95a5-f96a85b132a7.png)

11) when making changes, it is better to just run a suite of tests or just one test, which is done using the **only** method call

Adding the **only** to an **describe** ...

![image](https://cloud.githubusercontent.com/assets/656739/5582118/3a38f308-905c-11e4-8a12-7b9c4a80e245.png)

...will run that suite of tests

![image](https://cloud.githubusercontent.com/assets/656739/5582120/4b434b58-905c-11e4-947c-138e1afe9f24.png)

Adding the **only** to an **it** ...

![image](https://cloud.githubusercontent.com/assets/656739/5582132/7306cb1a-905c-11e4-87e3-1ec4d362c4eb.png)

... will only run that test

![image](https://cloud.githubusercontent.com/assets/656739/5582134/7e98c1ea-905c-11e4-987c-ee3d8c91c4d7.png)

note that the **only** on the **describe** will win over the **only** on the **it** (see [describe.only matches more that one describe test suite](https://github.com/mochajs/mocha/issues/1481) )

12) since the tests execute really quickly, I also tend to have the **Toggle Auto Test** enabled:

![image](https://cloud.githubusercontent.com/assets/656739/5582161/dc4196b4-905c-11e4-8e7c-43136fd13789.png)

with a 2 sec delay

![image](https://cloud.githubusercontent.com/assets/656739/5582167/f6132378-905c-11e4-9246-bbb9a0806d5e.png)

13) this allows code changes (note the extra 'AAAAAA') to have REPL-style feedback loop

![image](https://cloud.githubusercontent.com/assets/656739/5582181/1a4092c6-905d-11e4-9a91-f69bd13d1679.png)

the change shown above broke the test, the one bellow fixed it

![image](https://cloud.githubusercontent.com/assets/656739/5582216/c80d1672-905d-11e4-95bb-8721e615ffca.png)


14) you can ignore the WebStorm watchers 

For now... :)