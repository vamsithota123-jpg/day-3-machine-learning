JavaScript – Functions & Execution Context
1. Different ways to create functions in JavaScript

JavaScript functions can be created using function declarations, function expressions, arrow functions, IIFEs, and constructor functions. Each approach differs in syntax, hoisting behavior, and this binding. Choosing the right type depends on scope, readability, and use case.

2. Difference between function declaration and function expression

Function declarations are hoisted, meaning they can be called before they are defined in code. Function expressions are not hoisted and are available only after assignment. Declarations are ideal for reusable logic, while expressions provide more control.

3. Arrow function vs regular function

Arrow functions do not have their own this, arguments, or prototype and inherit this from the surrounding scope. Regular functions have their own this and can be used as constructors. Arrow functions are best for callbacks, while regular functions suit object methods.

4. What is execution context in JavaScript?

An execution context is the environment in which JavaScript code is evaluated and executed. It contains variable objects, the scope chain, and the value of this. Every function call creates a new execution context.

5. What is the call stack?

The call stack is a data structure that tracks function execution in JavaScript. When a function is called, it is pushed onto the stack and removed once execution completes. It follows a Last In, First Out (LIFO) order.

6. Phases of execution context creation

Execution context creation happens in two phases: creation and execution. In the creation phase, memory is allocated and variables are initialized. In the execution phase, code runs line by line and values are assigned.

7. What are first-class functions?

In JavaScript, functions are first-class citizens, meaning they can be assigned to variables, passed as arguments, and returned from other functions. This feature enables functional programming patterns. It increases flexibility and reusability of code.

8. What are higher-order functions?

Higher-order functions are functions that accept other functions as arguments or return functions as results. They enable abstraction and cleaner logic. Common examples are used heavily in array processing.

9. Built-in higher-order functions

JavaScript provides built-in higher-order functions such as map, filter, reduce, and forEach. These functions operate on arrays and accept callbacks. They help write concise and readable code.

🔹 React – JSX, Rendering & Keys
10. What is JSX and how does it work internally?

JSX is a syntax extension that allows writing HTML-like code in JavaScript. It improves readability and developer experience. Internally, JSX is transpiled into React.createElement calls by Babel.

11. What does JSX compile to?

JSX compiles into plain JavaScript function calls. Each JSX element becomes a React.createElement call with type, props, and children. This allows React to create a virtual DOM representation.

12. Can JSX have if-else directly inside return?

JSX does not allow traditional if-else statements directly inside return blocks. Instead, conditional rendering is achieved using ternary operators, logical operators, or conditional logic outside JSX. This keeps rendering predictable.

13. Why must React components return a single root element?

React components must return a single root element because JSX expressions compile to a single function call. Multiple root elements would break the structure. This rule ensures a consistent component tree.

14. How do React fragments help?

React fragments allow grouping multiple elements without adding extra nodes to the DOM. They help maintain clean HTML structure. Fragments improve performance and readability.

15. Difference between <> </> and <React.Fragment>

Both are used to group elements without adding extra DOM nodes. The shorthand <> </> cannot accept props or keys. <React.Fragment> allows keys, making it useful in lists.

16. What are keys in React and why are they important?

Keys are unique identifiers used by React to track elements in a list. They help React efficiently update and re-render components. Proper keys prevent unnecessary re-renders and UI bugs.

17. What happens if you use index as a key?

Using index as a key can cause incorrect component updates when list items change order. It may lead to state mismatches and performance issues. Index keys should be avoided for dynamic lists.

18. How do keys affect component re-mounting?

Keys help React identify whether a component should be updated or re-mounted. Changing a key forces React to unmount the old component and mount a new one. This resets component state.

19. Explain conditional rendering techniques

Conditional rendering in React can be done using if-else statements, ternary operators, logical &&, or switch cases. These techniques control what UI is rendered based on conditions. They help build dynamic interfaces.

20. What is short-circuit evaluation?

Short-circuit evaluation uses logical operators to conditionally render components. If the condition is false, the expression stops evaluating. It is commonly used for simple conditional UI rendering.

21. Pitfalls with ternary rendering

Ternary operators can reduce readability when nested or used with complex conditions. Overuse can make JSX hard to maintain. Complex logic should be moved outside JSX.

🔹 JWT, Authentication & Authorization
22. What is JWT?

JWT (JSON Web Token) is a compact, stateless token used for authentication and authorization. It consists of a header, payload, and signature. JWTs securely transmit user information between client and server.

23. How does JWT authentication work?

The user logs in and receives a JWT from the server. The client sends the token with each request. The server verifies the token to authenticate the user.

24. Advantages and disadvantages of JWT over sessions

JWTs are stateless, scalable, and suitable for distributed systems. However, they are harder to revoke and can be risky if stolen. Token size is larger compared to session IDs.

25. Where should JWTs be stored on the client?

JWTs can be stored in memory, localStorage, or cookies. HttpOnly cookies are the most secure option against XSS attacks. LocalStorage is vulnerable but commonly used.

26. Difference between access tokens and refresh tokens

Access tokens are short-lived and used to access protected APIs. Refresh tokens are long-lived and used to generate new access tokens. This improves security and user experience.

27. How do you handle JWT expiration and refresh?

Access tokens are set to expire quickly. When expired, the client uses a refresh token to obtain a new access token. If the refresh token expires, the user must re-authenticate.

28. What is Role-Based Access Control (RBAC)?

RBAC is an authorization strategy where access is granted based on user roles. Each role has specific permissions. It simplifies access management and improves security.

29. How do you implement authorization in an API?

Authorization is implemented by validating JWTs and checking user roles or permissions. Middleware is commonly used to protect routes. Access is granted or denied based on rules.