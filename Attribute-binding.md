We can easy __bind attributes__ for our _custom element_. By providing array of _attr names_ in a static function `observedAttributes`. By defining _attr_ name for example `who`
```javascript
import { WebComponent } from 'web-component'

@WebComponent('hello-world', {
  template: require('./hello-world.html')
})
export class HelloWorld extends HTMLElement {
  static get observedAttributes() {
    return ['who'];
  }
}
```
Docorator will handle for us:

1. What happens is that decorator adds a class property which you can access `this._who` for example to set a default value in a controller
```javascript
import { WebComponent } from 'web-component'

@WebComponent('hello-world', {
  template: require('./hello-world.html')
})
export class HelloWorld extends HTMLElement {
  constructor() {
    super();
    this._who = null;
  }
}
```

2. Next thing is it watches `attributeChangedCallback` and whenever attribute `who` is changed it updates `this._who` property.
```html
<hello-world who="Unicorn"></hello-world>
```

3. It watches `connectedCallback ` and if our _custom element_ has attribute `who` it updates `this._who` property

4. It adds getter and setter methods, this way we can access, and change _attr_ value with ajvascript.

```javascript
const helloWorldComponent = document.findElementById('example');
helloWorldComponent.who; //display value of this._who
helloWorldComponent.who = 'Unicorn'; //sets attr and this._who property value to Unicorn
```