#### ComponentDidMount() 
* This runs when the react app first initializes.  
#### ComponentWillUnmount() 
* this method is called when a component is about to be removed. This is helpful when you're going to be removing a component that has listeners so you can turn off those listeners. 
#### Props.children 
* useful when you don't care about the content inside of the "box" that you're putting the children in. This is all about abstraction.
* only change state with setState();
#### To update an object like this people {name:luke, age:25,planet:tattoone}
* people = { ...people,weapon:lightsaber}