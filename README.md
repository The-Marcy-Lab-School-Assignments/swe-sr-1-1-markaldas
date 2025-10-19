# swe-sr-1-1

Welcome to your first short response assignment! If the code that you write is what gets your foot in the door for a job interview, how you communicate is what will get you the job. So, treat these assignments seriously! Write your responses as if you were planning on publishing them in a blog for the world to see (and, if you're confident, actually publish them!).

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```

## Prompt

Imagine you are teaching a brand new programmer a brief lesson about functions and function calls. Your lesson should have the following components:

* A technical definition ("According to MDN, a function is...").
* An explanation of the concept with an analogy ("You can think of a function a ...")
* An example of the syntax for an arrow function using a JavaScript code block (triple backticks)
* An explanation of the syntax using the terms **arrow function**, **parameter**, **code block**, **return statement**, and **call/invoke**.

Below, we've provided an outline for your response but feel free to modify it as you see fit.

### Response

## Techinical Definition:

A techinical definition according to MDN is, "A function in JavaScript is similar to a procedure—a set of statements that performs a task or calculates a value, but for a procedure to qualify as a function, it should take some input and return an output where there is some obvious relationship between the input and the output".

### A Explaination of this Concept: 
A function is like a resuable piece of code that when you input a value it returns a desired output depending on what the purpose of the fuction is.

For example: You can create a fuction that is used only to convert celsius to fahrenheit. Inside of the function is all the code and formula to covert celsius to fahrenheit. When you input a value or number into the function it will output the number converted into fahrenheit.


Check out this example:

```js
//function to convert celsius to fahrenheit
const celsiusToFahrenheit = (cel) => {
    // In the function we have a formula to convert celsius to farhrenheit
    let fahrenheit = (cel * 9/5) + 32;
    // the variable fahrenheit will hold the converted value of celsius to fahrenheit.
    console.log(fahrenheit); // we then console.log fahrenheit which will output the coverted value.
}

celsiusToFahrenheit(0); // this will call the function, which will run and input 0 to then return 32 which is what 0 celsius is in fahrenhiet.
```
### Analogy:
Another way to think of it is a machine built in a factory to do a certain task, which takes in an input like candy and then does its purpose and returns a output like getting the candy cut into small pieces.


