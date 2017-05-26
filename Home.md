*web-component* is a lightweight library providing interface for building [web components](https://www.webcomponents.org/).

Package provides a `decorator` function that allows you to:

- easy define [Custom Elements](https://www.webcomponents.org/introduction#custom-elements)
- styling a custom element
- creating elements from a template
- attribute binding
- encapsulate style and markup using [Shadow DOM](https://www.webcomponents.org/introduction#shadow-dom)
- extending other custom elements or even the browser's built-in HTML

```javascript
import { WebComponent } from 'web-component'

@WebComponent('hello-world', {
  template: require('./hello-world.html'),// provide template
  styles: require('./hello-world.css'), //provide styles
  extends: 'button', //default does not extends any
  shadowDOM: true //default false
})
export class HelloWorld extends HTMLElement {}
```

If *_shadowDOM_* option is set to `true` then *_template_* and *_styles_* will be attached to [shadowRoot](https://w3c.github.io/webcomponents/spec/shadow/#concept-shadow-root). If there is no *_shadowRoot_*, it will be created with [mode](https://w3c.github.io/webcomponents/spec/shadow/#dom-shadowroot-mode) `open`.

### Important

`@WebComponent` decorator return a constructor returned by `document.registerElement`, which you then can use to call:

```javascript
@WebComponent('hello-world')
class FooElement extends HTMLElement {
  ...
}
const FooInstance = new FooElement();
document.querySelector('body').appendChild(FooInstance);
```

**Using the constructor of FooElement directly** without `WebComponent` decorator, will throw an **InvalidConstructor** - exception.

```javascript
class FooElement extends HTMLElement {
  ...
}
const FooElementCtor = document.registerElement('element-name',FooElement);
const FooInstance = new FooElement();     //will throw InvalidConstructor
const FooInstance = new FooElementCtor(); //will work
document.querySelector('body').appendChild(FooInstance);
```

Calling the constructor directly may be supported in future, or it is just an error in the spec.