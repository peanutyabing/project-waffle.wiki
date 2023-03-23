Welcome to the the first Wiki post! If you are here, you surely have noticed that Waffle was built with class components. React also provides functional components, introduced in React 16.8. I will share some reflections about the advantages of each.

Waffle is my first project built with React. At the time, I was simply more familiar with class components. On hindsight, not only was it feasible to write the components as functions, the effect hook would be less clunky in some instances:

`componentDidUpdate(prevProps, prevState) {
    if (this.props.playDaily !== prevProps.playDaily) {
      if (this.props.playDaily) {
        this.setState(dailyWaffleState);
      } else {
        dailyWaffleState = { ...prevState };
        this.playAgain();
      }
    }
  }`

Easier to optimize: Class components can be easier to optimize than functional components in certain situations. This is because class components have access to the shouldComponentUpdate method, which allows developers to control when a component should re-render. This can help to avoid unnecessary re-renders and improve performance.

More consistent with other libraries: Class components are more consistent with other libraries and frameworks that use class-based OOP programming, such as Angular and Vue. This can make it easier to integrate React components with other parts of a larger application.
