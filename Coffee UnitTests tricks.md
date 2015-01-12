### 1)Checking if there is already an server running on a particular port

using something like:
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




