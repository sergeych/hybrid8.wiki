Just pass any ruby object you want.

The default security model allow javascript code to access all public methods _above Object's (Kernel's)_. These are unsafe to call. You can proxy those you need by overriding. The simplest way is to set the object in the context namespace:

    cxt = H8::Context.new
    cxt[:instance] = MyClass.new
    cxt.eval 'instance.method(1,2);'

This will work. The same, you can return callable from JS and then call it with ruby arguments:

    callable = cxt.eval "function(a,b) { ... } "
    callable.call "test", MyClass.new

While simple values are converted to the corresponding Javascript primitive types, complex objects are gated intact. _Take care: H8 does not converts hashes or arrays!_. All Gated objects are `instanceof RubyGate`:

    cxt.eval 'instance instanceof RubyGate' # => true

You can also gate while ruby classes that will become javascript constructors. See [[ruby class gate]].

To write: how to relax security model