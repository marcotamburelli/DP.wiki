# Data
The UI is modeled around data, and is used to both present and produce data: we could display an array of entity within a list of a table, and we could produce an entity by collecting data from a form. The tool allows both to display and to produce data by embedding an object structure within a component. A component can take an object as input to fill specific elements (like input fields) with the field values of the object, and can produce an object whose fields takes the value from the same specific element.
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
If we call the `getData()` method from the created element, it will return the following object: `{ title: 'Something' }` because a non input HTML returns the value of text child.
While if we set an object like `{ title: 'Hello' }`, by calling `setData({ title: 'Hello' })` the inner text of the DIV will be replaced with a text node having value "Hello".

The result would be different in case we set an input:
```typescript
const element: dp.Component<Item, HTMLLIElement> = (
  <li id="MyId" onclick={(e) => { alert('hello'); }} >
    <input name="title" type="text" />
  </li>
);
```
In such case the field of the produced object would take the value introduced by the user in the HTML input field. While by providing a compatible object it will fill the HTML input field.

Therefore components not only define the DOM structure, but also allow to define a mapping from a data set to specific DOM properties. The template implicitly defines an entity, where that entity can be provided to the component to set specific values.

## Binding

The tool, by default, binds string from/to string, but in general there is the need of a more complete mapping process, for example string from/to number. In order to achieve this result a special object should be provided to the field expressing the value from data. It is called *binder*, and it should implement the following interface:
```typescript
interface Binder<D, V> {
  get?(value: V): D;
  set?(data: D): V;
}
```
where the method `get` takes as input the bound value transforming it to a value of the type matching the data entity, and `set` takes as input the value from the data entity returning the value to be bound to the HTML element. The binder once defined should be provided to the the `bind` property:
```typescript
const myBinder = {
  get(v) { return v; },
  set(v) { return v; }
};

const element: dp.Component<Item, HTMLLIElement> = (
  <li id="MyId" onclick={(e) => { alert('hello'); }} >
    <input name="title" type="text" bind={ myBinder } />
  </li>
);
```
In this example the binder just maps the same value.
The library expose 2 predefined binders:
1. `dp.IDENTITY_BINDER` just maps any value to any value.
2. `dp.INT_BINDER` parse the DOM value (string) to an integer number, and the data field value (which is expected to be a number) to a string. 

## Native Properties Binding
A binder can be used to bind a DOM attribute to an entity data.

### Attributes Binding
Standard DOM attributes attributes can be mapped to the data entity by providing a binder:
```typescript
const idBinder = {
  set: (id: number) => `item-${id}`,
  get: (str: string) => parseInt(str.split('-')[1])
};

const element: dp.Component<Item, HTMLLIElement> = (
  <li id={ idBinder } onclick={(e) => { alert('hello'); }} >
    <input name="title" type="text" />
  </li>
);
```
considering an entity defined as follow:
```typescript
{
  id: number;
  title: string;
}
```
* __Setting the Data Entity__: The entity `id` field is transformed to a string and assigned to the DOM `id` attribute.
* __Getting the Data Entity__: The DOM `id` attributes is parsed and transformed to a number, then assigned to the entity `id` field.

Note that a single component cannot bind to both native properties and field property: the following definition will have unexpected results:
```typescript
const element: dp.Component<Item, HTMLLIElement> = (
  <div id={ idBinder } onclick={(e) => { alert('hello'); }} name="title">
  </div>
);
```

### Style Binding
Since `style is a valid DOM property, it's possible to bind a style to an entity field.

The style can be provided in the classical way: a string form: `background-color: red; padding-top: 12px`, or in the object form: `{ backgroundColor: 'red', paddingTop: '12px' }`.
The canonical form is an object, therefore the binder getter always returns an object.

Once bound getting data will map the `style` property to the the `style` field as an object having css styles in camel case and values as the javascript `element.style: CSSStyleDeclaration` DOM element field properties type.

### Class Binding
As for styles also the `class` property can be bound.

The class can be provided in following ways:
1. The classical way as a string: `'my-class-1 my-class-2'`.
2. An array of strings: `['my-class-1', 'my-class-2']`.
3. An object whose fields are class names, and whose value is a boolean that when true the name is 
included in the class list: `{ ['my-class-1']: true, ['my-class-2']: true }`. (It doesn't ensure the sequence order).

The canonical form is the array form.
