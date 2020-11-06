# ValidatableRequest

``` swift
public protocol ValidatableRequest: RequestMakeable
```

## Inheritance

[`RequestMakeable`](./RequestMakeable)

## Requirements

### validations(on:​)

``` swift
static func validations(on request: Request) -> EventLoopFuture<Validations>
```
