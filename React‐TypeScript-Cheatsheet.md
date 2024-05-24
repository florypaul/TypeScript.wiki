### Setting Up
Install TypeScript and React types:

                npm install --save-dev typescript @types/react @types/react-dom

Add tsconfig.json:

                {
                  "compilerOptions": {
                    "target": "ES6",
                    "module": "ESNext",
                    "jsx": "react",
                    "strict": true,
                    "moduleResolution": "node",
                    "esModuleInterop": true,
                    "skipLibCheck": true
                  }
                }

## Components
### Function Components:


                import React from 'react';

                interface Props {
                  name: string;
                  age?: number;
                }

                const Greeting: React.FC<Props> = ({ name, age }) => (
                  <div>
                    Hello, {name}. {age && `You are ${age} years old.`}
                  </div>
                );

                export default Greeting;

### Class Components:


                import React, { Component } from 'react';

                interface Props {
                  name: string;
                }

                interface State {
                  count: number;
                }

                class Counter extends Component<Props, State> {
                  state: State = {
                    count: 0,
                  };

                  render() {
                    return (
                      <div>
                        <p>{this.props.name}, you clicked {this.state.count} times</p>
                        <button onClick={() => this.setState({ count: this.state.count + 1 })}>
                          Click me
                        </button>
                      </div>
                    );
                  }
                }

                export default Counter;

## Hooks
### useState:


                import React, { useState } from 'react';

                const Counter: React.FC = () => {
                  const [count, setCount] = useState<number>(0);

                  return (
                    <div>
                      <p>You clicked {count} times</p>
                      <button onClick={() => setCount(count + 1)}>Click me</button>
                    </div>
                  );
                };

                export default Counter;


### useEffect:

                import React, { useState, useEffect } from 'react';

                const Timer: React.FC = () => {
                  const [count, setCount] = useState<number>(0);

                  useEffect(() => {
                    const timer = setInterval(() => setCount(count + 1), 1000);
                    return () => clearInterval(timer);
                  }, [count]);

                  return <div>{count}</div>;
                };

                export default Timer;

## Props and State Types
### Defining Props and State:

                interface Props {
                  name: string;
                  age: number;
                }

                interface State {
                  isLoggedIn: boolean;
                }

### Using Props and State in Class Components:

                class User extends React.Component<Props, State> {
                  state: State = {
                    isLoggedIn: false,
                  };

                  render() {
                    return (
                      <div>
                        {this.state.isLoggedIn ? `Welcome, ${this.props.name}` : 'Please log in.'}
                      </div>
                    );
                  }
                }

## Event Handling
### Typing Event Handlers:


                const handleChange = (event: React.ChangeEvent<HTMLInputElement>) => {
                  console.log(event.target.value);
                };

                const handleClick = (event: React.MouseEvent<HTMLButtonElement>) => {
                  console.log('Button clicked');
                };

## Refs
### Using Refs with Hooks:

                import React, { useRef } from 'react';

                const InputFocus: React.FC = () => {
                const inputRef = useRef<HTMLInputElement>(null);

                const focusInput = () => {
                    inputRef.current?.focus();
                  };

                  return (
                    <div>
                      <input ref={inputRef} type="text" />
                      <button onClick={focusInput}>Focus Input</button>
                    </div>
                  );
                };

                export default InputFocus;

### Using Refs in Class Components:

                class InputFocus extends React.Component {
                  private inputRef = React.createRef<HTMLInputElement>();

                  focusInput = () => {
                    this.inputRef.current?.focus();
                  };

                  render() {
                    return (
                      <div>
                        <input ref={this.inputRef} type="text" />
                        <button onClick={this.focusInput}>Focus Input</button>
                      </div>
                    );
                  }
                }

## Context API
### Creating and Using Context:


                import React, { createContext, useContext } from 'react';

                interface User {
                  name: string;
                }

                const UserContext = createContext<User | null>(null);

                const UserProvider: React.FC = ({ children }) => {
                  const user = { name: 'John Doe' };
                  return <UserContext.Provider value={user}>{children}</UserContext.Provider>;
                };

                const UserProfile: React.FC = () => {
                  const user = useContext(UserContext);
                  return <div>{user ? `Hello, ${user.name}` : 'Guest'}</div>;
                };

                export const App: React.FC = () => (
                  <UserProvider>
                    <UserProfile />
                  </UserProvider>

                );
This cheatsheet covers the basics of using TypeScript with React, including setting up the environment, defining components, using hooks, handling events, and utilizing refs and context. Adjust and expand upon these examples as needed for your specific application.






