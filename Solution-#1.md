# Solution for Problem #1

## _Problem Statement_

[https://github.com/bioneos/training-module-three/tree/devel/js/array-intersection](https://github.com/bioneos/training-module-three/tree/devel/js/array-intersection)
- Please troubleshoot and correct the broken script from the above referenced github repository
- You will need Node.js in order to execute this script, let me know if this is an issue
- If you would prefer to complete a different assignment from this repository, just select it and request this from me directly.
- Your solution should include the following: 
    > A new .js script that works as described by the README, and passes the example tests (and any other tests we will run internally)
    > Enough documentation that we can understand how you achieved the result. We want to hear about the decisions you made to enable your troubleshooting, the resources you used, and the iterations that you went through before you were finished. This documentation can be in the form of a separate text document, code comments, or anything else you feel is appropriate.


***

## _Initial Ideas_

My first couple steps is to dive into this code, comment out what is what (i.e., file input, array input, etc.) then start trouble shooting the program to see where the differences are.

For testing, I ran through all the tests to see if there were any common errors. One common error that stuck out was the new line character error. I have ran into this before with Java when reading in number files with multiple lines. I troubleshooted this by putting another word at the end of each string and see if that will count the second to last word. Which it did. I have used regex prior in many different projects to help with form validation and to delete any unwanted characters. So I used the regex against all strings before they get put into the concatenated list to ensure that we do not have anymore errors like that. That was able to solve that issue. 

The other error, intersections count both upper and lowercase, I noticed this when 'The' and 'the' were counted as two different words. At first, I tried to just use the `.toLowerCase()` function against the list, which silly me, that doesn't work at all. Then I created a new `foreach` loop prior to the `combinedList` initialization. This would be a good solution, but would run a little bit longer. So two birds, one stone (okay maybe a couple stones) I threw the `.toLowerCase()` method within the `combinedList.forEach()` list. 

This error was quite tricky to figure out. That we only print out intersections that occur twice, not more than that. I was getting all the right words at this point, but was missing some words. I started printing out the words and the amount of intersections that each word had via putting a `console.log()` within the `intersection` set for loop. This was printing out all the words that was within the concatenated lists along with how many intersections the program counted. I noticed only intersections of 2 are printing out. So I changed the if statement `if (wordInstances[word] == 2)` to `if(wordInstances[word] > 1` to ensure that we count for all words with intersections more than 1. This could also be `>= 2`. 

This error probably took me the longest to figure out, the multiple intersection found within one array. I assumed that when there is an intersection, that the intersection will occur between the two arrays, not against itself. At first, I took out the `combinedList.forEach()` loop and replaced it with my own `foreach` loop that will check every word within both arrays to see if there is any matches. This worked, but would not work for to print them out later. So I scratched that idea and tried again. I tried of thinking of ways to delete duplicates within the same array using regex, or `.substring()` method, but those would take too much space and take up more runtime. I remembered that a value in Sets may only occur once, so I instead changed the lists (`list1` and `list2`) to be sets (`set1` and `set2`). This helped rid of the multiple intersections within the same array. I realized that I probably should have made all the words lowercase before doing that list to set change, but it still works fine.  

***

## _Solution_

[Solution](https://github.com/agarmstrong21/BioNeos-Interview/blob/main/Array-Intersections/arrayIntersectionSoln.js)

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
- Added the `.toLowerCase()` method to all strings to ensure that we only count the lowercase words, not both lower and upper case.
- Changed the constraint of how many intersections of 2 to greater than 1 to ensure that we count all intersections instead of the case of 2.




