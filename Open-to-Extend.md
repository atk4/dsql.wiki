Too often vendors of frameworks and libraries define classes as "final", properties and methods as "private". This forces other developers to use a static interface of "static methods" in their code only bending them to
the limitations of the library.

If you are looking for example, you don't even need to go far, [Exception::getMessage()](http://php.net/manual/en/exception.getmessage.php) is declared as final in PHP.

We believe that developers who use our software must have choice to extend classes, override our methods and add more methods. A new libraries can be built on top of this software.

## Compatibility Policy

In the minor releases 1.3.3 -> 1.4.0 we may add more functionality but we will preserve class method interfaces for public and private classes.

## Use of _render methods.

PSR-2 stipulates: [Method names SHOULD NOT be prefixed with a single underscore to indicate protected or private visibility](http://www.php-fig.org/psr/psr-2/#4-3-methods). 

You can find method prefixed with "_" in DSQL, but we do it for different reason, which has nothing to do with visibility, thus keeping our code PSR-2 compliant.

You are welcome to override or add more _render() methods if you are extending DSQL.