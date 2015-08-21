Lets say we have a turtle program fibonacci saved in turtle planet with the name **Fibonacci**.
Now in order for any other JS app to use this program giving some input and receiving the desired output(in this case n as input and output as nth fibonacci number) we just need to call 
`https://turtle.sugarlabs.org/?file=<project_name>&inurl=<input_url>&outurl=<output_url>&run=true`

where

* **project_name** is the name of the project we want to use
* **input_url** is the url from where the project should receive the argument, the argument is                  supposed to be json-encoded with the key arg.(for eg. in this case {"arg": "5"})
* output_url is the url to which the project will return the result, the result will also be json-encoded.(for eg. in this case {"result": "5"})

For example in the image below:

<img src='https://rawgithub.com/Amitjha1412/turtleblocksjs/master/documentation/fibonacci.png'</img>

the Fibonacci takes json encoded argument with key arg from url http://echo.jsontest.com/arg/5 and returns json encoded to outurl http://127.0.0.1:5005.
