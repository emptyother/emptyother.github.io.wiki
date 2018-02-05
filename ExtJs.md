This is mostly for Ext Js 3.4.0.

## Ext.util.Observable

Base class that handles events. This is not DOM events, but are often bound to the DOM events. Doesn't do any rendering.

Useful methods:

* **addListener(eventName, handler)**: Add a function to a list in the property `this.events[eventName]`.
* **on(eventName, handler)**: Alias of addListener.
* **fireEvent(eventName, ...args)**: Iterates trough every function in `this.events[eventName]` and calls them with the arguments.
* **enableBubble('myEvent')**: When myEvent is fired, calls `this.container.fireEvent('myEvent')`.
* **un(..)**: Alias of removeListener.

## Ext.Component (extends Ext.util.Observable)

Base class for almost all Ext JS classes. Handles rendering.

Useful configs:

* `{ renderTo: myDiv }` Calls `render(myDiv)` immediatly after constructor.
* `{ autoEl: { tag: 'div', cls: 'myClass' } }` How the DOM element should look like.
* `{ tpl: new Ext.Template("<div>{myName}</div>") }` A template for rendering this component.
* `{ data: { myName: 'My Name' } }` If you have set a `tpl`, this object gets merged into the template.
* `{ html: 'My text' }` If you aren't using a template and data, this just renders text directly to `this.el.dom.innerHTML`.

Useful methods: 

* **render(myDiv)**: Creates a Ext.Element in `this.el`. Renders the component to `this.el.dom`.
* **getEl()**: Returns `this.el`.
* **setVisible(bool) / show() / hide()**
* **setDisabled(bool) / enable() / disable()**
* **update(data)**: Re-renders `this.el.dom` using this data and the template.

Javascript example:

	const target = document.getElementById('myTarget') as HTMLElement;
	const g = new Ext.Component({
		html: 'This is ExtJS body text.'
	});
	g.render(target);

Result:

	<div id="myTarget">
		<div id="ext-comp-1018">This is ExtJS body text.</div>
	</div>
