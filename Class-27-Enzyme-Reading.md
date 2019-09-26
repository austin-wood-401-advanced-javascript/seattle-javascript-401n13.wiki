# Enzyme: 
## Enzyme is a testing tool for react that allows you to find and wrap your React App's components and test each part of them with different scopes. 
## Enzyme tools: Some methods I thought would be helpful to document here so I don't have to hunt them down later. 
### Shallow( <componentName>)
* This searches for the component named componentName and returns a wrapper instance of it and it's children. 
##### .find(selector)
* Finds every node in the render tree that matches the (selector).
##### .findWhere(predictate)
* Find every node in the render tree that returns true for input function which is (predictate).
##### .filterWhere(predicate) 
* removes nodes in the current wrapper that return false, this feels like the inverse function of findWhere. 