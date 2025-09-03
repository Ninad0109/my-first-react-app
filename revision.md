# React Basics - App.jsx Explanation

## Component Definition
```jsx
const App = () => {
```
- **Arrow Function Component**: Modern way to create React components
- Components are JavaScript functions that return JSX (HTML-like syntax)

## Variables and Data
```jsx
const name = "Ninad"
const x = 20
const y = 30
const names = ["Ninad", "Young-woo", "Gun-woo", "Gwan-sik", "Vincenzo"]
let loggedin = true
```
- **Variables**: Store data that can be used in JSX
- **Arrays**: Can hold multiple values (like the names array)
- **Boolean**: Used for conditional rendering (loggedin)

## Inline Styles
```jsx
const styles = {
  color: 'green',
  fontSize: '20px',
}
```
- **CSS-in-JS**: Styles defined as JavaScript objects
- Property names use camelCase (fontSize instead of font-size)

## JSX Return
```jsx
return (
  <div>
    {/* JSX content goes here */}
  </div>
)
```
- **JSX**: JavaScript XML - lets you write HTML-like code in JavaScript
- Must return a single parent element (the outer `<div>`)

## Dynamic Content with Curly Braces
```jsx
<p>Hello {name}</p>
<p>the sum of {x} and {y} is {x+y}</p>
```
- **{} Syntax**: Embed JavaScript expressions inside JSX
- Can display variables, perform calculations, call functions

## CSS Classes
```jsx
<div className='text-5xl'>App</div>
```
- **className**: JSX uses `className` instead of HTML's `class`
- `text-5xl` is a Tailwind CSS utility class for large text

## Inline Styles in JSX
```jsx
<p style={styles}>Hello {name}</p>
```
- **style prop**: Takes a JavaScript object, not a string
- Uses the styles object defined earlier

## Array Mapping (Lists)
```jsx
{names.map((name, index) => (
  <li key={index}>{name}</li>
))}
```
- **map()**: Transforms array into JSX elements
- **key prop**: Required for list items (helps React track changes)
- Each item gets rendered as an `<li>` element

## Conditional Rendering
```jsx
{loggedin ? <h1>Hello {name}</h1> : <h1>Hello Guest</h1>}
```
- **Ternary Operator**: `condition ? true_result : false_result`
- Shows different content based on the `loggedin` variable
- If true: shows personalized greeting, if false: shows generic greeting

## Component Export
```jsx
export default App
```
- **Export**: Makes the component available for import in other files
- `default` means this is the main export from this file