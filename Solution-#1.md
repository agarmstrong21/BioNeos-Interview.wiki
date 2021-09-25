# Solution for Problem #1

_Problem Statement_

[https://github.com/bioneos/training-module-three/tree/devel/js/array-intersection](https://github.com/bioneos/training-module-three/tree/devel/js/array-intersection)
- Please troubleshoot and correct the broken script from the above referenced github repository
- You will need Node.js in order to execute this script, let me know if this is an issue
- If you would prefer to complete a different assignment from this repository, just select it and request this from me directly.
- Your solution should include the following: 
    > A new .js script that works as described by the README, and passes the example tests (and any other tests we will run internally)
    > Enough documentation that we can understand how you achieved the result. We want to hear about the decisions you made to enable your troubleshooting, the resources you used, and the iterations that you went through before you were finished. This documentation can be in the form of a separate text document, code comments, or anything else you feel is appropriate.


***

_Initial Ideas_

My first couple steps is to dive into this code, comment out what is what (i.e., file input, array input, etc.) then start trouble shooting the program to see where the differences are.

_Solution_

After many go arounds with trouble shooting, I found 4 problems that occur during the program. 

_Problems:_
- New line characters mess with the strings
- Intersections count both upper and lower case 
- When checking for multiple intersections, only 2 are assumed to be found 
- When finding intersections, intersections can occur within the same array (i.e., multiple 'the's in the same array)

After working with those problems we found, I was able to find creative solutions that have worked for the three test cases. Here are the solutions.

_Solutions:_
- Changed the combined lists to combined sets since sets naturally deletes duplicates. Therefore, intersections within the same array cannot occur. 
- Added regex functionality to check all strings for new line characters and replace all of them with empty space. This will save the strings who have a new line character at the end of their string
- Added the `.toLowerCase` method to all strings to ensure that we only count the lowercase words, not both lower and upper case.
- Changed the constraint of how many intersections of 2 to greater than 1 to ensure that we count all intersections instead of the case of 2.




