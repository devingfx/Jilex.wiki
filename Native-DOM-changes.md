# What has changed in natives DOM objects

All classes that begin with `HTML` and finish by `Element` are referenced into the `html` package.

```es6
// Original classes
HTMLBodyElement === html.Body                      // true
HTMLSectionElement === html.Section                // true
HTMLDivElement === html.Div                        // true
document.createElement('div') instanceof html.Div  // true
// With new constructor
HTMLStyleElement === html.Style                    // true
new html.Style() instanceof html.Style             // true
// Inheritance
HTMLElement === html.Element                       // true
new html.Style() instanceof html.Element           // true
```
> Note: You can still access these classes with the original name `myDiv instanceof HTMLDivElement`

Exception made of classes like `Node` or `Element` that are not subclasses of HTMLElement and therefore dont stand in the `html` package but the global package (window).
Before completely loose it by remplacing by the shimmed version (see next [inserted shims](#the-inserted-shims)),
theses classes are saved into the `Natives` package:

* Natives.EventTarget
* Natives.Node
* Natives.Attr
* Natives.Element
* Natives.HTMLElement
* Natives.Document


### The inserted shims

Some behaviors need the overriden on the native class definitionn itself. 
A few classes had been rewritten subclasing the origin and inserted into the prototype chain of the native equivalent.

Theses classes are:

* Node (shim)
* Document (methods added, method overriden) TODO: shim to be able to `new Document("<html>...")`
* Element (shim)
* Attr (getter and method added)

The global reference name are replaced by shimed version of the class, but attention was made not to break inheritance so you can still test:

```es6
let myH = document.createElement('h1');
console.log( myH instanceof HTMLElement );
console.log( myH instanceof html.Element );
console.log( myH instanceof Element );
console.log( myH instanceof Node );
myH.setAttribute('foo', 42 );
console.log( myH.attributes.foo instanceof Attr );
```

#### Overclocking

The shim classes are callable.

```es6
let myDiv = new Element('div')                              // <div></div>
  , myCatalog = new Element('my:Catalog')                   // <my:Catalog></my:Catalog>
  , myIcon = new Node('http://www.w3.org/2000/svg', 'svg')  // <svg xmlns="http://www.w3.org/2000/svg"></svg>
  , myTextNode = new Node(3)                                // TODO
  , myButtonComponent = new Document('./path/to/comps/Button.xhtml') // TODO
  ;
```

The shim classes are extendable.

```es6
class MyButton extends html.Button {}
class MyButton extends html.Element {}
class MyStyle extends html.Style {}
class MyButton extends Element {}
class MyButton extends Node {}
```

> Note: subclass must follow the callable later pattern to have no `super()` call because native classes can't be instanciated (see [callable later pattern]())