`document.registerElement` returns a constructor, which you then can use to call:

```javascript
class FooElement extends HTMLElement {
  ...
}
const FooElementCtor = document.registerElement('element-name',FooElement);
const FooInstance = new FooElementCtor();
document.querySelector('body').appendChild(FooInstance);
```

**Using the constructor of FooElement directly** will throw an **Invalid Constructor-exception**. As I generate the DOM completely programatically, Calling the constructor directly may be supported in future, or it is just an error in the spec.