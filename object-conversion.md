# From javascript to ruby:

* integers are converted to Fixnum
* other numbers are converted to Float
* Strings are converted to ruby strings
* undefined turns into [H8::Undefined] (http://www.rubydoc.info/gems/h8/H8/UndefinedClass)
* null turns to nil
* functions are converted to [H8::Value](http://www.rubydoc.info/gems/h8/H8/Value) the which provides `#call` and `#to_proc`
* Other objects are also converted to H8::Value which provides access to properties, methods or use object as callable.

# From ruby to javascript

* integers, strings and floats are converted to javascript primitives
* ruby objects are converted to objects
  * properties will try to call ruby's methods with no arguments
  * methods will call ruby methods with arguments
* ruby callables are converted to javascript functions