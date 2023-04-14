Although this library is meant for react we do also have a Redux middleware provided which hooks into the Dynamics Telemetry service and helps captures all actions streamed to the redux store.

```js

import dynamicsMiddleware from '../lib/DynamicsMiddleware';
import { applyMiddleware, createStore } from 'redux';

const store = createStore(reducer, applyMiddleware(dynamicsMiddleware));
```

The action type is available in componentName field and the action payload is serialized to JSON and stored in url field of telemetry object