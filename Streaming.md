# Streaming
As it has been already shown, it’s possible to bind DOM event to a function:
```typescript
const element: dp.Container<App, HTMLDivElement> = (
  <div id="MyId" onclick={(e) => { alert('hello') }} >
    <input name="title" type="text" class="form-control" />
  </div>
);
```
It is possible to have a better control over events emissions, by extending simple DOM event handling by defining observables.

Observables allow to create a stream from DOM events:
```typescript
const element: dp.Container<App, HTMLDivElement> = (
  <div id="MyId" onclick={{ eventType: 'type', emitter: () => element.getData() }} >
    <input name="title" type="text" class="form-control" />
  </div>
);
```
This tells to the component that on click event a message should be streamed; the message structure is defined by the onclick value: it consists is an object defined as follow:
```typescript
{
  eventType: EventType;
  emitter?(e?: Event): any;
}
```
1. `eventType`: It’s just a string which should be used to identify the type of emitted message.
2. `emitter`: it’s a function whose return value is used to determine the message payload. *Note that in case the emitter is not defined the payload will be the data of the top container from which the stream has been requested*.

Components exposes the method to enable the creation of an Observable:
```typescript
createObservable<P>(observedEvent?: EventType): IsObservable<P>
```
Where the parameter `observedEvent` when provided is the event type defined by `eventType` field in the event definition, and it will filter only messages with that event type.

Hence the tool enables reactive programming.

In order to initialize a stream a streaming library is required, for example *RxJs*.
```typescript
const stream = Observable.from(element.createObservable<Item>());
```
then to listen the stream:
```typescript
const listener = dp.listen(stream);
```
finally the stream should be subscribed in order to be consumed:
```typescript
const myFunction: (payload) => void = (payload) => {
  ...
};

listener.on('type').execute(myFunction);
```
In this way when the listener receives a message of type type the provided function is executed. myFunction is executed by providing the payload -in our case the element data- as first argument.
Of course the stream can also follow the standard usage and a direct subscription could be created by invoking the subscribe method as specified for *Observables*.
