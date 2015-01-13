## The value added of code coverage metric

When it comes to software quality, unit testing plays an important role because that way we can ensure that our system under test is free of nasty coding bugs. 

The [OWASP Code Review Metrics](https://www.owasp.org/index.php/Code_Review_Metrics), defines code coverage as _"Measured as a % of LoC of function points, the code coverage is the proportion of the code reviewed. In the case of manual review we would aim for close to 100%, unlike automated testing wherein 80-90% is considered good. In order to ensure that the code coverage standards are met, some organizations might implement a safety check during the build process, so the build will fail if there are any piece of code that has not been tested or if it the coverage is under the desired percentage. The higher the percentage of code coverage, the better to ensure quality and prevent logic errors."_

This metric is important because given a method, you can understand how much of the code are you covering with your test. This visualization can dramatically help you to mitigate unexpected execution errors that were not considered as a part of your test cases.

We are currently using Coveralls, and has you can see in [here](https://coveralls.io/files/422209834), it shows up in green the current coverage of the file. Note that it shows up in red what sections you are not covering.

If you want to get the code coverage locally for TM_Design, you can run this command _**node/bin/local-code-coverage.sh**_

This command should create a html file called coverage.html.
