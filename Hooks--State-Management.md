Stateful function-based components-

One of the built-in hooks React provide is useState. We can use it to provide local state to function-based components. Basically, React brought the state object and the setState function to components without the need to create a class extending React.Component. the example below sums it up:


import React, { useState } from 'react';

function StatefulHello() {
  const [timesClicked, updateTimesClicked] = useState(0);

  return (
    <div>
      <h1>Hello, world!</h1>
      <h2>The button inside this component was clicked {timesClicked} times</h2>
      <button 
         type="button" 
         onClick={() => updateTimesClicked(timesClicked + 1)}
      >
        Update
      </button>
    </div>
  );
}
Sharing state between components
Every React developer faced this challenge before: The need to share state between non-connected components. State management libraries like Redux and Mobx came to the rescue, implementing the concept of creating a Store object and connecting/injecting it into any component that needs to consume the application state.
The useState hook is only local
Check the code below. There is no way AnotherComponent can be aware of how many times the user clicked the button.