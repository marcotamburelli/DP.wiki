# Container
A *container* is a component which binds to an object; each named descendant maps to the entity field with the same name.
A container should define a tree structure:
```typescript
 const element: dp.Container<Item, HTMLLIElement> = (
   <li id="MyId" onclick={(e) => { alert('hello') }} >
     <input name="title" type="text" class="form-control" />
   </li>
 );
```
more in general each component with children is a container.

By invoking `getData()` from the above component, it returns an entity of the form `{ title: 'something' }`.

Containers can be nested in order to model a complex entity.

The container class exposes 2 methods to access inner components:
```typescript
queryByName<C extends Component>(name: string): C[];
```
which returns an array of inner components by `name` property. Nota that the more than one sub component can have the same name.
```typescript
queryById<C extends Component>(id: string): C;
```
which returns the inner component matching the given id.

### Note
Note that calling `getData`/`setData` of an element consisting in one DOM node (a component), without a subtree like:
```typescript
const element: dp.Component<Item, HTMLInputElement> = (
  <input name="title" type="text" class="form-control" />
);
```
or
```typescript
const element: dp.Component<Item, HTMLDivElement> = (
  <div name="title">Something</div>
);
```
will not return/provide an object with a title property; the invocation of `getData()` returns just the control value; in the other hand it is required to invoke `setData()` in order to properly provide the value which will be visualized in the control.
Therefore the `name` property at this level is ignored.