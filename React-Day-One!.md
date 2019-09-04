React looks really weird but from my understanding it's basically building a page in the JS files and sticking it to the html by the root. 

Tips: Use React.Fragment to not make nested/ extra divs in your renders. shorthand is <> </>

````function App() {`
  `return (`
    `<React.Fragment> // <>`
      `<Header />`
      `<div>Hello</div> `
    `</React.Fragment>   //</>`
  `);`
`}```` 

 * this.setState() rerenders the state of the class it is component its attached to.
* React is like EJS but on drugs. -John Cokos
