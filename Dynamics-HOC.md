## Wrapper

The Dynamics Higher order component is at the heart of the telemetry capturing mechanism. It wraps your components and enhances them with functionality which uses lifecycle hooks and event handlers to record user interactions. The HOC takes in a unique component name as an additional parameter

```js
const Sample1 =  () => {
    // component logic
    ...
    return (
    ...
    )
}

export default withDynamics(Sample1, 'sample1');
```

## Boundary

The Dynamics HOC underneath it uses an Error boundary component for capturing Errors occuring inside your components. It also captures entire stack trace along side the timestamps.
```js
<DynamicsBoundary componentName={componentName}>
    <Component id={componentName} {...props} />
</DynamicsBoundary>
```


