## Overview
As a part of the latest changes introduced in TEAM Mentor we are now distributing the Documentation library as a separate library and not consuming the content from the Internet. This is an important step because it ensures that clients that want to host TEAM Mentor in their environment (without Internet access) will be able to consume the documentation. Also we hope to improve user experience by serving content faster than downloading it from the Internet.

If you have not the library installed, you will see an error like this one in the command line: 
![screen shot 2015-05-13 at 07 18 59](https://cloud.githubusercontent.com/assets/1732035/7611289/be2666bc-f940-11e4-9c11-42f8f38cbd12.png)

And in TEAM Mentor you'll get a HTTP 404 error : 

![screen shot 2015-05-13 at 07 18 50](https://cloud.githubusercontent.com/assets/1732035/7611290/be26fd0c-f940-11e4-9f0c-c8bc96b28192.png)

## How to install it
Considering that you have a TM_4_0_Design folder, here are the steps 

1.create the ./.tmCache folder using **mkdir ./.tmCache**

2.Clone https://github.com/TMContent/Lib_Docs-json into the previous created folder

```git
$ git clone https://github.com/TMContent/Lib_Docs-json ./.tmCache/Lib_Docs-json
Cloning into './.tmCache/Lib_Docs-json'...
remote: Counting objects: 383, done.
remote: Total 383 (delta 0), reused 0 (delta 0), pack-reused 383
Receiving objects: 100% (383/383), 7.06 MiB | 0 bytes/s, done.
Resolving deltas: 100% (93/93), done.
Checking connectivity... done.
```
3.run **npm install**

4.run **npm start**

Now if you click in the link again this time you should be able to get the documentation guidance as depicted below : 

![screen shot 2015-05-13 at 07 31 41](https://cloud.githubusercontent.com/assets/1732035/7611514/25d80a80-f942-11e4-80c7-36c93befde0c.png)
