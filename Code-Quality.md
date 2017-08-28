# Code Quality

## Contents 
* Code Review Process
* Code Review Checklist
* Github Conventions

## Code Review

Code reviews turn programming into [deliberate practice](https://en.wikipedia.org/wiki/Practice_(learning_method)#Deliberate_practice).

They provide immediate feedback on style, clarity, robustness and other non-functional qualities of the code delivered.

Code reviews are the responsibility of everyone writing and commiting code and all code must be reviewed as part of the definition of done.

This is a peer activity - no one person should act as the bottle-neck for review completion - and everyone will be expected to contribute ideas for improvement of the code base.

Judiciously apply the [Boy Scout Rule](http://programmer.97things.oreilly.com/wiki/index.php/The_Boy_Scout_Rule).

### Process

Code reviews are completed using the GitHub pull request mechanism, with the Pull Request acting as the gateway for reviews - **code must not be merged** until a code review has been completed and any comments have been adequately addressed.

Collaborative code review is now part of the standard GitHub feature set.

See the following video for a summary: [GitHub Code Review](https://www.youtube.com/watch?v=HW0RPaJqm4g&feature=youtu.be)

### Checklist

A checklist is an effective way to make sure the contents of a pull request and code review are consistent. Omissions are difficult defects to pick up - it's hard to review something which isn't there.

An effective checklist sounds simple, but requires a lot of work.

It is expected that the checklist for code reviews should evolve over time to add or remove items which are deemed to make a difference to the quality of the outcome.

This checklist is for the benefit of the primary reviewer - aka YOU - the person submitting the pull request. Have you considered the following:

+ Unit tests written and passing
+ Coding standards adhered to
+ Coding conventions adhered to (well factored and maintainable)
+ Error Handling
+ Security considered
+ Performance considered
+ Appropriate use of logging
+ README updated?
+ Updates required for deployment?