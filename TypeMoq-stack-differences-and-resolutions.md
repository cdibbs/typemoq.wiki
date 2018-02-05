# TypeMoq stack differences and resolutions

**Motto:** "You _can_ do it!" and "Oh, that wasn't so bad!" :smiley: 

When coming to TypeMoq from other stacks (particularly .NET's Moq), you'll encounter some situations that make you wonder whether TypeMoq is really up to the task. Well, never fear! These have so far proved to be mere stack-induced differences, not show-stoppers. Here is a list of such scenarios, and their solutions.

## Running the mocked constructor

### Problem
TypeMoq unexpectedly runs the constructor of mocked class.
```typescript
class Widget {
  private internalState: any;
  constructor() {
    internalState = doSomething();
  }

  private doSomething() { /* ... */ }
}

let widgetMock = TypeMoq.Mock.ofType<IWidget>(Widget);
```

### Solution
Mock the class instead of the interface.
```typescript
let widgetMock: TypeMoq.IMock<IWidget> = TypeMoq.Mock.ofType<Widget>();
```