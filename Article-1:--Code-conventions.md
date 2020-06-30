# What is it
Coding conventions are a set of guidelines that help you improve your overal quality of code.
The conventions can be about:
- Identation
- Comments
- declarations
- Statements
- White spacing

## Why would you use them?
When you follow these rules for the specific programming language that you work with your overal code will become better. For a company code conventions can be specified in a document that the programmers use.
The performance of projects also improve, when using best practice code the risk that a website or software performes bad is alot lower when ignoring the conventions. 
Another thing to keep in mind is that the security may lack when ignoring. This is caused by the fact that if the code is inconsistent the chance that it contains bugs and errors is bigger. This can be avoided when using conventions

When using conventions you can avoid having performance and security issues with not too much extra work.

# When to use it
Always! well almost always, the more you use conventions the faster it becomes a habit. When it becomes a habit it will reduce the amount of time you have to spend having everything set up with best practices.

# When not to use it
There are some times when avoiding conventions is better then following them. I had a moment like this during my web development minor when designing for screenreaders. Ignoring the conventions gave a better performance for screen readers, so for that part it was okay to ignore the conventions.

# How to use it
The following list shows a couple of things you can do to improve the readability and performance of your project:
- Devide your code into sections.
- Set rules for indentation, tab or space what's it gonna be?
- Variable naming conventions. You need to pick a consistant way to name your variables.
- Name your functions according what they do.
- Even after some time you should still be able to understand this code, so build it up so everyone understands it.
- Just like variables find a good way to comment your code and keep this consistent.

Doing these things will boost the efficiency of your project alot when working with multiple people.
The risk of failure is reduced when keeping the code lcean and consistent and it will be easier to maintain because it is easy to understand. And it is time/cost efficient because in the long run you spend less time building and maintaining your project.

# My experience with code conventions
My first project during the minor i pretty much just ignored every convention because i did not know about them. I had to re-do this project a while later and that was a big struggle. Nothing made sense and the naming was terrible, i couldnt remember what the logic was after 2/3 months. I just deleted the old project and build a complete new website since that would cost me less time then figuring everything out. To avoid this every single project i've made after this experience was following conventions where they should. I tried giving variables and functions names that made sense and i noticed that in group projects everything went way more smooth then they used to. People didnt have to ask things that should speak for themself. Also when coming back to such a project i was able to easily pick up where i left. So concluding i can say that i definitely love using conventions where i can. This improved working with multiple people alot.

## Some examples of JavaScript conventions i've applied during the project
- camelCasing functions and variables.
- Function names tell what the function does.
- Tab for indentation.
- And statements with a semicolon;
- For functions -> opening bracket at the end of the first line.
- Max line length is 100 characters.
- Separate coding languages.
- Make a seperate .CSS file if you write CSS for a single page.
- Minifie .css/.js files and images to boost performance

## Some code examples

```javascript

//Functions
function exampleLog(){
    console.log('i'm an example logFunction!');
}

//Variables
favoriteBeer = "Hertog Jan";
favoriteGame = "OSRS";
favoriteBike = "MT03 660";

//Loops
for (i = 0; i < 5; i++) {
    x += i;
} 

//Conditionals
if (temperature > 20) {
    weather= "Good weather";
} else {
    weather= "Bad weather";
} 

```

# Resources
- [Multidots article](https://www.multidots.com/importance-of-code-quality-and-coding-standard-in-software-development/)
- [Wikipedia](https://en.wikipedia.org/wiki/Coding_conventions)