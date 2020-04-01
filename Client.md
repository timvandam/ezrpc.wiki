# Table of Contents

- [Constructor(host, port, [options])](#constructorhost-port-options)
- [Properties](#properties)
- [Methods](#methods)
  - [call(methodName, ...args)](#callmethodname-args)

# Constructor(host, port, [options])
- `host` - The address of the server to connect to
- `port` - The port of the server to connect to
- `options` - Optional
  - `maxReconnectAttempts` - Default = 5. The amount of times to attempt to reconnect before destroying this instance. Can be set to `-1` to infinitely try reconnecting
    - 1.1.1 or later is required to use this option
  - `reconnectDelay` - Default = 1000 ms. The delay between reconnect attempts. Is used by `reconnectStrategy`
    - 1.1.1 or later is required to use this option
  - `reconnectStrategy` - Default = [Client.ReconnectStrategies.Exponential(2)](https://github.com/timvandam/ezrpc/wiki/ReconnectStrategies#exponentialbase). A function that computes the delay between subsequent reconnect attempts. Receives the arguments `previousAttempts` and `reconnectDelay`
    - 1.3.0 or later is required to use this option


# Properties
Listed below are `Client` properties meant to be used
- `socket` - A `net.Socket` instance. Can be used to add listeners
- `methods` - A `Proxy` that will return a call to the server whenever a property is accessed
- `reconnecting` - A `boolean` indicating whether the client is currently attempting to reconnect with the server
- `destroyed` - A `boolean` indicating whether reconnecting has failed
- `ReconnectStrategies` - View [ReconnectStrategies](https://github.com/timvandam/ezrpc/wiki/ReconnectStrategies)
  - 1.3.0 or later is required to use this property

# Methods
Not all methods are listed here, only methods that are intended to be used

### call(methodName, ...args)
- `methodName` - The name of the function to call
- `...args` - The arguments to provide to the function. Arguments should will compatible with JSON as they are transported to the server as JSON with `JSON.stringify`. Tip: you can recreate classes on a remote server with `Object.assign(Object.create(MyClass.prototype), receivedJson)`
#### 1.1.1 or later is required to use this method
Returns a `Promise` that will resolve/reject with whatever the remote function call returns/throws. While you can freely use this method, it is recommended to use the `methods` property instead. `client.methods.myMethod` will return `client.call.bind(this, 'myMethod')`, so there is virtually no difference to using `call`.