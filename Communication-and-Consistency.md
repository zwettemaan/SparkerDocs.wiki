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

- Spaces, no tabs

That way, code formats OK independent of anyone's tab settings.

- JavaScript K&R indentation or Allman style.

Always add the {} - don't omit them even if you could. No
```
if (something)
   something
```
always
```
if (something) {
   something
}
```

- Do Try! Catch While False, or coming down the ladder

Avoid nested code that marches off to the right of the screen; flatten to the left. Consistent method scaffolding. Test preconditions

- One return per method

Confidently debugger breaks on the last line of the method

- Exceptions are exceptional: avoid throwing as much as possible. Handle the exceptions close to their origin.

Use exceptions to handle things you did not think of

- Break down complex expressions and name the intermediate results to help explain what's going on.

No `((x++)-(++x[y-2]))&&(p|q)` which takes time to decipher. Spell it out!

- Whitespace is the most important character

Space it out and guide the reader's eye. Aim for visual patterns so problems are easier to spot on visual inspection.

- Catch the return value into a variable

So you can inspect it before returning.

- Defensive coding

Check for anything that could fail, even the 'this will not happen' and emit logging info. Try to fail gracefully.

- Avoid comments (except documentation)

Restructure the code to become crystal-clear. 

Don't leave commented-out code. Use the features of the source code control system to resurrect old code.

- Untangle and separate concerns.

# Side notes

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