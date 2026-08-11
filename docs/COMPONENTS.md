# Components Documentation

This document provides a comprehensive guide to all React components in the Aine Forge Tester application. Each component is documented with its props, behavior, and usage examples.

## Table of Contents

1. [Counter](#counter)
2. [FeatureCard](#featurecard)
3. [Header](#header)
4. [LocationCard](#locationcard)
5. [Navbar](#navbar)
6. [QuoteCard](#quotecard)
7. [TimeCard](#timecard)
8. [TodoList](#todolist)
9. [WeatherCard](#weathercard)

---

## Counter

**File:** `src/components/Counter.tsx`

### Description

An interactive counter component that allows users to increment, decrement, and reset a numeric value. The component maintains internal state and provides three action buttons for user interaction.

### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `initialValue` | `number` | `0` | The starting value for the counter |
| `step` | `number` | `1` | The amount to increment/decrement by on each action |

### Behavior

- **Increment Button (+):** Increases the counter by the `step` value
- **Decrement Button (−):** Decreases the counter by the `step` value
- **Reset Button:** Returns the counter to the `initialValue`
- The current count is displayed prominently in the center
- All buttons have appropriate ARIA labels for accessibility

### Example Usage

```tsx
import Counter from './components/Counter'

// Default counter (starts at 0, increments by 1)
<Counter />

// Custom counter (starts at 10, increments by 5)
<Counter initialValue={10} step={5} />
```

### Testing

The component includes a test file (`Counter.test.tsx`) that verifies:
- Initial value rendering
- Increment functionality
- Decrement functionality
- Reset functionality

---

## FeatureCard

**File:** `src/components/FeatureCard.tsx`

### Description

A presentational card component that displays a feature with an icon, title, and description. Commonly used to showcase key features or capabilities of the application.

### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `title` | `string` | Yes | The title of the feature |
| `description` | `string` | Yes | A brief description of the feature |
| `icon` | `string` | Yes | An emoji or text icon to represent the feature |

### Behavior

- Displays the icon with an accessible `role="img"` attribute
- Shows the title as a heading (h3)
- Displays the description text below the title
- Purely presentational; no internal state or interactivity
- Responsive styling via `FeatureCard.css`

### Example Usage

```tsx
import FeatureCard from './components/FeatureCard'

<FeatureCard
  icon="⚡"
  title="Fast Development"
  description="Vite provides instant server start and lightning-fast HMR"
/>

<FeatureCard
  icon="🧪"
  title="Testing"
  description="Built-in testing with Vitest and React Testing Library"
/>
```

### Testing

The component includes a test file (`FeatureCard.test.tsx`) that verifies:
- Correct rendering of title, description, and icon
- Proper accessibility attributes

---

## Header

**File:** `src/components/Header.tsx`

### Description

A page header component that displays a main title and optional subtitle. Typically used at the top of pages to provide context and branding.

### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `title` | `string` | Yes | The main heading text |
| `subtitle` | `string` | No | Optional subtitle text displayed below the title |

### Behavior

- Renders as an HTML `<header>` element
- Title is displayed as an h1 heading
- Subtitle is only rendered if provided (conditional rendering)
- Provides semantic HTML structure
- Styled via `Header.css`

### Example Usage

```tsx
import Header from './components/Header'

// With title only
<Header title="Welcome to Aine Forge Tester" />

// With title and subtitle
<Header 
  title="Dashboard"
  subtitle="View your project statistics and metrics"
/>
```

### Testing

The component includes a test file (`Header.test.tsx`) that verifies:
- Title rendering
- Optional subtitle rendering
- Proper HTML structure

---

## LocationCard

**File:** `src/components/LocationCard.tsx`

### Description

A simple card component that displays location information including city and country. Typically used in dashboard or profile sections to show geographic data.

### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `city` | `string` | Yes | The name of the city |
| `country` | `string` | Yes | The name of the country |

### Behavior

- Displays a location emoji (📍) in the heading
- Shows city and country on separate lines
- Purely presentational with no interactivity
- Styled via `LocationCard.css`

### Example Usage

```tsx
import LocationCard from './components/LocationCard'

<LocationCard city="San Francisco" country="United States" />

<LocationCard city="London" country="United Kingdom" />
```

---

## Navbar

**File:** `src/components/Navbar.tsx`

### Description

A navigation bar component that provides links to different sections of the application. Uses React Router's `NavLink` for client-side navigation with active link highlighting.

### Props

None - This is a stateless component with no props.

### Behavior

- Displays a brand section with logo (🚀) and title "Aine Forge Tester"
- Provides three navigation links:
  - **Home** (🏠) - Links to `/`
  - **Dashboard** (📊) - Links to `/dashboard`
  - **Getting Started** (📚) - Links to `/getting-started`
- Active links are highlighted with the `active` class
- Uses React Router's `NavLink` component for automatic active state management
- Styled via `Navbar.css`

### Behavior Details

- The `NavLink` component automatically applies the `active` class when the current route matches the link's `to` prop
- This allows for visual distinction of the current page
- Requires React Router to be set up in the application

### Example Usage

```tsx
import Navbar from './components/Navbar'

// Typically used in the main App layout
<Navbar />
```

### Dependencies

- `react-router-dom` - Required for `NavLink` component

---

## QuoteCard

**File:** `src/components/QuoteCard.tsx`

### Description

A card component that displays an inspirational or informational quote with attribution to the author. Commonly used in dashboards or home pages.

### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `text` | `string` | Yes | The quote text |
| `author` | `string` | Yes | The author or source of the quote |

### Behavior

- Displays a quote emoji (💡) in the heading
- Shows the quote text in a `<blockquote>` element with quotation marks
- Displays the author with an em dash (—) prefix
- Purely presentational with no interactivity
- Styled via `QuoteCard.css`

### Example Usage

```tsx
import QuoteCard from './components/QuoteCard'

<QuoteCard
  text="The only way to do great work is to love what you do."
  author="Steve Jobs"
/>

<QuoteCard
  text="Innovation distinguishes between a leader and a follower."
  author="Steve Jobs"
/>
```

---

## TimeCard

**File:** `src/components/TimeCard.tsx`

### Description

A real-time clock component that displays the current time and date, updating every second. Uses React hooks to manage time state and intervals.

### Props

None - This is a stateless component with no props.

### Behavior

- Displays current time in 12-hour format with AM/PM
- Shows the full date including weekday, month, day, and year
- Updates automatically every second
- Uses `useEffect` to set up and clean up the interval
- Initializes time on component mount to avoid hydration mismatches
- Styled via `TimeCard.css`

### Time Format

- **Time:** `HH:MM:SS AM/PM` (e.g., "02:45:30 PM")
- **Date:** `Weekday, Month Day, Year` (e.g., "Monday, August 11, 2024")

### Example Usage

```tsx
import TimeCard from './components/TimeCard'

// Simply render the component - no props needed
<TimeCard />
```

### Implementation Details

- Uses `useState` to manage time and date strings
- Uses `useEffect` with cleanup to manage the interval
- Calls `updateTime()` immediately on mount to avoid blank display
- Sets up a 1-second interval for continuous updates
- Cleans up the interval on component unmount

### Testing

The component includes a test file (`TimeCard.test.tsx`) that verifies:
- Time and date rendering
- Interval setup and cleanup
- Proper formatting of time and date

---

## TodoList

**File:** `src/components/TodoList.tsx`

### Description

A fully functional to-do list component with add, toggle, and delete functionality. Manages a list of tasks with completion status tracking. This is a controlled component that requires parent state management.

### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `todos` | `Todo[]` | Yes | Array of todo items to display |
| `onAdd` | `(text: string) => void` | Yes | Callback when a new todo is added |
| `onToggle` | `(id: number) => void` | Yes | Callback when a todo's completion status is toggled |
| `onDelete` | `(id: number) => void` | Yes | Callback when a todo is deleted |

### Todo Item Interface

```typescript
interface Todo {
  id: number
  text: string
  completed: boolean
}
```

### Behavior

- **Add Task:** Users can type in the input field and click "Add" or press Enter
- **Toggle Completion:** Click the checkbox to mark a task as complete/incomplete
- **Delete Task:** Click the ✕ button to remove a task
- **Progress Display:** Shows "X of Y completed" at the top
- **Empty State:** Displays a message when no tasks exist
- **Input Validation:** Only adds non-empty tasks (trims whitespace)
- Completed tasks are visually distinguished with the `completed` class

### Example Usage

```tsx
import { useState } from 'react'
import TodoList from './components/TodoList'

function App() {
  const [todos, setTodos] = useState([
    { id: 1, text: 'Learn React', completed: false },
    { id: 2, text: 'Build a component', completed: true },
  ])

  const handleAdd = (text) => {
    const newTodo = {
      id: Math.max(...todos.map(t => t.id), 0) + 1,
      text,
      completed: false,
    }
    setTodos([...todos, newTodo])
  }

  const handleToggle = (id) => {
    setTodos(todos.map(t =>
      t.id === id ? { ...t, completed: !t.completed } : t
    ))
  }

  const handleDelete = (id) => {
    setTodos(todos.filter(t => t.id !== id))
  }

  return (
    <TodoList
      todos={todos}
      onAdd={handleAdd}
      onToggle={handleToggle}
      onDelete={handleDelete}
    />
  )
}
```

### Features

- **Keyboard Support:** Press Enter to add a task
- **Progress Tracking:** Real-time count of completed tasks
- **Accessibility:** Proper ARIA labels on buttons
- **Visual Feedback:** Completed tasks show strikethrough styling
- **Empty State:** Helpful message when no tasks exist

### Testing

The component includes a test file (`TodoList.test.tsx`) that verifies:
- Rendering of todo items
- Add functionality
- Toggle functionality
- Delete functionality
- Progress calculation

---

## WeatherCard

**File:** `src/components/WeatherCard.tsx`

### Description

A card component that displays current weather information including temperature, condition, and a weather icon. Typically used in dashboards or home pages.

### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `temp` | `number` | Yes | The temperature in Fahrenheit |
| `condition` | `string` | Yes | The weather condition (e.g., "Sunny", "Rainy") |
| `icon` | `string` | Yes | An emoji or text icon representing the weather |

### Behavior

- Displays a weather emoji (🌤️) in the heading
- Shows the weather icon prominently
- Displays temperature with Fahrenheit symbol (°F)
- Shows the weather condition description
- Purely presentational with no interactivity
- Styled via `WeatherCard.css`

### Example Usage

```tsx
import WeatherCard from './components/WeatherCard'

<WeatherCard
  temp={72}
  condition="Sunny"
  icon="☀️"
/>

<WeatherCard
  temp={55}
  condition="Rainy"
  icon="🌧️"
/>

<WeatherCard
  temp={45}
  condition="Cloudy"
  icon="☁️"
/>
```

---

## Component Organization

All components follow these conventions:

- **File Structure:** Each component has a `.tsx` file, a `.css` file for styling, and a `.test.tsx` file for tests
- **Exports:** All components are exported as default exports
- **Props Interface:** Props are defined using TypeScript interfaces
- **Accessibility:** Components include appropriate ARIA labels and semantic HTML
- **Styling:** CSS is imported and scoped to component classes

## Common Patterns

### Controlled Components

Components like `TodoList` are controlled components that rely on parent state management through callback props.

### Presentational Components

Components like `FeatureCard`, `LocationCard`, `QuoteCard`, and `WeatherCard` are purely presentational and don't manage state.

### Stateful Components

Components like `Counter`, `TimeCard`, and `TodoList` manage their own state using React hooks.

## Testing

All components have corresponding test files that verify:
- Correct rendering of props
- User interactions and callbacks
- Accessibility attributes
- Edge cases and error states

Run tests with:
```bash
npm run test
```

For coverage report:
```bash
npm run test:coverage
```
