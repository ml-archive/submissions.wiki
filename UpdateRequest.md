# UpdateRequest

``` swift
public protocol UpdateRequest: ValidatableRequest
```

## Inheritance

[`ValidatableRequest`](/ValidatableRequest)

## Requirements

## Model

``` swift
associatedtype Model
```

## update(\_:on:)

``` swift
func update(_ model: Model, on request: Request) -> EventLoopFuture<Model>
```

## validations(for:on:)

``` swift
static func validations(for model: Model, on request: Request) -> EventLoopFuture<Validations>
```
