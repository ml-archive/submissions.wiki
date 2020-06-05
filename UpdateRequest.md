# UpdateRequest

``` swift
public protocol UpdateRequest: RequestMakeable
```

## Inheritance

[`RequestMakeable`](/RequestMakeable)

## Requirements

## Model

``` swift
associatedtype Model
```

## find(on:)

``` swift
static func find(on request: Request) -> EventLoopFuture<Model>
```

## validations(for:on:)

``` swift
static func validations(for model: Model, on request: Request) -> EventLoopFuture<Validations>
```

## update(\_:on:)

``` swift
func update(_ model: Model, on request: Request) -> EventLoopFuture<Model>
```
