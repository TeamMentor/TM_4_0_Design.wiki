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

The issue affects the **team-mentor-summary** JADE mixin which is used on the **Login** page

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

In order to see which element's IDs we should be using, open the DevTools 

![image](https://cloud.githubusercontent.com/assets/656739/5582476/2d94fb00-9062-11e4-9e8b-2b44e48d457f.png)

And use the 'Elements' view
![image](https://cloud.githubusercontent.com/assets/656739/5582484/473f2e40-9062-11e4-976e-7e8da2a78935.png)

to realise that all content we need to add is inside the **summary** id

![image](https://cloud.githubusercontent.com/assets/656739/5582502/8a26202e-9062-11e4-8ae1-ba3fc3457501.png)

Back in our unit test, we can take advantage of the two parameters that exist on the page_Login callback by changing it to ```jade.page_Login (html,$)->``` (the **html** is the source code of the page, and the **$** is the [cheerio](https://github.com/cheeriojs/cheerio) object of the html (I like to think of cheerio has as a jQuery-compatible selector engine).

With this preloaded cheerio's **$** object, we can use ```log $('#summary').html()``` to get the html of that div, or ```for p in $('#summary p')``` to get all **p** html tags

```coffee
  it.only 'Issue 151 - Add asserts for new Login page content ', (done)->
    jade.page_Login (html,$)->
      '------------'.log()
      log $('#summary').html()
      '------------'.log()
      for p in $('#summary p')
        log '>> p html is: ' + $.html(p)
      done()
```

Will look like this when executed:

![image](https://cloud.githubusercontent.com/assets/656739/5582552/77773ca0-9063-11e4-8378-bb54b3335eba.png)

We are now ready to add our first assert: ```$('h1').html().assert_Is('Security Risk. Understood. AA')``` which should fail

![image](https://cloud.githubusercontent.com/assets/656739/5582570/bfaa6ce0-9063-11e4-8a36-924418c5a82b.png)

In this case it is easy to spot the differences, but there are cases when the WebStrom **'Click to see difference** is very handy:

![image](https://cloud.githubusercontent.com/assets/656739/5582591/e5110cd2-9063-11e4-8ccd-99d02ca8bf11.png)

As a final example, lets add a check for the paragraph (note that all the other elements would need to be checked, but I'm leaving that for the final version of this fix :)  )

```coffee
  it.only 'Issue 151 - Add asserts for new Login page content ', (done)->
    jade.page_Login (html,$)->
      $('#summary h1').html().assert_Is('Security Risk. Understood.')
      $('#summary p').html().assert_Is('TEAM Mentor was created by developers for developers using secure coding standards, code snippets and checklists built from 10+ years of targeted security assessments for Fortune 500 organizations.')
      done()
```
The code above should execute ok, and look like this:

![image](https://cloud.githubusercontent.com/assets/656739/5582632/71d73a42-9064-11e4-8a69-f76a298f84ee.png)

Next we need to commit this to a separate branch

###Creating a branch and pushing to GitHub

Open WebStorm Terminal (this could be done in multiple other ways or tools)

![image](https://cloud.githubusercontent.com/assets/656739/5582642/aece8e96-9064-11e4-9c29-ee25b29df678.png)

Create a branch using the syntax: **Issue_{IssueNumber}_{Simplified_Title}

```
git checkout -b 'Issue_151_Login_Asserts'
```
![image](https://cloud.githubusercontent.com/assets/656739/5582661/e04c4a44-9064-11e4-920b-a7ce5e5a250b.png)

use ```git diff``` to see the changes  (this opens ```vim`` which can be confusing for non-vim-users (use *:q* to close it))

![image](https://cloud.githubusercontent.com/assets/656739/5582669/f2482664-9064-11e4-98ee-5c8b665a6929.png)

Commit changes with
```
git commit -a -m 'first pass at fixing #151'
```

Push changes with 
```
git push origin Issue_151_Login_Asserts:Issue_151_Login_Asserts
```

![image](https://cloud.githubusercontent.com/assets/656739/5582688/389cd1d2-9065-11e4-971c-228b5a5a8571.png)

Note: always use the GitHub Network graph to confirm commits and code changes:

![image](https://cloud.githubusercontent.com/assets/656739/5582697/54a65970-9065-11e4-9cce-e591e9ea48cd.png)

###Creating a pull request

When you are happy with the changes made, go to the branch published, click on the 'Compare & pull request' button 

![image](https://cloud.githubusercontent.com/assets/656739/5582716/893f072c-9065-11e4-9368-13db883c7757.png)

And click on the 'Create pull request' button 

![image](https://cloud.githubusercontent.com/assets/656739/5582724/ac4d4f26-9065-11e4-9e43-0ccd7403278d.png)

Btw, keep an eye on the Travis unit test execution, which you can see here

![image](https://cloud.githubusercontent.com/assets/656739/5582732/bd6da97c-9065-11e4-979e-673ad06b6538.png) and directly on travis at https://travis-ci.org/TeamMentor/TM_4_0_Design



