This page shows how to set up a full development environment for fixing issues on [TM_4_0_Design](https://github.com/TeamMentor/TM_4_0_Design).

The issue that we are going to address is the [Add asserts for new Login page content](https://github.com/TeamMentor/TM_4_0_Design/issues/151) which is basically a simple case of adding more asserts for content that was added to the Login page.

### Forking and cloning the repo

First step is to fork the repo

![image](https://cloud.githubusercontent.com/assets/656739/5581589/9dcf8d08-9054-11e4-9fcf-070eaae82c15.png)

then follow the instructions on
* [[How to build and run the QA unit tests]]
* [[How to build and run the GraphDB]] (kinda optional but better to have no test execution errors)

### Set up webstorm

using the instructions from [[Running QA tests from WebStorm]] you should have an GUI that looks like this (WebStorm on the left and chrome/[https://github.com/o2platform/nwr](NWR) on the right)

![image](https://cloud.githubusercontent.com/assets/656739/5582313/9fdb6698-905f-11e4-92ed-6a4227c6fc76.png)


### Create a test that represent the bug

The first step is to create a **passing** test that represents the issue that we want to fix. 

This test should go on the **issues-sprint-1.coffee** file

![image](https://cloud.githubusercontent.com/assets/656739/5582323/ed92fdce-905f-11e4-94b8-5dd65e55ddc3.png)

and should be named using the syntax: **Issue_{IssueNumber} - {Issue title}**, which in this case is **Issue 151 - Add asserts for new Login page content**

Here is a simple 'hello issue 151' test (note the **.only** which makes this the only test to execute)

```coffee
  it.only 'Issue 151 - Add asserts for new Login page content ', (done)->
    console.log 'hello from issue 151'
    done()
```
![image](https://cloud.githubusercontent.com/assets/656739/5582365/b71bf4ac-9060-11e4-96e4-09228541396e.png)

As you can see on [Add asserts for new Login page content ](https://github.com/TeamMentor/TM_4_0_Design/issues/151) 

![image](https://cloud.githubusercontent.com/assets/656739/5582384/ea4032c6-9060-11e4-99b8-c56be91b385d.png)

The issue affects the **team-mentor-summary** JADE minix which is used on the **Login** page

![](https://cloud.githubusercontent.com/assets/656739/5485322/94a8e868-8691-11e4-83c3-7fdae3bd2f8e.png)

There is already a nice [Jade_API.coffee](https://github.com/TeamMentor/TM_4_0_Design/blob/master/QA/API/Jade_API.coffee) that allows us to access directly specific pages:

![image](https://cloud.githubusercontent.com/assets/656739/5582424/5eb2e982-9061-11e4-8842-4c39df8c04e1.png)

like the affected login page:

```coffee
it.only 'Issue 151 - Add asserts for new Login page content ', (done)->
    jade.page_Login ->
      done()
```

which should look like this when executed:

![image](https://cloud.githubusercontent.com/assets/656739/5582433/82cb0ade-9061-11e4-9402-4fa8ca4ad7a3.png)





