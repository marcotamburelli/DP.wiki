# Components
A component is a JavaScript object which builds and provides access to a DOM node; moreover components expose the native node by the read only property `domNode`.
Since native nodes can be organized in a tree structure, components implementations provide methods to combine in the same way the wrapped node exposing following methods:
```typescript
append(child: any): void;
```
which is responsible to append a component to a parent; the wrapped DOM element is appended to the parent DOM element wrapped by the parent;
```typescript
remove(child: Component): void;
```
responsible to remove a component from a parent; the wrapped DOM element is detached from the parent DOM element wrapped by the parent component. 

Components can be appended also in declarative way, just embedding the component (or a generator) inside the JSX definition of another component.

There there are also the following relevant methods:
```typescript
createObservable<P>(observedEvent?: EventType): IsObservable<P>;

getData(): D;

setData(data: D): void;
```
but they will be explained later.

A component can be defined through JSX syntax:
```typescript
const element: dp.Component<Item, HTMLLIElement> = (
  <li id="MyId" onclick={(e) => { alert('hello'); }} >
    <div>Something</div>
  </li>
);
```
It will be enough to append the enclosed node to body to set it up:
```typescript
document.body.appendChild(element.domNode);
```
So the syntax defining components doesn’t generate a virtual dom to be applied to the native one calculating the differences, neither it creates a template which periodically applies and refresh native DOM, _it simply creates and wrap native DOM elements, allowing direct interaction with DOM structure_.
