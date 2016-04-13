The basic principle of "Agile PHP" is to produce "elegant" code that one may consider "state of art". The main goal of the code is to have maximum efficiency and flexibility while remaining lightweight. 

We love PHP language and we embrace it's qualities, such as diversity, simplicity and speed. Framework following the Agile Way will also try to follow similar qualities of the PHP.

## Minimum code

When there are multiple ways about doing things, we'll use the approach that requires less code (applied to both the library and those who use library). This principle influences decisions in:

 - use of setters getters
 - code generation
 - length of methods
 - use of constants

## Loving the PHP

If feature is implemented in PHP, we might use that instead of reinventing our own or using
a more complex approach:

 - use of data structures
 - support for native types
 - abstracting PHP methods

## Re-use our own components

It must be possible to simplify library by using another library. For example Agile Models
are built around DSQL and Agile Core. Most libraries will use composition, but we are also
extending classes across libraries.

## Coding must be simple and beautiful.

Creating code must be as simple as possible. Our libraries are good for beginners and
experts. The code written by expert should be easy-to-read for beginners.

## If you can improve, improve.

If you are not satisfied with something, improve it.

