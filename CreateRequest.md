# CreateRequest

``` swift
public protocol CreateRequest: ValidatableRequest
```

## Inheritance

[`ValidatableRequest`](/ValidatableRequest)

## Requirements

## Model

``` swift
associatedtype Model
```

## create(on:)

``` swift
func create(on request: Request) -> EventLoopFuture<Model>
```
