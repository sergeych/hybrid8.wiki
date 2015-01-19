Just pass any ruby object you want.

The default security model allow javascript code to access all public methods _above Object's (Kernel's)_. These are unsafe to call. You can proxy those you need by overriding.

To write: how to relax security model