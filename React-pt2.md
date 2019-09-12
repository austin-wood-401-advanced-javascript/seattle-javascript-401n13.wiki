When using setState try to call it only once per function before you run your render function again. The reason this is important is that when you call setState it does not update your "state" until you render it. If you try to setState before it renders you might end up just overwriting the state you just tried to set. 

The syntax for event handling in React is slightly different from HTML. This code snippet while small seemed important to have as a reference. ``` <button onClick={activateLasers}>
  Activate Lasers
</button> ```

To be totally honest I dont think I have a great grasp on when to write a class vs when to write a function in React but I do know that if you need state in your component you either have to write it as a class or have the parent control the state of that component. 