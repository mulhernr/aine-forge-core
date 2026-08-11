# Components Documentation

This document provides a comprehensive overview of all React components in the `src/components/` directory.

## Table of Contents

- [Counter](#counter)
- [FeatureCard](#featurecard)
- [Header](#header)
- [LocationCard](#locationcard)
- [Navbar](#navbar)
- [QuoteCard](#quotecard)
- [TimeCard](#timecard)
- [TodoList](#todolist)
- [WeatherCard](#weathercard)

---

## Counter

**File:** `src/components/Counter.tsx`

### Description

A stateful counter component that allows users to increment, decrement, and reset a numeric value. Useful for demonstrating React state management and event handling.

### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `initialValue` | `number` | `0` | The starting value for the counter |
| `step` | `number` | `1` | The amount to increment or decrement by |

### Features

- **Increment Button:** Increases the count by the specified step value
- **Decrement Button:** Decreases the count by the specified step value
- **Reset Button:** Resets the counter to its initial value
- **Accessibility:** Includes `aria-label` attributes for screen readers

### Example Usage

```tsx
import Counter from './components/Counter'

function App() {
  return (
    <div>
      <Counter initialValue={10} step={5} />
    </div>
  )
}
```

### Styling

Styles are defined in `Counter.css` with classes:
- `.counter` - Main container
- `.counter-display` - Display area for the current value
- `.counter-value` - The numeric value display
- `.counter-controls` - Button container
- `.counter-button` - Individual button styling
- `.decrement`, `.reset`, `.increment` - Button-specific styling

---

## FeatureCard

**File:** `src/components/FeatureCard.tsx`

### Description

A presentational card component that displays a feature with an icon, title, and description. Commonly used to showcase project features or capabilities.

### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `title` | `string` | Yes | The title of the feature |
| `description` | `string` | Yes | A brief description of the feature |
| `icon` | `string` | Yes | An emoji or text icon to represent the feature |

### Features

- **Icon Display:** Shows an emoji or text icon with proper accessibility attributes
- **Semantic HTML:** Uses proper heading hierarchy with `<h3>`
- **Accessibility:** Includes `role="img"` and `aria-label` for icon accessibility

### Example Usage

```tsx
import FeatureCard from './components/FeatureCard'

function App() {
  return (
    <FeatureCard
      icon="⚛️"
      title="React"
      description="A JavaScript library for building user interfaces"
    />
  )
}
```

### Styling

Styles are defined in `FeatureCard.css` with classes:
- `.feature-card` - Main card container
- `.feature-icon` - Icon display area
- `.feature-title` - Title styling
- `.feature-description` - Description text styling

---

## Header

**File:** `src/components/Header.tsx`

### Description

A page header component that displays a main title and optional subtitle. Typically used at the top of pages to provide context and branding.

### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `title` | `string` | Yes | The main heading text |
| `subtitle` | `string` | No | Optional subtitle text |

### Features

- **Semantic HTML:** Uses `<header>` and `<h1>` elements
- **Optional Subtitle:** Conditionally renders subtitle if provided
- **Flexible Layout:** Centered content with proper spacing

### Example Usage

```tsx
import Header from './components/Header'

function App() {
  return (
    <Header
      title="Welcome to Aine Forge"
      subtitle="A modern React testing application"
    />
  )
}
```

### Styling

Styles are defined in `Header.css` with classes:
- `.header` - Main header container
- `.header-content` - Content wrapper
- `.header-title` - Main title styling
- `.header-subtitle` - Subtitle styling

---

## LocationCard

**File:** `src/components/LocationCard.tsx`

### Description

A card component that displays location information including city and country. Useful for showing geographic data or user location details.

### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `city` | `string` | Yes | The name of the city |
| `country` | `string` | Yes | The name of the country |

### Features

- **Location Icon:** Displays a 📍 emoji indicator
- **Semantic Structure:** Uses heading and paragraph elements
- **Simple and Focused:** Minimal component with clear purpose

### Example Usage

```tsx
import LocationCard from './components/LocationCard'

function App() {
  return (
    <LocationCard
      city="San Francisco"
      country="United States"
    />
  )
}
```

### Styling

Styles are defined in `LocationCard.css` with classes:
- `.location-card` - Main card container
- `.location-city` - City name styling
- `.location-country` - Country name styling

---

## Navbar

**File:** `src/components/Navbar.tsx`

### Description

A navigation bar component that provides links to different sections of the application. Uses React Router for client-side navigation with active link highlighting.

### Props

None - This is a stateless component with hardcoded navigation links.

### Features

- **React Router Integration:** Uses `NavLink` for client-side routing
- **Active Link Highlighting:** Automatically highlights the current page link
- **Branding:** Displays a logo (🚀) and application title
- **Navigation Links:**
  - 🏠 Home (`/`)
  - 📊 Dashboard (`/dashboard`)
  - 📚 Getting Started (`/getting-started`)

### Example Usage

```tsx
import Navbar from './components/Navbar'

function App() {
  return (
    <div>
      <Navbar />
      {/* Page content */}
    </div>
  )
}
```

### Styling

Styles are defined in `Navbar.css` with classes:
- `.navbar` - Main navigation container
- `.navbar-content` - Content wrapper
- `.navbar-brand` - Branding section
- `.navbar-logo` - Logo styling
- `.navbar-title` - Application title styling
- `.navbar-links` - Links container
- `.nav-link` - Individual link styling
- `.nav-link.active` - Active link highlighting

### Dependencies

- `react-router-dom` - For `NavLink` component and routing

---

## QuoteCard

**File:** `src/components/QuoteCard.tsx`

### Description

A card component that displays an inspirational or informational quote with attribution to the author. Useful for displaying daily quotes or testimonials.

### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `text` | `string` | Yes | The quote text |
| `author` | `string` | Yes | The author or source of the quote |

### Features

- **Quote Icon:** Displays a 💡 emoji indicator
- **Semantic HTML:** Uses `<blockquote>` for proper quote semantics
- **Author Attribution:** Displays author with em-dash formatting

### Example Usage

```tsx
import QuoteCard from './components/QuoteCard'

function App() {
  return (
    <QuoteCard
      text="The only way to do great work is to love what you do."
      author="Steve Jobs"
    />
  )
}
```

### Styling

Styles are defined in `QuoteCard.css` with classes:
- `.quote-card` - Main card container
- `.quote-text` - Quote text styling
- `.quote-author` - Author attribution styling

---

## TimeCard

**File:** `src/components/TimeCard.tsx`

### Description

A component that displays the current time and date, updating every second. Demonstrates React hooks (`useState`, `useEffect`) and real-time data updates.

### Props

None - This component manages its own state and does not accept props.

### Features

- **Real-time Updates:** Updates every second using `setInterval`
- **Formatted Display:** Shows time in 12-hour format with AM/PM
- **Date Display:** Shows full date with weekday, month, and year
- **Cleanup:** Properly clears interval on component unmount
- **Localization:** Uses `en-US` locale for formatting

### Example Usage

```tsx
import TimeCard from './components/TimeCard'

function App() {
  return (
    <div>
      <TimeCard />
    </div>
  )
}
```

### Styling

Styles are defined in `TimeCard.css` with classes:
- `.time-card` - Main card container
- `.time-display` - Time display styling
- `.date-display` - Date display styling

### Performance Considerations

- The component sets up an interval on mount and clears it on unmount
- Initial render shows an empty string until the first update (after component mounts)
- Consider this when testing or using in server-side rendering scenarios

---

## TodoList

**File:** `src/components/TodoList.tsx`

### Description

A comprehensive todo list component that allows users to add, toggle, and delete tasks. Demonstrates complex state management and event handling patterns.

### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `todos` | `Todo[]` | Yes | Array of todo items |
| `onAdd` | `(text: string) => void` | Yes | Callback when a new todo is added |
| `onToggle` | `(id: number) => void` | Yes | Callback when a todo is toggled |
| `onDelete` | `(id: number) => void` | Yes | Callback when a todo is deleted |

### Todo Interface

```tsx
interface Todo {
  id: number
  text: string
  completed: boolean
}
```

### Features

- **Add Tasks:** Input field with Add button and Enter key support
- **Toggle Completion:** Checkbox to mark tasks as complete/incomplete
- **Delete Tasks:** Delete button (✕) to remove tasks
- **Progress Tracking:** Displays count of completed vs total tasks
- **Empty State:** Shows message when no tasks exist
- **Keyboard Support:** Enter key triggers add action

### Example Usage

```tsx
import TodoList from './components/TodoList'
import { useState } from 'react'

function App() {
  const [todos, setTodos] = useState([])

  const handleAdd = (text) => {
    setTodos([...todos, { id: Date.now(), text, completed: false }])
  }

  const handleToggle = (id) => {
    setTodos(todos.map(t => t.id === id ? { ...t, completed: !t.completed } : t))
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

### Styling

Styles are defined in `TodoList.css` with classes:
- `.todo-list` - Main container
- `.todo-progress` - Progress text styling
- `.todo-input-wrapper` - Input and button container
- `.todo-input` - Input field styling
- `.todo-add-btn` - Add button styling
- `.todo-items` - List container
- `.todo-item` - Individual item styling
- `.todo-item.completed` - Completed item styling
- `.todo-checkbox` - Checkbox styling
- `.todo-text` - Task text styling
- `.todo-delete-btn` - Delete button styling
- `.todo-empty` - Empty state message styling

---

## WeatherCard

**File:** `src/components/WeatherCard.tsx`

### Description

A card component that displays weather information including temperature, condition, and a weather icon. Useful for showing current weather or weather forecasts.

### Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `temp` | `number` | Yes | Temperature in Fahrenheit |
| `condition` | `string` | Yes | Weather condition description (e.g., "Sunny", "Rainy") |
| `icon` | `string` | Yes | An emoji or text icon representing the weather |

### Features

- **Weather Icon:** Displays an emoji or text icon
- **Temperature Display:** Shows temperature in Fahrenheit
- **Condition Text:** Displays weather condition description
- **Weather Indicator:** Displays a 🌤️ emoji indicator

### Example Usage

```tsx
import WeatherCard from './components/WeatherCard'

function App() {
  return (
    <WeatherCard
      temp={72}
      condition="Partly Cloudy"
      icon="⛅"
    />
  )
}
```

### Styling

Styles are defined in `WeatherCard.css` with classes:
- `.weather-card` - Main card container
- `.weather-icon` - Icon display area
- `.weather-temp` - Temperature styling
- `.weather-condition` - Condition text styling

---

## Testing

Each component has a corresponding test file (e.g., `Counter.test.tsx`) in the `src/components/` directory. To run tests:

```bash
npm run test
```

For continuous testing during development:

```bash
npm run test:watch
```

---

## Styling

All components use CSS modules or standard CSS files located alongside their TypeScript files. The naming convention follows:
- Component file: `ComponentName.tsx`
- Styles file: `ComponentName.css`
- Test file: `ComponentName.test.tsx`

---

## Accessibility

Components follow accessibility best practices:
- Semantic HTML elements (`<header>`, `<nav>`, `<blockquote>`, etc.)
- ARIA labels for interactive elements and icons
- Proper heading hierarchy
- Keyboard support where applicable (e.g., Enter key in TodoList)

---

## Contributing

When adding new components:

1. Create a new `.tsx` file in `src/components/`
2. Create a corresponding `.css` file for styling
3. Create a corresponding `.test.tsx` file for tests
4. Export the component as default
5. Update this documentation with the new component details
