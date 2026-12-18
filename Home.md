Welcome to the Complete-React-JS-Notes wiki!
# React.js Complete Notes — Basic to Advanced
**Simple English • Interview-ready • Quick revision • MERN Stack**

> **How to use these notes:** Read the short definition, understand the key points, run the code, and revise the recap. These notes cover React fundamentals, built-in APIs, common ecosystem tools, professional practices and projects.
>
> **Version note:** React and its ecosystem change. Stable React APIs are separated from framework-specific or experimental features. Check the official React documentation before using a newly released API in production.

## Table of Contents

1. React Fundamentals (Topics 1–24)
2. Core React Development (Topics 25–49)
3. React Hooks (Topics 50–70)
4. React Router (Topics 71–88)
5. API Integration (Topics 89–110)
6. State Management (Topics 111–126)
7. Advanced React Architecture (Topics 127–145)
8. Modern React (Topics 146–163)
9. Performance Optimization (Topics 164–180)
10. Testing and Debugging (Topics 181–195)
11. Professional React Development (Topics 196–215)
12. React Ecosystem (Topics 216–230)
13. Projects and Interview Preparation (Topics 231–245)

---

# PART 1 — REACT FUNDAMENTALS

## 1. What is React?
**Definition:** A JavaScript library for building user interfaces.

- Developed at Facebook, now Meta.
- Uses reusable components.
- Commonly used for interactive web applications.
- React is a library, not a programming language.

**Interview answer:** React is a JavaScript library used to build reusable and interactive user interfaces.

**Recap:** React = UI library + components + JavaScript.

## 2. History and Evolution
- Created by Jordan Walke at Facebook.
- Publicly released in 2013.
- React 16 introduced Fiber.
- React 16.8 introduced Hooks.
- React 18 introduced concurrent rendering capabilities and automatic batching.
- React 19 introduced Actions and other modern APIs.

**Interview answer:** React was publicly released by Facebook in 2013.

## 3. Why React? Features and Advantages
- Component-based architecture.
- Declarative UI.
- Reusable components.
- One-way data flow.
- Hooks for component logic.
- Large ecosystem and community.

**Limitations:** React alone does not provide routing, global state management or backend services.

**Interview answer:** React makes UI development reusable, structured and interactive.

## 4. JavaScript vs React vs Angular vs Vue
- JavaScript: programming language.
- React: UI library.
- Angular: application framework.
- Vue: progressive UI framework.

**Interview answer:** JavaScript is a language; React is a UI library built with JavaScript.

## 5. Library vs Framework
- Library: use selected functionality when needed.
- Framework: provides application structure and conventions.
- React is officially a library.
- Angular is a framework.

**Interview answer:** A library is called by your code; a framework often controls application flow.

## 6. SPA, MPA and Rendering
- SPA: one main document; content changes dynamically.
- MPA: navigation commonly loads separate documents.
- CSR: browser renders the UI.
- SSR: server generates HTML.
- SSG: pages are generated ahead of requests.

**Interview answer:** A SPA updates views without a full document reload for each route.

## 7. React Architecture
Main building blocks:
- Components: UI parts.
- Props: parent-to-child data.
- State: changing component data.
- Events: user interactions.
- React DOM: browser rendering integration.

**Interview answer:** React builds a UI tree from components, props and state.

## 8. DOM, Virtual DOM and Reconciliation
- DOM: browser's document object model.
- Virtual DOM: informal name for React's in-memory UI representation.
- Reconciliation: React determines what changed.
- Commit: React applies required host updates.

**Interview answer:** Reconciliation compares the new UI with the previous UI to determine updates.

**Important:** Virtual DOM does not guarantee every update is faster than direct DOM code.

## 9. React Fiber
- Fiber is React's internal reconciliation architecture.
- Introduced in React 16.
- Supports scheduling and prioritizing rendering work.
- Render work can be interrupted in concurrent rendering.
- Commit work applies changes.

**Interview answer:** Fiber is React's internal architecture for managing rendering work.

## 10. Prerequisites
Learn:
- HTML and semantic elements.
- CSS, Flexbox, Grid and responsive design.
- JavaScript functions, arrays and objects.
- ES6+: destructuring, spread, modules and arrow functions.
- Promises, async/await and Fetch.
- Git, browser DevTools and HTTP basics.

**Interview answer:** Strong JavaScript fundamentals make React easier to learn.

## 11. Node.js, npm and npx
- Node.js: runs JavaScript outside the browser.
- npm: installs and manages packages.
- npx: executes package commands.
- Dependencies: packages used by the project.
- Dev dependencies: tools mainly used during development.

Commands:
```bash
node -v
npm -v
npm install
npm install package-name
npm install -D package-name
npm uninstall package-name
```

## 12. Create a React Project with Vite
```bash
npm create vite@latest my-react-app
cd my-react-app
npm install
npm run dev
```
Choose React and JavaScript when prompted.

Other commands:
```bash
npm run build
npm run preview
```
- `dev`: starts development server.
- `build`: creates production files.
- `preview`: previews the build locally.

**Interview answer:** Vite is a frontend build tool used to develop and build React applications.

## 13. React Project Structure
```text
my-react-app/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   ├── pages/
│   ├── App.jsx
│   ├── App.css
│   └── main.jsx
├── index.html
├── package.json
└── vite.config.js
```
- `src`: application source code.
- `public`: static files.
- `main.jsx`: application entry point.
- `App.jsx`: root application component.

## 14. package.json, Lock File and node_modules
- `package.json`: scripts, metadata and dependency ranges.
- `package-lock.json`: exact resolved dependency tree.
- `node_modules`: installed packages.
- Commit package files; normally do not commit `node_modules`.

Commands:
```bash
npm install
npm ci
npm outdated
npm audit
```

**Interview answer:** The lock file helps install a consistent dependency tree.

## 15. JSX
**Definition:** JavaScript syntax extension for writing UI markup.

```jsx
function App() {
  return <h1>Hello React</h1>;
}
```
- JSX looks like HTML.
- JSX is transformed into JavaScript.
- Browsers do not execute JSX directly.
- JSX is optional, but commonly used.

**Interview answer:** JSX lets us write HTML-like markup inside JavaScript.

## 16. JSX Rules and Expressions
- Return one parent element or a Fragment.
- Use `className`, not `class`.
- Close all JSX tags.
- Component names start with capital letters.
- Use `{}` for JavaScript expressions.
- Use camelCase event props, such as `onClick`.

```jsx
const name = "Aryan";

function App() {
  return <h1>Hello {name}</h1>;
}
```

## 17. Components
**Definition:** Reusable pieces of a user interface.

Examples: Header, Navbar, ProductCard and Footer.

```jsx
function Header() {
  return <h1>My Website</h1>;
}

export default Header;
```

**Interview answer:** Components divide a UI into small reusable parts.

## 18. Functional Components
- A JavaScript function that returns React-renderable content.
- Modern React mainly uses function components.
- They can use Hooks.

```jsx
function Welcome({ name }) {
  return <h1>Welcome, {name}</h1>;
}
```

## 19. Class Components
- ES6 classes extending `React.Component`.
- Use `this.props` and `this.state`.
- Use lifecycle methods.
- Still supported, but function components are preferred for new code.

```jsx
import { Component } from "react";

class Welcome extends Component {
  render() {
    return <h1>Hello</h1>;
  }
}
```

## 20. Component Composition and Reuse
- Composition means combining smaller components.
- Reuse means using one component in multiple places.
- Pass different props for different content.
- Prefer simple components with clear responsibilities.

```jsx
function UserCard({ name }) {
  return <h2>{name}</h2>;
}

function App() {
  return (
    <>
      <UserCard name="Aryan" />
      <UserCard name="Rahul" />
    </>
  );
}
```

## 21. Fragments
**Definition:** Group elements without an extra DOM wrapper.

```jsx
function App() {
  return (
    <>
      <h1>Title</h1>
      <p>Description</p>
    </>
  );
}
```
Use `<Fragment key={id}>` when a keyed Fragment is needed in a list.

## 22. Import, Export and Modules
Named export:
```jsx
export function Header() {
  return <h1>Header</h1>;
}
```
Import:
```jsx
import { Header } from "./Header";
```
Default export:
```jsx
export default App;
```
Import:
```jsx
import App from "./App";
```
- Named exports: multiple per file.
- Default export: one per module.

## 23. Styling React Components
Common options:
- External CSS.
- Inline styles.
- CSS Modules.
- Sass/SCSS.
- CSS-in-JS.
- Utility CSS such as Tailwind.

```jsx
import "./App.css";

function App() {
  return <h1 className="title">Hello</h1>;
}
```

Inline style:
```jsx
<h1 style={{ color: "blue", fontSize: "24px" }}>Hello</h1>
```

## 24. CSS Modules and CSS-in-JS
CSS Module:
```css
/* Button.module.css */
.button {
  background: blue;
  color: white;
}
```
```jsx
import styles from "./Button.module.css";

<button className={styles.button}>Save</button>
```
CSS-in-JS defines styles through JavaScript libraries, such as Emotion or styled-components.

**Recap Part 1:** React, JSX, components, Vite, project structure, modules and styling.

---

# PART 2 — CORE REACT DEVELOPMENT

## 25. Props
**Definition:** Read-only data passed to a component.

```jsx
function Student(props) {
  return <h2>{props.name}</h2>;
}

<Student name="Aryan" />
```
Props help parent components share data with children.

**Interview answer:** Props pass data from parent components to child components.

## 26. Props Destructuring and Default Values
```jsx
function Student({ name, course = "Computer Science" }) {
  return <p>{name} - {course}</p>;
}
```
- Destructuring makes props easier to read.
- Default values apply when a prop is `undefined`.
- Props should not be mutated.

## 27. Children Prop
**Definition:** Content placed between component tags.

```jsx
function Card({ children }) {
  return <div className="card">{children}</div>;
}

<Card>
  <h2>React Notes</h2>
</Card>
```

## 28. Props vs State
| Props | State |
|---|---|
| Passed into component | Managed by component |
| Read-only to receiver | Updated using setter/reducer |
| Parent provides value | Component owns its state |

**Interview answer:** Props are received; state is managed by a component.

## 29. State Fundamentals
**Definition:** Data that changes over time and affects UI.

- State is private to its owning component unless shared.
- State updates request a render.
- Never mutate state directly.
- State should represent information needed by the UI.

## 30. useState
**Definition:** Hook for adding state to function components.

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <>
      <h1>{count}</h1>
      <button onClick={() => setCount(count + 1)}>Add</button>
    </>
  );
}
```
- `count`: current value.
- `setCount`: update function.
- `0`: initial value.

## 31. State Updates and Batching
- State setters schedule updates.
- React can batch multiple updates.
- State is a snapshot for the current render.
- A setter does not change the current variable immediately.

**Interview answer:** Batching groups updates to reduce unnecessary renders.

## 32. Functional State Updates
Use the previous state when the next value depends on it.

```jsx
setCount(previous => previous + 1);
```
This avoids relying on a potentially old render snapshot.

## 33. Event Handling
- Events respond to user actions.
- Use camelCase props such as `onClick`.
- Pass a function, not a function call.

```jsx
function App() {
  function handleClick() {
    alert("Clicked");
  }

  return <button onClick={handleClick}>Click</button>;
}
```

## 34. Synthetic Events
- React provides a consistent event interface.
- Event handlers receive an event object.
- Use `event.target` and `event.currentTarget` correctly.
- Modern React does not pool SyntheticEvent objects.

**Interview answer:** Synthetic Events provide a consistent event interface in React.

## 35. Conditional Rendering
Show UI based on a condition.

```jsx
{isLoggedIn ? <Dashboard /> : <Login />}
```
Common methods:
- `if` before return.
- Ternary operator.
- `&&` operator.
- Early return.

## 36. Lists and map()
Use `map()` to convert arrays into JSX elements.

```jsx
const names = ["Aryan", "Rahul"];

function App() {
  return names.map(name => <p key={name}>{name}</p>);
}
```

## 37. Keys
- Keys identify list items among siblings.
- Use stable, unique IDs.
- Avoid array indexes when list order can change.
- Do not generate random keys during rendering.

**Interview answer:** Keys help React identify list items between renders.

## 38. Rendering Arrays and Objects
- Arrays can be mapped to JSX.
- Objects are not rendered directly as children.
- Render object properties.
- Handle missing or null data safely.

```jsx
const user = { name: "Aryan", role: "Developer" };
<p>{user.name} - {user.role}</p>
```

## 39. Lifting State Up
**Definition:** Moving shared state to a common parent.

- Used when sibling components need the same data.
- Parent owns the state.
- Parent passes values and callbacks through props.

## 40. Sharing State Between Components
Options:
- Lift state to common parent.
- Context for broader shared values.
- External state libraries for larger needs.
- Keep state close to where it is used.

## 41. Controlled Components
**Definition:** Form values controlled by React state.

```jsx
const [name, setName] = useState("");

<input value={name} onChange={e => setName(e.target.value)} />
```

## 42. Uncontrolled Components
**Definition:** Form values managed by the DOM.

```jsx
const inputRef = useRef(null);

<input ref={inputRef} defaultValue="Aryan" />
```
Use refs or form submission APIs to read values.

## 43. Forms
- Use `<form>` for form structure.
- Handle submission with `onSubmit`.
- Call `event.preventDefault()` when handling client-side submission.
- Track values and errors.
- Provide labels for inputs.

```jsx
function Form() {
  function handleSubmit(event) {
    event.preventDefault();
    console.log("Submitted");
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="email" type="email" />
      <button type="submit">Submit</button>
    </form>
  );
}
```

## 44. Form Validation
- Required fields.
- Email format.
- Minimum and maximum length.
- Custom business rules.
- Show clear error messages.
- Validate on the server too.

**Important:** Client-side validation is not a security boundary.

## 45. Dynamic Forms
- Add or remove fields based on user actions.
- Store field values in state.
- Use stable keys.
- Validate each field.
- Libraries: React Hook Form and Formik.

## 46. Refs and DOM Access
**Definition:** Refs hold values without causing renders.

```jsx
const inputRef = useRef(null);

function focusInput() {
  inputRef.current?.focus();
}
```
Common uses:
- Focus an input.
- Play or pause media.
- Store timer IDs.
- Access DOM elements.

## 47. Component Lifecycle
Class lifecycle phases:
- Mounting: component enters the DOM.
- Updating: component re-renders.
- Unmounting: component is removed.
- Error handling: catch rendering errors.

Function components use Hooks to synchronize with external systems.

## 48. Error Handling Fundamentals
- Use `try/catch` for JavaScript errors in async code.
- Show loading, success and error UI.
- Error Boundaries catch descendant rendering errors.
- Log errors without exposing secrets.
- Handle API failures.

## 49. React Developer Tools
- Inspect component tree.
- View props and state.
- Profile rendering performance.
- Debug component behavior.
- Browser extension: React Developer Tools.

**Recap Part 2:** Props, state, events, lists, forms, refs and lifecycle.

---

# PART 3 — REACT HOOKS

## 50. Rules of Hooks
1. Call Hooks at the top level.
2. Call Hooks from React function components or custom Hooks.
3. Do not call Hooks inside conditions, loops or nested functions.
4. Keep Hook call order consistent.

## 51. useState
Adds local component state.

```jsx
const [value, setValue] = useState(initialValue);
```
Use for counters, forms, toggles and UI values.

## 52. useEffect
**Definition:** Synchronizes a component with external systems.

```jsx
useEffect(() => {
  document.title = "React App";
}, []);
```
- No dependency array: after every commit.
- Empty array: after initial mount, with development Strict Mode behavior considered.
- Dependencies: re-run when dependencies change.
- Return cleanup for subscriptions, timers and listeners.

**Important:** Do not use Effects for every calculation. Calculate derived values during render.

## 53. useContext
Reads a value from a Context.

```jsx
const theme = useContext(ThemeContext);
```
Useful for shared theme, locale or authenticated-user information.

## 54. useRef
Stores a mutable value between renders without triggering a render.

```jsx
const countRef = useRef(0);
```
Common use: DOM access and storing non-visual values.

## 55. useReducer
**Definition:** Manages state using a reducer function.

```jsx
function reducer(state, action) {
  switch (action.type) {
    case "increment":
      return { count: state.count + 1 };
    default:
      return state;
  }
}

const [state, dispatch] = useReducer(reducer, { count: 0 });
```
Useful for complex state transitions.

## 56. useMemo
Caches a calculated value between renders.

```jsx
const result = useMemo(() => calculate(items), [items]);
```
Use when measurement shows a costly calculation needs caching.

## 57. useCallback
Caches a function definition between renders.

```jsx
const handleClick = useCallback(() => {
  setCount(value => value + 1);
}, []);
```
Useful when function identity matters, such as memoized child props.

## 58. useLayoutEffect
Runs after DOM mutations and before browser paint.

- Useful for layout measurement.
- Can block painting.
- Prefer `useEffect` unless pre-paint work is required.

## 59. useInsertionEffect
Designed mainly for CSS-in-JS library authors to insert styles before layout effects.

Most application developers do not need it.

## 60. useImperativeHandle
Customizes the value exposed through a ref.

Useful when a parent needs a limited imperative API from a child.

## 61. useDebugValue
Adds a label for custom Hook values in React Developer Tools.

Mostly useful for custom Hook authors.

## 62. useId
Generates IDs for accessibility relationships.

```jsx
const id = useId();
<label htmlFor={id}>Email</label>
<input id={id} />
```
Do not use it to generate list keys.

## 63. useTransition
Marks state updates as non-urgent.

```jsx
const [isPending, startTransition] = useTransition();

startTransition(() => {
  setSearchQuery(value);
});
```
Useful for keeping urgent interactions responsive.

## 64. useDeferredValue
Defers updating a value to keep urgent UI responsive.

```jsx
const deferredQuery = useDeferredValue(query);
```
It does not debounce network requests.

## 65. useSyncExternalStore
Subscribes to an external store safely.

Useful for library integrations and external state systems.

## 66. useActionState
Manages the result and pending state of an Action.

```jsx
const [state, formAction, isPending] = useActionState(action, initialState);
```
Use in supported React form/action workflows.

## 67. useOptimistic
Shows an optimistic UI while an Action is in progress.

```jsx
const [optimisticItems, addOptimistic] =
  useOptimistic(items, reducer);
```
Useful for responsive interactions such as sending messages.

## 68. use
Reads supported resources such as Promises or Context in supported React render contexts.

- Has special usage rules.
- Can be used conditionally, unlike most Hooks.
- Promise usage commonly works with Suspense and error handling.

## 69. Custom Hooks
**Definition:** JavaScript functions that reuse Hook-based logic.

```jsx
function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);

  function toggle() {
    setValue(previous => !previous);
  }

  return [value, toggle];
}
```
Custom Hook names start with `use`.

## 70. Custom Hook Best Practices
- Start names with `use`.
- Reuse logic, not UI.
- Keep each Hook focused.
- Follow Rules of Hooks.
- Return a clear API.
- Do not share state automatically just because a Hook is reused.

**Recap Part 3:** Hooks add state, effects, context, refs, performance tools and reusable logic.

---

# PART 4 — REACT ROUTER

> React Router is a separate library, not part of React core. APIs can differ by router version and mode.

## 71. React Router
**Definition:** Library for navigation in React applications.

It maps URLs to UI.

## 72. Installation
```bash
npm install react-router
```
Some existing projects and tutorials use `react-router-dom`. Follow the documentation for your installed version and setup.

## 73. BrowserRouter and RouterProvider
- `BrowserRouter`: declarative browser router.
- `RouterProvider`: renders a router created by router APIs.
- Choose the setup that matches your routing mode.

## 74. Routes and Route
```jsx
<Routes>
  <Route path="/" element={<Home />} />
  <Route path="/about" element={<About />} />
</Routes>
```

## 75. Link and NavLink
- `Link`: client-side navigation.
- `NavLink`: navigation link with active-state support.

```jsx
<Link to="/about">About</Link>
```

## 76. useNavigate
Navigates programmatically.

```jsx
const navigate = useNavigate();
navigate("/dashboard");
```

## 77. useParams
Reads dynamic route parameters.

For `/users/:id`, read the `id` parameter.

## 78. useLocation
Reads the current location information, such as pathname and search string.

## 79. useSearchParams
Reads and updates URL query parameters.

Example: `?page=2`.

## 80. Nested Routes
Routes can be placed inside parent routes to create nested page layouts.

## 81. Dynamic Routing
Uses route parameters to show data based on URL values.

Example: `/products/101`.

## 82. Protected Routes
Restricts access based on authentication or authorization.

Always enforce access rules on the backend too.

## 83. Authentication-Based Navigation
- Check authentication state.
- Show appropriate routes.
- Redirect after login.
- Do not rely only on hidden frontend links for security.

## 84. Outlet
Renders the matching child route inside a parent route layout.

## 85. Layout Routes
Share common UI such as Navbar, Sidebar and Footer.

## 86. Error Routes and 404
- Show a not-found page for unmatched paths.
- Use router error handling for route errors.
- Provide a link back to a valid page.

## 87. Loaders and Actions
In supported data-router modes:
- Loader: obtains route data.
- Action: handles route mutations or submissions.

## 88. Route-Level Data Management
- Fetch data close to route definitions when appropriate.
- Handle pending and error states.
- Use route loaders or a data-fetching library.
- Avoid duplicate requests.

**Recap Part 4:** Routes connect URLs to pages; links navigate; params read URL values.

---

# PART 5 — API INTEGRATION AND BACKEND COMMUNICATION

## 89. What is an API?
**Definition:** A way for software systems to communicate.

A frontend can request data from a backend through an API.

## 90. REST API
REST is an architectural style for network-based services.

Common concepts:
- Resources.
- URLs.
- HTTP methods.
- Stateless requests.
- JSON responses.

## 91. HTTP Methods
| Method | Common purpose |
|---|---|
| GET | Read data |
| POST | Create or process |
| PUT | Replace resource |
| PATCH | Partially update |
| DELETE | Remove resource |

## 92. HTTP Status Codes
- 200: OK.
- 201: Created.
- 204: No Content.
- 400: Bad Request.
- 401: Unauthorized.
- 403: Forbidden.
- 404: Not Found.
- 500: Internal Server Error.

## 93. JSON
**Definition:** Lightweight format for exchanging data.

```json
{
  "name": "Aryan",
  "role": "Developer"
}
```
JavaScript can parse JSON into objects and stringify objects into JSON.

## 94. Fetch API
Built-in browser API for network requests.

```jsx
const response = await fetch("/api/users");

if (!response.ok) {
  throw new Error("Request failed");
}

const data = await response.json();
```

## 95. Axios
- Third-party HTTP client.
- Supports request and response interceptors.
- Automatically parses common JSON responses.
- Install with `npm install axios`.

## 96. GET Request
Retrieves data.

```jsx
const response = await fetch("/api/users");
const users = await response.json();
```

## 97. POST Request
Sends data to create or process a resource.

```jsx
await fetch("/api/users", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ name: "Aryan" })
});
```

## 98. PUT and PATCH
- PUT: commonly replaces a resource.
- PATCH: partially updates a resource.
- Exact behavior depends on API design.

## 99. DELETE Request
Requests deletion of a resource.

```jsx
await fetch("/api/users/10", { method: "DELETE" });
```

## 100. Async/Await
**Definition:** Cleaner syntax for working with Promises.

```javascript
async function getData() {
  const response = await fetch("/api/data");
  return response.json();
}
```

## 101. Promises and Error Handling
Promise states:
- Pending.
- Fulfilled.
- Rejected.

Use `try/catch` with async/await.

```javascript
try {
  const data = await getData();
} catch (error) {
  console.error(error);
}
```

## 102. Loading and Error States
Track:
- Loading.
- Success.
- Empty result.
- Error.

Show the correct UI for each state.

## 103. API Integration with useEffect
Use an Effect when synchronizing with an external API system.

Remember:
- Handle errors.
- Avoid stale updates.
- Consider cancellation with AbortController.
- Include correct dependencies.
- Consider a data-fetching library for complex cases.

## 104. Data Fetching Libraries
Examples:
- TanStack Query.
- SWR.
- RTK Query.

They help manage caching, loading, retries and server state.

## 105. TanStack Query
Common features:
- Queries for reading data.
- Mutations for changing data.
- Caching.
- Refetching.
- Query invalidation.

## 106. Caching and Invalidation
- Cache stores previously fetched data.
- Invalidation marks data stale.
- Refetching obtains fresh data.
- Configure cache behavior based on application needs.

## 107. Pagination and Infinite Scrolling
- Pagination loads a page at a time.
- Infinite scrolling loads more as the user moves down.
- Track page or cursor.
- Handle loading and duplicate requests.

## 108. File and Image Uploads
- Use file input.
- Read selected files from `event.target.files`.
- Send files using `FormData`.
- Validate type and size.
- Validate again on the server.

## 109. Environment Variables
Vite client-side variables use the `VITE_` prefix.

```env
VITE_API_URL=https://api.example.com
```
Access:
```javascript
import.meta.env.VITE_API_URL
```
Never put private secrets in frontend environment variables. They become available to client code.

## 110. CORS and Frontend/Backend Communication
- CORS is a browser security mechanism.
- Backend must allow the required origin.
- Configure methods and headers carefully.
- CORS is not authentication.
- Use HTTPS in production.

**Recap Part 5:** Understand HTTP, API requests, JSON, errors, loading and security.

---

# PART 6 — ADVANCED STATE MANAGEMENT

## 111. Prop Drilling
**Definition:** Passing props through many component levels.

Problem: intermediate components pass data they do not use.

Solutions: composition, Context or state libraries.

## 112. Context API
**Definition:** Shares values across a component tree.

Common uses:
- Theme.
- Language.
- Current user.
- App-level preferences.

## 113. Context Provider
A Provider supplies a context value to descendant components.

```jsx
<ThemeContext value="dark">
  <App />
</ThemeContext>
```
Provider syntax depends on React version and context setup; `.Provider` remains supported.

## 114. Context Consumer
A component reads context using `useContext` or the Consumer API.

## 115. useReducer with Context
- Reducer handles state transitions.
- Context shares state and dispatch.
- Useful for moderate shared state.
- Avoid putting unrelated state into one large context.

## 116. Redux Fundamentals
Redux is a predictable state management library.

Core ideas:
- Store.
- Actions.
- Reducers.
- Dispatch.
- Selectors.

## 117. Redux Toolkit
**Definition:** Recommended modern way to write Redux logic.

It reduces boilerplate and provides useful defaults.

## 118. Store, Actions and Reducers
- Store: holds application state.
- Action: describes what happened.
- Reducer: calculates next state.
- Dispatch: sends an action.

## 119. createSlice
Creates Redux reducer logic and action creators together.

## 120. useSelector and useDispatch
- `useSelector`: reads store data.
- `useDispatch`: sends actions.

## 121. Async Thunks
Redux Toolkit's `createAsyncThunk` handles common async request workflows.

## 122. RTK Query
Redux Toolkit data-fetching and caching solution.

## 123. Zustand
Small external state management library.

Common features:
- Simple stores.
- Hooks-based access.
- Less boilerplate.

## 124. State Management Architecture
- Keep local state local.
- Share state only when needed.
- Separate server state from UI state.
- Avoid unnecessary global state.

## 125. Local vs Global State
- Local: used by one component or small subtree.
- Global/shared: used across distant parts of an application.

## 126. Server State vs Client State
- Server state: data owned by backend.
- Client state: UI state owned by frontend.
- Server state needs fetching, caching and synchronization.
- Client state includes menus, tabs and local form UI.

**Recap Part 6:** Choose the simplest state solution that meets the application need.

---

# PART 7 — ADVANCED REACT ARCHITECTURE

## 127. React Rendering Process
- Component renders.
- React calculates UI changes.
- React reconciles the tree.
- React commits required changes.
- Browser paints the result.

## 128. Reconciliation Algorithm
- Compares previous and next element trees.
- Uses type, position and keys.
- Determines which component state can be preserved.
- Calculates required updates.

## 129. Render Phase and Commit Phase
- Render: calculate changes.
- Commit: apply changes.
- Render work may be interrupted.
- Commit work is applied synchronously.

## 130. Component Identity
React uses position, type and keys to determine component identity.

Changing a key can reset component state.

## 131. Preserving and Resetting State
- Same component identity can preserve state.
- Different component type can reset state.
- Changing a key intentionally resets state.

## 132. Strict Mode
- Development-only checks.
- Helps detect unsafe patterns.
- May re-run renders and Effects in development.
- Does not add these checks to production behavior.

## 133. React.memo
Memoizes a component's rendered result when props are unchanged according to its comparison.

```jsx
const User = memo(function User({ name }) {
  return <p>{name}</p>;
});
```

## 134. Memoization
**Definition:** Reusing a previous calculated result.

Tools:
- `useMemo`: caches values.
- `useCallback`: caches functions.
- `memo`: can skip component renders.

Use only when useful.

## 135. Lazy Loading
Loads code only when needed.

```jsx
const Dashboard = lazy(() => import("./Dashboard"));
```

## 136. Suspense
Displays fallback UI while supported child content is not ready.

```jsx
<Suspense fallback={<p>Loading...</p>}>
  <Dashboard />
</Suspense>
```

## 137. Error Boundaries
Catch rendering errors in descendant component trees.

- Commonly implemented with class components.
- Do not catch every event-handler or asynchronous error.
- Provide fallback UI.

## 138. Portals
Render children into a DOM node outside the parent DOM hierarchy.

Common uses: modals, tooltips and overlays.

## 139. Forwarding Refs
Allows a component to expose a ref to a child element or imperative handle.

Modern React supports ref as a prop for function components; `forwardRef` remains relevant for compatibility and existing code.

## 140. Higher-Order Components
**Definition:** Function that takes a component and returns an enhanced component.

Common in older React code and some libraries.

## 141. Render Props
A component receives a function prop that determines what to render.

## 142. Compound Components
Related components work together through shared context or composition.

Example: Tabs, TabList and TabPanel.

## 143. Controlled vs Uncontrolled Patterns
- Controlled: parent or React state controls value.
- Uncontrolled: DOM or child manages value.
- Choose based on required coordination and complexity.

## 144. Dependency Injection Patterns
Pass dependencies through props, context or provider systems rather than hard-coding them.

## 145. React Design Patterns
Useful patterns:
- Composition.
- Custom Hooks.
- Compound components.
- Context providers.
- Controlled components.
- State reducer pattern.

**Recap Part 7:** Understand how React renders, preserves state and structures complex components.

---

# PART 8 — MODERN REACT

## 146. Modern React APIs
Modern React includes APIs for:
- Actions.
- Forms.
- Optimistic updates.
- Suspense.
- Server rendering.
- Resource handling.

Check API stability and supported environment.

## 147. Actions and Form Actions
Actions are functions used to handle updates or submissions in supported React workflows.

They can work with pending states and results.

## 148. useActionState
Manages state returned by an Action and its pending status.

## 149. useOptimistic
Shows an expected result before the server confirms it.

Example: immediately displaying a message while sending it.

## 150. useFormStatus
Reads the status of a parent form submission in supported form workflows.

It is provided by `react-dom`.

## 151. Server Components
**Definition:** Components rendered on the server.

- Can access server-side resources.
- Reduce client JavaScript for server-only UI.
- Supported through compatible frameworks and tooling.
- Not the same as ordinary SSR.

## 152. Client Components
Components that use client-side interactivity, state and browser APIs.

In frameworks such as Next.js, client boundaries are explicitly declared.

## 153. Server and Client Boundaries
- Server components cannot use client-only Hooks.
- Client components can receive serializable data.
- Keep server-only secrets on the server.
- Framework rules define the boundary.

## 154. Server Functions
Functions that can be called from client interactions but execute on the server in supported setups.

They require security checks and input validation.

## 155. Server Actions
Framework-integrated server functions for mutations and form workflows.

Do not assume every React setup supports them automatically.

## 156. Streaming Rendering
Sends rendered page content in parts as it becomes ready.

Can improve perceived loading when implemented properly.

## 157. Suspense with Data Loading
Suspense can show fallback UI while supported resources are pending.

The data source or framework must integrate with Suspense.

## 158. Hydration
**Definition:** Attaching React behavior to server-rendered HTML.

It makes server-rendered markup interactive.

## 159. Selective Hydration
Allows parts of a server-rendered application to hydrate as needed, coordinated with Suspense.

## 160. React Compiler
A build-time tool that can automatically optimize React code.

It reduces the need for manual memoization in supported cases.

## 161. Compiler Configuration
Compiler behavior depends on project setup and supported tooling.

Follow official configuration guidance.

## 162. React Compiler Directives
Special directives can guide compiler behavior in supported setups.

Do not add directives without understanding the compiler configuration.

## 163. React Version Updates
When learning new releases:
- Read release notes.
- Check stable vs experimental status.
- Check framework support.
- Test before production use.
- Update dependencies carefully.

**Recap Part 8:** Modern React includes Actions, Server Components, Suspense, hydration and compiler optimizations.

---

# PART 9 — PERFORMANCE OPTIMIZATION

## 164. React Performance
Goal: make the application responsive and efficient.

Measure first, then optimize.

## 165. Re-rendering
A component can render again when:
- Its state changes.
- Its parent renders.
- Its consumed context changes.
- External subscriptions notify it.

## 166. Unnecessary Re-renders
Common causes:
- Unstable object or function props.
- State placed too high.
- Broad context updates.
- Expensive child rendering.

Solutions: better state placement, composition and measured memoization.

## 167. Profiling
Use React Developer Tools Profiler to inspect rendering work.

## 168. React Profiler
Measures rendering performance of a component tree.

Use it to find expensive updates.

## 169. Code Splitting
**Definition:** Splitting application JavaScript into smaller chunks.

Loads code when required.

## 170. Dynamic Imports
```javascript
const module = await import("./module.js");
```
Vite can create separate chunks from dynamic imports.

## 171. Lazy Loading Components
Use `lazy()` and `Suspense` to load components when needed.

## 172. Image Optimization
- Use suitable image formats.
- Resize images.
- Compress assets.
- Use responsive images.
- Lazy-load off-screen images.
- Provide width and height.

## 173. List Virtualization
Renders only visible list items.

Useful for very large lists.

Libraries include virtualization tools such as `react-window` and TanStack Virtual.

## 174. Debouncing
**Definition:** Runs after activity stops for a set delay.

Useful for search inputs.

## 175. Throttling
**Definition:** Limits how often a function runs.

Useful for scroll and resize handlers.

## 176. Web Vitals
Important user experience metrics:
- LCP: loading performance.
- INP: interaction responsiveness.
- CLS: visual stability.

## 177. Bundle Analysis
- Inspect JavaScript bundle size.
- Find large dependencies.
- Remove unused code.
- Split large routes.
- Use production builds.

## 178. Memory Leaks
Possible causes:
- Unremoved event listeners.
- Unmanaged timers.
- Unclosed subscriptions.
- Retained references.

## 179. Cleanup Functions
Effects can return cleanup functions.

```jsx
useEffect(() => {
  const id = setInterval(() => {
    console.log("Running");
  }, 1000);

  return () => clearInterval(id);
}, []);
```

## 180. Production Optimization
- Build for production.
- Compress assets.
- Cache static files.
- Use CDN where suitable.
- Monitor errors.
- Test real performance.

**Recap Part 9:** Measure, find bottlenecks and optimize only where needed.

---

# PART 10 — TESTING AND DEBUGGING

## 181. Testing Fundamentals
Testing checks whether software behaves as expected.

## 182. Unit Testing
Tests a small unit in isolation.

Example: testing a utility function.

## 183. Integration Testing
Tests how multiple parts work together.

Example: form plus validation plus submission.

## 184. End-to-End Testing
Tests complete user workflows in a browser.

Example: login, search and checkout.

## 185. Vitest
Modern test runner that integrates well with Vite.

## 186. Jest
JavaScript testing framework with a large ecosystem.

## 187. React Testing Library
Tests components through user-visible behavior.

Main idea: test how users interact, not implementation details.

## 188. Testing Components
Test:
- Rendered content.
- User interactions.
- Form behavior.
- Loading and error UI.
- Accessibility basics.

## 189. Testing Hooks
Use a suitable testing setup to verify Hook behavior through components or Hook testing utilities.

## 190. Mocking API Requests
Replace real network calls with controlled test responses.

Tools include Mock Service Worker (MSW).

## 191. Testing User Interactions
Use `user-event` to simulate realistic user actions.

## 192. Playwright
Browser automation tool for end-to-end testing.

## 193. Debugging Techniques
- Read console errors.
- Inspect Network tab.
- Use React DevTools.
- Add breakpoints.
- Check props and state.
- Reproduce the issue.

## 194. Common React Errors
Examples:
- Missing key.
- Invalid Hook call.
- Cannot read property of undefined.
- Controlled/uncontrolled input warning.
- Incorrect import/export.
- Hydration mismatch.

## 195. Error Handling and Logging
- Show useful fallback UI.
- Log technical details safely.
- Do not expose tokens or passwords.
- Monitor production errors.

**Recap Part 10:** Unit = small part; integration = connected parts; E2E = complete workflow.

---

# PART 11 — PROFESSIONAL REACT DEVELOPMENT

## 196. Professional Folder Structure
Example:
```text
src/
├── app/
├── components/
├── features/
├── hooks/
├── pages/
├── services/
├── utils/
├── assets/
└── styles/
```
Organize by feature or responsibility as the application grows.

## 197. Component Architecture
- Keep components focused.
- Separate UI and business logic when useful.
- Avoid giant components.
- Reuse shared components carefully.

## 198. Reusable UI Components
Examples:
- Button.
- Input.
- Modal.
- Card.
- Table.
- Dropdown.
- Loader.

Support clear props and accessible behavior.

## 199. Design Systems
A design system defines reusable UI rules:
- Colors.
- Typography.
- Spacing.
- Components.
- Interaction patterns.

## 200. TypeScript with React
TypeScript adds static types to JavaScript.

```tsx
type UserProps = {
  name: string;
  age: number;
};

function User({ name, age }: UserProps) {
  return <p>{name} - {age}</p>;
}
```

## 201. React with Tailwind CSS
Tailwind is a utility-first CSS framework.

```jsx
<button className="rounded bg-blue-600 px-4 py-2 text-white">
  Save
</button>
```

## 202. React with Bootstrap
Bootstrap provides CSS and UI patterns.

Install:
```bash
npm install bootstrap
```
Import its CSS in the application entry point.

## 203. React Hook Form
Library for managing forms with minimal re-rendering.

Useful for large forms and validation integration.

## 204. Zod Validation
Schema validation library.

Useful for validating form data and API input.

## 205. Authentication
Common flow:
1. User submits credentials.
2. Backend validates credentials.
3. Backend creates a session or token.
4. Frontend handles authenticated state.
5. Protected requests are authorized by backend.

## 206. JWT Integration
JWT means JSON Web Token.

- Often used for stateless authentication.
- Contains signed claims.
- Do not treat decoded data as trusted without verification.
- Protect token storage and transport.

## 207. Authorization and Roles
- Authentication: who are you?
- Authorization: what can you access?
- Backend must enforce permissions.
- Frontend role checks improve UI, not security by themselves.

## 208. Protected API Communication
- Use HTTPS.
- Send credentials safely.
- Validate authorization on server.
- Handle expired sessions.
- Avoid logging secrets.

## 209. Security and XSS Prevention
- Avoid unsafe HTML injection.
- Sanitize untrusted HTML when required.
- Validate inputs on server.
- Protect authentication credentials.
- Keep dependencies updated.
- Use secure headers and HTTPS.

## 210. Accessibility and ARIA
- Use semantic HTML.
- Label form controls.
- Support keyboard navigation.
- Provide visible focus.
- Use ARIA only when needed.
- Test with assistive technology.

## 211. SEO in React
- Meaningful titles and descriptions.
- Semantic headings.
- Descriptive links.
- Server-rendered or pre-rendered content where useful.
- Correct canonical and metadata setup.

## 212. Internationalization
Internationalization (i18n) prepares apps for multiple languages and regions.

Common concerns:
- Translation.
- Date formatting.
- Number formatting.
- Currency.
- Right-to-left layouts.

## 213. Error Monitoring
Tools can capture production errors and performance information.

Examples: Sentry and similar monitoring platforms.

Do not send secrets or unnecessary personal data.

## 214. Git and GitHub Workflows
Common commands:
```bash
git status
git add .
git commit -m "Add login page"
git push
git pull
git branch
git switch -c feature/login
```
Use branches and meaningful commits.

## 215. Deployment and CI/CD
- Build the application.
- Configure environment variables.
- Deploy static assets or server application.
- Run tests in CI.
- Monitor deployment.
- Roll back if required.

Common hosting options: Vercel, Netlify and cloud platforms.

**Recap Part 11:** Build accessible, secure, typed, maintainable and deployable applications.

---

# PART 12 — REACT ECOSYSTEM AND SPECIAL TOPICS

## 216. Next.js Fundamentals
Next.js is a React framework.

Features include:
- Routing.
- Server rendering.
- Static generation.
- Server Components.
- Data fetching.
- Backend route handlers.

## 217. React Router Framework Mode
React Router provides framework features in addition to routing.

It can support route modules, loaders, actions and server rendering depending on setup.

## 218. Server-Side Rendering
Server generates HTML and sends it to the browser.

Can improve initial content delivery and SEO when implemented correctly.

## 219. Static Site Generation
Pages are generated at build time.

Useful for content that does not need to be generated on every request.

## 220. Client-Side Rendering
Browser JavaScript renders the UI.

Common in Vite-based React applications.

## 221. Incremental Static Regeneration
A framework-specific technique for updating generated pages after build time.

Commonly associated with Next.js.

## 222. React Native
Framework for building native mobile apps using React concepts.

It does not render ordinary browser DOM elements.

## 223. Expo
Tooling and platform for building React Native applications.

Helps with development, testing and deployment workflows.

## 224. Micro-frontends
Architecture that splits a large frontend into independently developed parts.

Requires careful integration and deployment planning.

## 225. Web Components Integration
React can use custom elements.

Pay attention to property passing, events and interoperability.

## 226. PWA with React
Progressive Web Apps can provide:
- Installability.
- Offline support.
- Service workers.
- Web app manifest.

PWA features are browser and platform dependent.

## 227. Web Workers
Run JavaScript in background threads.

Useful for CPU-heavy work that should not block the main UI thread.

## 228. Real-Time Apps and WebSockets
WebSockets provide two-way communication between client and server.

Use cases:
- Chat.
- Live notifications.
- Collaborative tools.
- Live dashboards.

## 229. GraphQL with React
GraphQL is an API query language.

React apps can use clients such as Apollo Client or urql.

## 230. AI Integration in React
Common features:
- AI chat UI.
- Streaming responses.
- File upload.
- Prompt input.
- Conversation history.
- API integration.

Keep API keys and model credentials on the backend.

**Recap Part 12:** React is an ecosystem; frameworks and external tools add routing, rendering, mobile and data capabilities.

---

# PART 13 — PROJECTS AND INTERVIEW PREPARATION

## 231. Counter and Calculator
**Level:** Beginner

Concepts:
- useState.
- Events.
- Conditional rendering.
- Basic calculations.

Features:
- Increment.
- Decrement.
- Reset.
- Calculator operations.

## 232. Todo CRUD Application
**Level:** Beginner

Concepts:
- State.
- Lists and keys.
- Forms.
- CRUD.
- Local storage.

Features:
- Add task.
- Edit task.
- Delete task.
- Mark completed.

## 233. Weather Application
**Level:** Beginner–Intermediate

Concepts:
- API integration.
- Fetch or Axios.
- useEffect.
- Loading and error states.

Features:
- Search city.
- Show temperature.
- Show weather details.
- Handle invalid city.

## 234. Movie Search Application
**Level:** Intermediate

Concepts:
- API requests.
- Search.
- Debouncing.
- Pagination.
- Component reuse.

## 235. Expense Tracker
**Level:** Intermediate

Concepts:
- Forms.
- State management.
- Derived values.
- Charts.
- Local storage.

Features:
- Add income.
- Add expenses.
- Show balance.
- Filter transactions.

## 236. Authentication System
**Level:** Intermediate

Concepts:
- Login and registration.
- API integration.
- Authentication state.
- Protected routes.
- Form validation.

## 237. E-commerce Frontend
**Level:** Advanced

Concepts:
- Product listing.
- Search and filters.
- Cart.
- Context or Redux.
- API integration.
- Checkout workflow.

## 238. Admin Dashboard
**Level:** Advanced

Concepts:
- Routing.
- Charts.
- Tables.
- Filters.
- Role-based UI.
- Reusable layouts.

## 239. Chat Application
**Level:** Advanced

Concepts:
- WebSockets.
- Authentication.
- Real-time messages.
- Conversation state.
- Message history.

## 240. Full-Stack MERN Application
**Level:** Advanced

Stack:
- MongoDB.
- Express.js.
- React.
- Node.js.

Concepts:
- REST APIs.
- Authentication.
- CRUD.
- Database integration.
- Deployment.

## 241. React Machine-Coding Questions
Practise:
1. Counter.
2. Todo list.
3. Search filter.
4. Pagination.
5. Modal.
6. Tabs.
7. Accordion.
8. Dropdown.
9. Stopwatch.
10. Star rating.
11. Autocomplete.
12. Shopping cart.
13. Multi-step form.
14. Infinite scroll.
15. Data table sorting.

## 242. React Theory Interview Questions

**Q1. What is React?**  
A JavaScript library for building user interfaces.

**Q2. What is JSX?**  
JavaScript syntax extension for UI markup.

**Q3. What are components?**  
Reusable pieces of a user interface.

**Q4. What are props?**  
Read-only data passed to components.

**Q5. What is state?**  
Data that changes and updates UI.

**Q6. What is useState?**  
Hook for managing component state.

**Q7. What is useEffect?**  
Hook for synchronizing with external systems.

**Q8. What is Virtual DOM?**  
Informal name for React's in-memory UI representation.

**Q9. What is reconciliation?**  
Process of determining required UI changes.

**Q10. What are keys?**  
Stable identifiers for list elements.

**Q11. What is prop drilling?**  
Passing props through intermediate components.

**Q12. What is Context API?**  
A way to share values across components.

**Q13. What is useRef?**  
Hook for storing mutable values or DOM references.

**Q14. What is useMemo?**  
Hook for caching calculated values.

**Q15. What is useCallback?**  
Hook for caching function definitions.

**Q16. What is React.memo?**  
Memoizes a component based on its props.

**Q17. What is Redux?**  
A predictable state management library.

**Q18. What is React Router?**  
Library for routing React applications.

**Q19. What is lazy loading?**  
Loading code only when it is needed.

**Q20. What is Suspense?**  
UI fallback for supported pending content.

**Q21. What is an Error Boundary?**  
Component that catches descendant rendering errors.

**Q22. What is lifting state up?**  
Moving shared state to a common parent.

**Q23. What is controlled input?**  
Input value managed by React state.

**Q24. What is an uncontrolled input?**  
Input value managed by the DOM.

**Q25. What is hydration?**  
Attaching React behavior to server-rendered HTML.

## 243. React Coding Interview Questions
Practise writing code for:
- Counter with increment and decrement.
- Todo CRUD.
- Search and filter.
- API data fetching.
- Form validation.
- Parent-child communication.
- Custom Hook.
- Context-based theme.
- Pagination.
- Debounced search.
- Modal using Portal.
- Lazy-loaded route.
- Shopping cart.
- Infinite scrolling.
- Error and loading UI.

## 244. Debugging Interview Questions
Be ready to explain:
- Why is a component re-rendering?
- Why is a list key warning shown?
- Why is state not updating as expected?
- Why is an Effect running repeatedly?
- Why is an API request failing?
- Why is the page showing a blank screen?
- Why is a controlled input warning shown?
- Why is a component state resetting?
- Why is a route not opening?
- Why does a production build fail?

**Debugging method:**
1. Reproduce the problem.
2. Read the exact error.
3. Inspect the component.
4. Check props and state.
5. Check Network and Console.
6. Fix the root cause.
7. Test again.

## 245. Explaining Your React Project in Interviews

Use this structure:

1. Project name.
2. Problem it solves.
3. Main features.
4. Technology stack.
5. Component architecture.
6. State management.
7. API integration.
8. Authentication, if applicable.
9. Challenges faced.
10. How you solved them.
11. Testing.
12. Deployment.
13. Future improvements.

**Sample answer:**

"I developed a React application using reusable components and modern Hooks. I integrated REST APIs, handled application state, implemented responsive UI and tested the main user workflows. I also worked on deployment and debugging."

---

# FINAL REACT QUICK REVISION

## Important React Terms

| Term | Quick meaning |
|---|---|
| React | UI library |
| JSX | JavaScript UI syntax |
| Component | Reusable UI part |
| Props | Data passed to component |
| State | Changing component data |
| Hook | React function for features |
| useState | Local state |
| useEffect | External synchronization |
| useContext | Read shared context |
| useRef | Persistent mutable reference |
| useReducer | Reducer-based state |
| useMemo | Cache calculated value |
| useCallback | Cache function definition |
| Virtual DOM | In-memory UI representation |
| Reconciliation | Determine UI changes |
| Fiber | Internal React architecture |
| Key | List item identity |
| Fragment | Group without DOM wrapper |
| Portal | Render outside parent DOM node |
| Suspense | Fallback for pending content |
| Error Boundary | Catch descendant render errors |
| Lazy | Load component code when needed |
| Context | Share values through a tree |
| Redux | External state management |
| Router | URL-based navigation |
| Hydration | Attach behavior to HTML |
| SSR | Server-Side Rendering |
| CSR | Client-Side Rendering |
| SSG | Static Site Generation |

## React Learning Checklist

- [ ] Understand JavaScript fundamentals.
- [ ] Understand JSX.
- [ ] Create reusable components.
- [ ] Understand props and state.
- [ ] Practise all important Hooks.
- [ ] Understand events and forms.
- [ ] Render lists with stable keys.
- [ ] Build routes.
- [ ] Integrate REST APIs.
- [ ] Handle loading and errors.
- [ ] Understand Context and Redux Toolkit.
- [ ] Learn performance optimization.
- [ ] Write component tests.
- [ ] Use TypeScript.
- [ ] Build responsive interfaces.
- [ ] Implement authentication safely.
- [ ] Build and deploy projects.
- [ ] Practise interview questions.

## Recommended Learning Sequence

JavaScript → React Fundamentals → JSX → Components → Props → State → Hooks → Forms → Routing → APIs → State Management → Advanced React → Testing → TypeScript → Projects → Deployment.

## Official Documentation

- React Learn: https://react.dev/learn
- React API Reference: https://react.dev/reference/react
- React Blog: https://react.dev/blog
- React Router: https://reactrouter.com/
- Vite: https://vite.dev/
- MDN JavaScript: https://developer.mozilla.org/en-US/docs/Web/JavaScript
- TypeScript: https://www.typescriptlang.org/docs/

---

# DOCUMENT MAINTENANCE

**Document:** React.js Complete Notes  
**Purpose:** Long-term learning and quick revision  
**Last reviewed:** December 2026  
**Status:** Master study reference

When React releases new stable features:
1. Read the official release notes.
2. Identify new or changed APIs.
3. Check compatibility.
4. Add the topic to the correct section.
5. Update examples and version notes.

**Final rule:** Understand the concept, run the code, make mistakes, debug them and revise regularly.

**END OF REACT.JS COMPLETE NOTES**
