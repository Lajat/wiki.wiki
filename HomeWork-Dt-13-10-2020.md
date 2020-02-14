Q1. Write about What is CSS Modules and Why do you need it??
Ans- CSS Modules are CSS files in which all class names and animation names are scoped locally by default.

     We use CSS Modules to avoid classes with same names.The class names it generates are unique and localized to its component for us, so we’ll never need to think about what to name our classes ever again.

Q2. Difference between stateful and stateless component?
Ans- Stateful components are keeping track of changing data, while stateless components print out what is given to them via props, or they always render the same thing. Notice the stateless component is written as a function.

Q3. Difference between props and state?
Ans- State are used to store the data your current page needs in your controller-view.
     Props are used to pass data & event handlers down to your child components.

     Props
     i.) are immutable
     ii.)which lets React do fast reference checks
     iii.)are used to pass data down from your view-controller
     iv.)your top level component
     v.)have better performance
     vi.)use this to pass data to child components

     State
      i.)should be managed in your view-controller
      ii.)your top level component
      iii.)is mutable
      iv.)has worse performance
      v.)should not be accessed from child components
      vi.)pass it down with props instead