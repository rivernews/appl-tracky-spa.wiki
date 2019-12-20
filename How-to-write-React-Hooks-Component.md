How to write new components that use React Hook, in Typescript?

1. You have to write functional component to use hook. The idea of hook is to get rid of class component, allowing you to get access to stateful stuff even if you write functional component that is fast to render.

2. The first problem when writing in Typescript is typing of the function. Here is how you should write it:

```ts
import React, { Component, FunctionComponent } from "react";

interface IMyComponentProps {

}

const myComponent: FunctionComponent<IMyComponentProps> = (props) => {
  return <div>My component works!</div>
}
```

3. And you can use local state management like this

```ts
import React, { Component, FunctionComponent, useState } from "react";

...

const myComponent: FunctionComponent<IMyComponentProps> = (props) => {
  const [myStateAttribute, setMyStateAttribute] = useState("My attribute initial value");
  return <div>My component works!</div>
}
```

4. How do we write UI callback function where user behavior changes component state?

```ts
import React, { Component, FunctionComponent, useState } from "react";

...

const myComponent: FunctionComponent<IMyComponentProps> = (props) => {
  const [myStateAttribute, setMyStateAttribute] = useState("My attribute initial value");
  const myUICallbackFunction = (event: any) => {
    // You can call state hook here
    setMyStateAttribute("my new state value");
  }
  return <input onChange={myUICallbackFunction}>
}
```