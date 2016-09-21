# What has changed in natives DOM objects

All classes that begin with `HTML` and finish by `Element` are referenced into the `html` package.

```es6
console.log( HTMLBodyElement === html.Body );       // true
console.log( HTMLSectionElement === html.Section ); // true
console.log( HTMLDivElement === html.Div );         // true
document.createElement('div') instanceof html.Div;  // true
console.log( HTMLStyleElement === html.Style );     // true


console.log( HTMLElement === html.Element );        // true
```
> Note: You can still access these classes with 
Document
Node
Element