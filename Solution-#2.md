# Solution for Problem #1

_Problem Statement_

Using any programming language / library / tools:
- Create a simple application that can take any number as an input and efficiently calculates the factorial of that input value (Ex:   `3! = 3 * 2 * 1 = 6`  or  `4! = 4 * 3 * 2 * 1 = 24` ). The user should be able to input the value dynamically (not through any code changes) and the output should be displayed to the user. This can be a graphical, command line, or web based interface. Please provide instructions on how to execute this application.

_Additional Notes:_

- Be creative! You have the freedom to add enhancements or features that you think would improve the user experience
- Please provide some documentation describing your reasoning on any design decisions that you made as creating this simple application. This can be in the form of a README, separate documentation, code comments, or anything else you feel is appropriate.
- Be prepared to discuss your solution and answer questions from our technical team
- Bonus points for a Web Application solution


***


_Initial Ideas_

One of my first ideas is to take stepping stones towards a full fledge web-app. First working on a Java program that is completely barebones that works on the terminal. Possibly add JUnit tests to test functionality of my idea. Afterwards, creating a web-based app that is light and mostlikely all front end functionality and slowly integrate backend functionality and new ideas. Along with this, Factional can be solved by linear or recursive calls, so I might to recursive calling in the case that we would like to max out the factional calculator.

_After Basic Functionality_

The basic functionality of a factorial calculator was created in Java. I created several JUnit tests that will test random inputs to make sure we receive the correct output on both the linear and recursive functions of factorial. Along with that, there is also a user input executable that users can test their own numbers. But fair warning, with Java limitations, primitive types of _long_ and _int_ can only go so high before resorting to either a negative number or 0.

_Basic Web App_

After creating the basic functionality in Java, I was able to move our research into a web application to dynamically output what the user inputs. At this point, it is strictly bare bones where only the functionality is present with no fluff or additions. After this point, I plan to move the entire page to center, give a little landing dock for the form along with adding the functionality of instead of alerting the user of an answer, changing the answer on screen dynamically without refreshing the page or anything. If I have time, I plan to continue and add some fun three.js numbers or something in the background to give it more livelihood.  