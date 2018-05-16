# Group
A group is container which groups a set of components:
```typescript
const element: dp.Container<Item, HTMLDivElement> = (
  <div>
    Book:
    <dp.Group name="book">
      <input name="author" type="text" class="form-control" />
      <input name="title" type="text" class="form-control" />
    </dp.Group>
  </div>
);
```
It's just a logical grouping, which helps to provide a mapping between a set of component and an object. The above case maps the defined element to an entity of the form:
```typescript
{
  book: {
    author: string;
    title: string;
  }
}
```
