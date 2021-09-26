# Solution for Problem #2

## _Problem Statement_

Using any programming language / library / tools:
- Create a simple application that can take any number as an input and efficiently calculates the factorial of that input value (Ex:   `3! = 3 * 2 * 1 = 6`  or  `4! = 4 * 3 * 2 * 1 = 24` ). The user should be able to input the value dynamically (not through any code changes) and the output should be displayed to the user. This can be a graphical, command line, or web based interface. Please provide instructions on how to execute this application.

_Additional Notes:_

- Be creative! You have the freedom to add enhancements or features that you think would improve the user experience
- Please provide some documentation describing your reasoning on any design decisions that you made as creating this simple application. This can be in the form of a README, separate documentation, code comments, or anything else you feel is appropriate.
- Be prepared to discuss your solution and answer questions from our technical team
- Bonus points for a Web Application solution


***


## _Initial Ideas_

One of my first ideas is to take stepping stones towards a full fledge web-app. First working on a Java program that is completely barebones that works on the terminal. Possibly add JUnit tests to test functionality of my idea. Afterwards, creating a web-based app that is light and mostlikely all front end functionality and slowly integrate backend functionality and new ideas. Along with this, Factorial can be solved by linear or recursive calls, so I might do recursive calling in the case that we would like to max out the factorial calculator.

_After Basic Functionality_

The basic functionality of a factorial calculator was created in Java. I created several JUnit tests that will test random inputs to make sure we receive the correct output on both the linear and recursive functions of factorial. Along with that, there is also a user input executable that users can test their own numbers. But fair warning, with Java limitations, primitive types of `long` and `int` can only go so high before resorting to either a negative number or 0.

_Basic Web App_

After creating the basic functionality in Java, I was able to move our research into a web application to dynamically output what the user inputs. At this point, it is strictly bare bones where only the functionality is present with no fluff or additions. After this point, I plan to move the entire page to center, give a little landing dock for the form along with adding the functionality of instead of alerting the user of an answer, changing the answer on screen dynamically without refreshing the page or anything. If I have time, I plan to continue and add some fun three.js numbers or something in the background to give it more livelihood.  

_Final Result_

After working diligently on this project, I have come to a final outcome that I am proud of and willing to present. The final result added a couple more features than I thought I was going to use. The final can find the factorial of a number (5! => 120) and also find the factorial root of a number. (120 => 5!) Along with this, I added a little THREE.js 3D animation in the background to make the program a little bit more lively and more entertaining to look at. I commented within the code of what everything is how it all works. The overall concept of the project is that there are two forms on the html page that contain inputs for factorial and factorial root, whenever a _keyup_ event happens, the form will trigger a Javascript call with in `script.js` to grab the data from the form, then call the `factorialOf()` or the `factorialRootOf()` methods to find the respective answer. Then update the form input dynamically to the answer.
 
***

## _Additional Notes_

_Additional Information Everywhere_

I do write down a lot through my wiki, but there is more information within the `README.md` files on each project. All code has comments on how everything works, along with general notes. 

_No Hard Cap_

Within the Java testing and research, I noticed that the primitive types of `int` and `long` do contain a hard cap when they run out of space or memory for large numbers. Within Javascript however, it seems like there still is a hard cap, but it is much higher and will reach infinity instead of 0.

_Supprting Libraries_

This project contains libraries I have create along with supporting libraries. The Javascript files; mtl.js, obj.js, and three.js, are supporting libraries from the THREE.js community to assist in creating a 3D enviroment with obj files. 

_Naive Form Validation_

This project does not contain any form validation. It is assumed that the user will only input positive integers that can be factorialed. No testing has been done with any other input other than positive integers. 

_