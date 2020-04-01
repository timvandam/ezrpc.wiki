# ReconnectStrategies
`ReconnectStrategies` can be used to adjust the reconnect behavior of `Client` instances. `ReconnectStrategies` are `functions` that receive `previousAttempts` and `reconnectDelay` as arguments and return an adjusted `reconnectDelay` that will be used as delay before attempting the next reconnect.

# Table of Contents

- [Properties](#properties)
- [Methods](#methods)
  - [Exponential([base])](#exponentialbase)
  - [Linear([slope])](#linearslope)

# Properties
Listed below are static properties of the `ReconnectStrategies` class
- `Static` - A `ReconnectStrategy` that always returns `reconnectDelay`

# Methods
All methods below are static. They can be used to generate `ReconnectStrategies`

### Exponential([base])
- `base`. Optional. Default = 2
#### 1.3.0 or later is required to use this method
Returns a `function` using the formula `reconnectDelay * base^previousAttempts` to compute the returned `reconnectDelay`

### Linear([slope])
- `slope` - Optional. Default = 2
#### 1.3.0 or later is required to use this method
Returns a `function` using the formula `reconnectAttempts * slope * previousAttempts` to compute the returned `reconnectDelay`