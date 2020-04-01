# LoadBalancer
The `LoadBalancer` is a [`Server`](https://github.com/timvandam/ezrpc/wiki/Server) that load balances calls for other servers (round robin). It can also respond to calls itself (when the called method is defined in the `LoadBalancer` instance, otherwise the call will be load balanced to a child server)

#### 1.3.0 or later is required to use `LoadBalancer`

# Table of Contents

- [Constructor(servers, port, [options])](#constructorservers-port-options)
- [Properties](#properties)
- [Methods](#methods)
  - [selectClient()](#selectclient)

# Constructor(servers, port, [options])
- `servers` - An array of objects with the properties `host` and `port`, defining which servers to load-balance for
- `port` - The port to listen at
- `options` - Optional. These options are applied to the [`Client`](https://github.com/timvandam/ezrpc/wiki/Client) instances `LoadBalancer` creates to connect to its child servers.
- - `maxReconnectAttempts` - Default = -1 to infinitely attempt reconnecting
- - `reconnectStrategy` - Default = [Client.ReconnectStrategies.Linear(2)](https://github.com/timvandam/ezrpc/wiki/ReconnectStrategies#linearslope)

1.3.1 or later is required to use options

# Properties
Listed below are `LoadBalancer` properties meant to be used. `LoadBalancer` extends [`Server`](https://github.com/timvandam/ezrpc/wiki/Server), so all properties of `Server` are also properties of `LoadBalancer`
- `clients` - `Array` of `Client` instances connected to child servers
- `nextClient` - The index of the `Client` in the `clients` array that will be used for the next call

# Methods
### selectClient()
Returns a `Client` instance to use for a call and updates the `nextClient` property. This function can be modified to change the load-balancing approach