Two recommendations:
- a consistent coding style
- use a source code control system

The actual coding style is something that can be discussed till the cows come home. There is no better or best, and in the end, it's not terribly important. It all depends on preference, context, priorities,...

But what _is_ important is consistency: once you settle on a coding style, be very persistent and consistent. 

Always use the same spacing approach (e.g. tabs or spaces but not both), always use the same indentation style, always use the same phraseology for similar situations, always use the same scaffolding...

You can often make your editor or IDE help with this. 

(I personally don't do it; I prefer using 'naked' IDEs so I need minimal setup to break in a new computer.)

If you don't like the coding style I've used in either of the two meta-projects ([CEPSparker](https://github.com/zwettemaan/CEPSparker) and [UXPScriptSparker](https://github.com/zwettemaan/UXPScriptSparker)), you can easily adjust them to make them follow your own conventions: all you need to do is tackle the template code in the `Templates` folder of the projects.

# Coding Style Used

General take is:

- it's all about communicating - with my future self or someone else on the project. Get your communication sorted first!
- most of my effort goes into making the code readable and clear
- look out for potential little landmines and avoid them

My own basic style is:

## Spaces, no tabs, 4 spaces per indent

That way, code formats OK independent of any editor tab settings.

I hate it when someone uses tabs and their tab setting is not the same as mine, the code gets all jumbled. By using spaces, the formatting of the code is stable independent of the tab settings of the editor at hand.

If the receiver of my code prefers tabs instead of spaces, their editor should allow them to easily convert over to their favorite tab setting.

## JavaScript K&R indentation or Allman style.

I always add the {} - won't omit them even if I could. You won't find
```
if (something)
   something
```
nor
```
if (something) something
```
but instead I'll always:
```
if (something) {
   something
}
```
or
```
if (something) 
{
   something
}
```

## Do Try! Catch While False, or coming down the ladder

Avoid nested code that marches off to the right of the screen; flatten to the left. 

Consistent method scaffolding. 

Test preconditions

An example:

https://github.com/zwettemaan/InDesignBrot/blob/088b84520f1cfbfbfa1f44f98f53148bac1c6d05/InDesignBrot_helpers/shared/utils.js#L7

Notice how there is a bunch of `if` which all use `break` to 'fall off the ladder' if the method can be short-circuited or if data provided is not what the method expects.

## One return per method

Confidently debugger breaks on the last line of the method. 

When I am exploring code with a debugger, I like to be able to inspect the return value. 

Because I never use a `return` in the middle of a method, only at the end, I am able to put a breakpoint there and inspect the `retVal` variable.

## Exceptions are exceptional: avoid throwing as much as possible. Handle the exceptions close to their origin.

Use exceptions to handle things you did not think of. 

The longer the distance (i.e. number of call levels) between the cause of the exception and the handling of the exception, the lower the odds it can be handled sensibly. 

I expect my code to rarely or never throw: I'll do my best to handle any incorrect data by normal verification (`if`). 

If my code throws, it's nearly always some condition I've overlooked or forgotten.

I'll then adjust my code to avoid this exception from happening again.

I always handle the exception in the method where it occurs, and then use a standard return-value mechanism to report back to the caller.

Because of this, I can make use of the debugger's 'break on caught exception': even though the exception is caught, I know it should not have occurred, and I want to see it and fix the code. 

I find being able to 'break on caught exception' to be very powerful, but it only works if exceptions are truly exceptional.

## Break down complex expressions and name the intermediate results to help explain what's going on.

No `((x++)-(++x[y-2]))&&(p|q)` which takes time to decipher. Spell it out!

Example:

https://github.com/zwettemaan/InDesignBrot/blob/088b84520f1cfbfbfa1f44f98f53148bac1c6d05/InDesignBrot_helpers/shared/utils.js#L182

This whole thing could be written as a one-liner
```
retVal = retVal + UXES.toHex(Math.round(Math.random() * 65536),4);
```
but I think that's not cool. By breaking it up and spelling it out, I can step through it, inspect intermediates, and the code becomes easier to grok.

## Whitespace is the most important character

Space it out and guide the reader's eye. Aim for visual patterns so problems are easier to spot on visual inspection.

Break up long lines and use spacing to explain operator precedence.

Example 1:

https://github.com/zwettemaan/InDesignBrot/blob/main/InDesignBrot_helpers/shared/tweakableSettings.js

I'll align `=` in constants, I'll order things alphabetically, and will often treat code like a 'poor man's spreadsheet' by aligning corresponding elements on subsequent lines.

Example 2:

https://github.com/zwettemaan/InDesignBrot/blob/088b84520f1cfbfbfa1f44f98f53148bac1c6d05/InDesignBrot_helpers/jsx/utils.jsx#L108

This is a one-liner, but by spreading it over many lines, it should be understandable in the blink of an eye.

## Catch the return value into a variable

So you can inspect it before returning.

This goes together with the 'one return per method, at the end of the method'

I often call the return value `retVal` and will only assign to it near the end of the method, once the desired result has been calculated.

Example:

https://github.com/zwettemaan/InDesignBrot/blob/088b84520f1cfbfbfa1f44f98f53148bac1c6d05/InDesignBrot_helpers/shared/utils.js#L47

Here, the result is first stored in the variable `clone`. Then I explicitly assign `clone` to `retVal`. 

`retVal` is initialized at the start of the method with the default value I want to return when things go wrong.

Note that I explicitly set `retVal` to `undefined`. That is not necessary - it's automatically initialized to `undefined` already, but I do it for the sake of the human reader of the code, to make it clear: "the default return value is `undefined`".

## Defensive coding

Check for anything that could fail, even the 'this will not happen' and emit logging info. Try to fail gracefully.

## Avoid comments (except documentation)

Restructure the code to become crystal-clear. 

Don't leave commented-out code. Use the features of the source code control system to resurrect old code.

## Untangle and separate concerns.

## Side notes

The programming language used might have some influence on your coding style. 

E.g. I have slightly different coding styles in C++ vs JavaScript. 

For example, in JavaScript I'll use end-of-line braces
```
bla di bla {
}
```
whereas in C and C++ I'll use top-bottom-balanced braces
```
bla di bla 
{
}
```

https://en.wikipedia.org/wiki/Indentation_style

According to Wikipedia I am using _Allman_ style for JavaScript and _K&R_ style for C/C++.

For me personally, using those different styles helps my brain shift from 'JavaScript mode' to 'C/C++ mode' when I am working on code.

I've been programming over 50 years now, and in the last 20 years or so, my coding style has become fairly settled. 

Nowadays I can pick up code I wrote 20 years ago, and quickly find my way around it. Most of the furniture is in the same place it always is.

I don't mind working on other people's code when they have a consistent coding style.

When working on someone else's code, I'll try to understand the thinking behind it, and at least mimic their style as well as I can.

I've made some effort to be consistent in both CEPSparker and UXPScriptSparker.