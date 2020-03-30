There are many different ways to perform code review. Some of the most common are:
1) String matching/Grep for bugs.
2) Following user input.
3) Reading source code randomly.
4) Read all the code.
5) Check one functionality at a time (login, password reset...)

## String matching/Grep for bugs

* The GRaudit project (https://github.com/wireghoul/graudit) has a list of regex that can be used when grepping for bugs.
* This approach works pretty well for timeboxed reviews where you don't have enough time.
* It's probably not the best way to perform proper reviews.
* List of dangerous PHP functions: https://adammuntner.wordpress.com/php/potentially-dangerous-php-functions/

## Following user inputs

* Another way to go about doing a review is to follow all the user-controlled inputs and find all ways to access the application (the routes/URI available)

* To get started you need to find all the ways to provide data to the application (example in PHP):
* ```$POST / $_GET / $_REQUEST```
* ```$_COOKIE / $_SERVER```
* Data coming from the database (for stored XSS and second-order injections for example)
* Data read from a file or a cache
* etc

* This method provides good coverage. However, you will need a good understanding of the framework/language used.
* You may end up reviewing the same function again and again if it's called multiple times.

##) By functionality
* Another common way to do a review is to pick one functionality, for example:
 * "Password reset".
 * "Database access".
 * "Authentication".

* And review all the code associated with this functionality. 
* This work especially well if you do this across multiple applications/framework as they will all have different behaviors.
* This approach gives you an excellent coverage for the functionalities your reviewed and will teach you what mistake people usually make for a given functionality. 
* However, you only have coverage of what you reviewed.

## Read everything

* The most time consuming method.
* A better way to do this is to try to find weaknesses, not vulnerabilities. 
* Then trying to see if the weaknesses can become vulnerabilities on their own or by combining them.
* It's crucial to keep good notes when using this approach.

## What to look for:
- Weird behavior
- Missing checks
- Complexity
- Security checks already in place
- Differences between 2 functions/methods/classes
- Comparison and conditions (if/else)
- Regular expressions/string matching
- What is missing?

* You will probably end up seeing function/class/method you don't know. To solve this issue, you need to Google it and Test its’ behavior

### References:
* https://pentesterlab.com/exercises/codereview/course