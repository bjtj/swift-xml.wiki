# XmlNode

xml node

``` swift
public class XmlNode 
```

## Initializers

### `init(type:)`

``` swift
public init(type: XmlNodeType) 
```

## Properties

### `parent`

``` swift
public var parent: XmlNode?
```

### `type`

``` swift
public var type: XmlNodeType?
```

### `children`

``` swift
public var children: [XmlNode] 
```

### `namespace`

``` swift
public var namespace: String?
```

### `name`

``` swift
public var name: String?
```

### `value`

``` swift
public var value: String?
```

### `text`

``` swift
public var text: String?
```

### `attributes`

``` swift
public var attributes: [XmlAttribute] 
```

### `description`

``` swift
public var description: String? 
```

### `elements`

``` swift
public var elements: [XmlElement]? 
```

### `firstText`

``` swift
public var firstText: XmlText? 
```

### `isRoot`

``` swift
public var isRoot: Bool 
```

## Methods

### `hasAttribute(name:)`

``` swift
public func hasAttribute(name: String) -> Bool 
```

### `getAttribute(name:)`

``` swift
public func getAttribute(name: String) -> XmlAttribute? 
```

### `getElement(name:)`

``` swift
public func getElement(name: String) -> XmlElement? 
```

### `appendChild(node:)`

``` swift
public func appendChild(node: XmlNode) 
```
