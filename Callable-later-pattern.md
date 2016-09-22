Classes inherited from natives classes can't use the `super()` keyword as the parent class is non intanciatable.
Also class created with es6 `class` keyword can't be fake instanciated with `Class.apply( another )` it MUST be instanciated with `new` keyword.
So to go around this, as Jilex needs to extend Nodes that are already created (by the main DOMParser on load) it will call the Class method. Class method is a normal method that have the same name (case-sensitive) as the class.

```es6
class MyOwnElement extends html.Element {
    MyOwnElement()
    {
        this; // is the node created or extented
    }
}
```