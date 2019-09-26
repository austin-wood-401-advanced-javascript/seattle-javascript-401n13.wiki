Before Context we could only manage state by passing it up or down parent-child relationships. With the use of context we can pass state between siblings. 
This uses an opt in system by using the <consumer> tag.
### New Terms: 
##### Provider:
* Passes state down to all of the children to play with.
#### Consumer:
* Uses the state passed down by the provider.
I think my biggest take away from this is to use this sparingly. I would probably use this when I know for a fact that the component will only have 3-4 children at most so that I don't get big scary global states. 
