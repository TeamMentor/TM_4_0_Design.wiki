####Making code more readable

Here is a type of code that I find harder to read

```coffee
  it 'check ctor',->
    expect(Dot_Service                 ).to.be.an  ('function')
    expect(dotService                  ).to.be.an  ('object'  )
    expect(dotService.dot              ).to.be.an  ('object'  )
    expect(dotService.dot_To_Graph     ).to.be.an  ('function')
    expect(dotService.dot_To_Triplets  ).to.be.an  ('function')
    expect(dotService.graph_To_Triplets).to.be.an  ('function')
```

First thing we can do is to replace the expects with the fluent node **assert_Is_{type}** methods

```coffee
  it 'check ctor',->
    Dot_Service                 .assert_Is_Function()
    dotService                  .assert_Is_Object()
    dotService.dot              .assert_Is_Object()
    dotService.dot_To_Graph     .assert_Is_Function()
    dotService.dot_To_Triplets  .assert_Is_Function()
    dotService.graph_To_Triplets.assert_Is_Function()
```

We can further clean this by using the **using** method, with @ representing the object passed as a parameter to using

```coffee
  it 'check ctor',->
    Dot_Service.assert_Is_Function()
    using dotService, ->
      @                  .assert_Is_Object()
      @.dot              .assert_Is_Object()
      @.dot_To_Graph     .assert_Is_Function()
      @.dot_To_Triplets  .assert_Is_Function()
      @.graph_To_Triplets.assert_Is_Function()
```

Here is another example from [Jade-Service.test.coffee](https://github.com/TeamMentor/TM_4_0_Design/blob/master/node/tests/services/Jade-Service.test.coffee)

```coffee
    it 'check Jade-Service ctor', ()->
        using new Jade_Service(),->
            @.assert_Is_Object()

            @.config        .assert_Is_Object()
            @.target_Folder .assert_Is_String()
            @.repo_Path     .folder_Name().assert_Is('TM_4_0_Design')
            @.mixins_Folder .folder_Name().assert_Is('_mixins')
            @.mixin_Extends .assert_Is('../_layouts/page_clean')

            @.compileJadeFileToDisk.assert_Is_Function()
            @.calculateTargetPath  .assert_Is_Function()
            @.enableCache          .assert_Is_Function()
            @.cacheEnabled         .assert_Is_Function()

            @.target_Folder         .assert_Is(@.config.jade_Compilation)
```

#### Checking if there is already an server running on a particular port

Using something like:
```coffee
        request  server.url(), (error, response, data)->
          do(()->done();return;)    if (error == null)  # means the server is already running
```
will prevent the mocha test from continuing

Here it is in action:

![image](https://cloud.githubusercontent.com/assets/656739/5706601/2a6d052c-9a7a-11e4-986f-9ce12bb7bba3.png)

If we quickly setup a port listening on 1332 (using ```nc -l -k 0.0.0.0:1332```) we will get a HTTP get request 

![image](https://cloud.githubusercontent.com/assets/656739/5706624/507644b8-9a7a-11e4-86ea-97965b980be9.png)

and the test will still pass (notice the code coverage drop)

![image](https://cloud.githubusercontent.com/assets/656739/5706647/7a0f3f8c-9a7a-11e4-8f7b-1d5b2186ff6d.png)




