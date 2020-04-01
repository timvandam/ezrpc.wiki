# Table of Contents

- [Constructor(port)](#constructorport)
- [Properties](#properties)
- [Methods](#methods)
  - [addMethods(methodObject)](#addmethodsmethodobject)
  - [addMethods(...methods)](#addmethodsmethods)
  - [removeMethods(...methods)](#removemethodsmethods)

# Constructor(port)
- `port` - The port to listen at

# Properties
Each `Server` instance has various properties. Listed below are all properties intended to be used.
- `methods` - A `Proxy` that contains all methods available to connected clients
- `module` - A `Proxy` that contains the property `exports`, which can be used to set add many methods to the `methods` property
  - 1.2.0 or later is required to access this property
  - `module.exports` is the same as `methods`
  - `module.exports = { ... }` clears `methods` and then adds all methods in the provided object
- `server` - A `net.Server` instance. You can use this to add additional listeners

# Methods
Not all methods are listed here, only methods that are intended to be used

### addMethods(methodObject)
- `methodObject` - An `object` mapping method names to `functions`
#### 1.1.1 or later is required to use this method
Adds or overwrites methods exposed to the client

### addMethods(...methods)
- `...methods` - Named `functions`
#### 1.1.1 or later is required to use this method
Adds or overwrites methods exposed to the client

### removeMethods(...methods)
- `...methods` - Method names or named `functions`
#### 1.1.1 or later is required to use this method
Removes methods exposed to the client