# From javascript to ruby:

* integers are converted to Fixnum
* other numbers are converted to Float
* Strings are converted to ruby strings
* functions are converted to [H8::Value](http://www.rubydoc.info/gems/h8/H8/Value) the which provides `#call` and `#to_proc`
* Other objects are also converted to H8::Value which provides access to properties, methods or use object as callable.
