# List
A *list* is something similar to a container, but instead of binding an object, it binds an array;
it is defined by the special tag `dp.List`:
```typescript
const app: dp.Container<App, HTMLDivElement> = (
 <div class="app">
   <div>
     <h2>Items</h2>
     <ul>
       <dp.List id="list" name="items">
         <li>
           <div name="text">Something</div>
         </li>
       </dp.List>
     </ul>
   </div>
 </div>
);
```
In this example the container app is bound to an entity of the following type:
```typescript
interface App {
  items: { text: string }[];
}
```

When setting the data (`setData()`) the list generates as many copies of the inner definition as there are elements in the `items` array. In the other hand requesting the data (`getData()`) fills the entity with an array whose elements are the data of each single child of the list.

The list container is a container, hence it exposes query methods:
```typescript
queryByName<C extends Component>(name: string): C[];

queryById<C extends Component>(id: string): C;
```

it also exposes the functionality to query a child element by its position within the list:
```typescript
queryByIdx<C extends Component>(idx: number).
```