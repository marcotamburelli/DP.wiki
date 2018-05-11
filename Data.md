# Data
The UI is modeled around data, and is used to both present and produce data: we could display an array of entity within a list of a table, and we could produce an entity by collecting data from a form. The tool allow to both display and produce data by embedding an object structure within a component. A component can take an object as input to fill specific elements (like input fields) with the field values of the object, and can produce an object whose fields takes the value from the same specific element.
A component has 2 methods in order to get and set data.
```typescript
getData(): D;

setData(data: D): void;
```

It's enough to define the HTML name attribute to tell the tool that a component is capable to receives/produces data:
```typescript
const element: dp.Component<Item, HTMLLIElement> = (
  <li id="MyId" onclick={(e) => { alert('hello'); }} >
    <div name="title">Something</div>
  </li>
);
```
If we call the `getData()` method from the created element, it will return the following object: `{title: "Something"}` because a non input HTML returns the value of text child.
While if we set an object like `{title: "Hello"}`, by calling `setData({title: "Hello"})` the inner text of the DIV will be replaced with a text node having value "Hello".

The result would be different in case we set an input:
```typescript
const element: dp.Component<Item, HTMLLIElement> = (
  <li id="MyId" onclick={(e) => { alert('hello'); }} >
    <input name="title" type="text" />
  </li>
);
```
In such case the field of the produced object would take the value introduced by the user in the HTML input field. While by providing a compatible object it will fill the HTML input field.

Therefore components not only define how the DOM structure, but also allow to define a mapping from a data set to specific DOM properties. The template implicitly defines an entity, where that entity can be provided to the component to set specific values.

## Binding
TODO

## Native Properties Binding

### Attributes Binding

### CSS Binding

### Class Binding