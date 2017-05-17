For example to create `HelloWorld` component
and use it in your *index.html* file as follow:

```html
<hello-world who="Unicorn"></hello-world>
```

You could setup component like shown below:

1. Template file `hello-world.html`

```html
<h1>Hello<span id="who"></span>!</h1>
```

2. Javascript file `hello-world.js`

```javascript
import { WebComponent } from 'web-component'

@WebComponent('hello-world', {
  template: require('./hello-world.html'),
  shadowDOM: true
})
export class HelloWorld extends HTMLElement {
  constructor() {
    super();
    this._who = null; //this property is bind to element attribute becouse of observedAttributes
  }

  static get observedAttributes() {
    return ['who'];
  }

  // Only called for the who attributes due to observedAttributes
  attributeChangedCallback(name, oldValue, newValue) {
    //this._who = newValue; this is handled by WebComponent decorator
    this._updateRendering();
  }

  connectedCallback() {
    // this is handled by WebComponent decorator
    // if (this.hasAttribute('who')) {
    //   this._who = this.getAttribute('who');
    // }
    this._updateRendering();
  }

  // Decorator creates setter/getter methods for observed attributes
  //we do not ahve to do this

  // get who() {
  //   return this._who;
  // }

  // set who(v) {
  //   this.setAttribute("who", v);
  // }

  _updateRendering() {
    this.shadowRoot.querySelector('#who').textContent = `, ${this._who}`;
  }
}
```