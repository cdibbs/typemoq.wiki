**Motto:** "You _can_ do it!" and "Oh, that wasn't so bad!" :smiley: 

When coming to TypeMoq from other stacks (particularly .NET's Moq), you'll encounter some situations that make you wonder whether TypeMoq is really up to the task. Well, never fear! These have so far proved to be mere stack-induced differences, not show-stopping platform limitations.

Here is a list of such scenarios, and their solutions.

## Mocking an interface where a constructor is required.

### Problem
Mocking an interface produces mocks incompatible with consumers that expect to compare types.

```typescript
let mock1: TypeMoq.IMock<IMyWidget> = TypeMoq.Mock.ofType<IMyWidget>();
Expect(mock1.object instanceof IMyWidget).toBe(true); // not valid TypeScript!
Expect(mock1.object instanceof MyWidget).toBe(false);
```

### Solution
Provide a constructor to `ofType` in one of several ways.

```typescript
let mock2: TypeMoq.IMock<IMyWidget> = TypeMoq.Mock.ofType<IMyWidget>(MyConcreteWidget);
let mock3: TypeMoq.IMock<IMyWidget> = TypeMoq.Mock.ofType<MyConcreteWidget>();
Expect(mock2.object instanceof MyConcreteWidget).toBe(true);
Expect(mock3.object instanceof MyConcreteWidget).toBe(true);
```

## Not running the mocked constructor

### Problem
TypeMoq unexpectedly runs the constructor of the mocked class.
```typescript
class Widget {
  private internalState: any;
  constructor() {
    internalState = doSomething();
  }

  private doSomething() { /* ... */ }
}

let widgetMock: TypeMoq.IMock<IWidget> = TypeMoq.Mock.ofType<IWidget>(Widget);
```

### Solution
Mock _only_ the class instead of the interface.
```typescript
let widgetMock: TypeMoq.IMock<IWidget> = TypeMoq.Mock.ofType<Widget>();
```