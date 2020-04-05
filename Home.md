# Introduction

I thought that graph based logic represent is more human friendly than code based one that means graph based test automation is more efficient to develop and ease maintain. 
I create an all in one graphical test automation tool to verify this idea. It is named Gate. 
Gate include all functions required for test automation. All execution logic was represent by a directed vector graph which we called model.

##Implementation:
Gate was implemented by combine JMeter and JGraphX together. It use JGraphX to create a test logic flow and it also use many parts of JMeter.
It looks and use like JMeter but it is **not just a copy of JMeter**. Gate is for function test.

![](https://oscimg.oschina.net/oscnet/up-5576cecce5c9848edc3b1680b735ee1a15a.png)

## Major features:
- User defined variables.
- Functions.
- Package reusable test flows and include the package to test cases.
- Test fixtures and test case dependency.
- CSV data provider for test case.
- Mutual-thread test execution in test case level.
- Selenium and HTTP/HTTPS request.
- Run in GUI and CMD mode. GUI for develop and CMD for CICD.  

## Build package:
Require jdk 8 to build and maven 3 to run it. 
Clone the master then enter the folder. Use "mvn package" to assemble the package. The package could be find in the "dest" folder. 

## More:
Thanks to contributor of JMeter and JGraphX. I will never be here without their great works.
Documents refer to wiki of this repo. There have a [Using Gate](https://github.com/Carl-Hou/gate/wiki/Using-Gate) currently.
The document about how does the test and the model works. Detail of tree node, graph vertex and link will come later.