# CreateRequest

``` swift
public protocol CreateRequest: ValidatableRequest
```

## Inheritance

[`ValidatableRequest`](./ValidatableRequest)

## Requirements

### create(on:​)

``` swift
func create(on request: Request) -> EventLoopFuture<Model>
```
