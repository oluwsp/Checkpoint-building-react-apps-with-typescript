<!-- @format -->

# Checkpoint-building-react-apps-with-typescript

## Overview

This checkpoint demonstrates the conversion of React components from JavaScript to TypeScript, emphasizing type safety, prop typing, and state management in React applications.

## What We've Done

### ✅ Converted JavaScript Components to TypeScript

#### 1. **Greeting Component** (`Greeting.tsx`)

- **Type**: Functional Component
- **Props**: Typed with `GreetingProps` interface
  - `name: string` - Required prop for the greeting message
- **Features**:
  - Uses React's `FC` (FunctionComponent) type for proper typing
  - Full type safety for props
  - IDE autocomplete support

#### 2. **Counter Component** (`Counter.tsx`)

- **Type**: Class Component
- **Props**: Defined with `CounterProps` interface
- **State**: Defined with `CounterState` interface
  - `count: number` - Tracks the counter value
- **Features**:
  - Arrow function method binding for `increment()`
  - Full type safety for state updates via `this.setState()`
  - Typed `render()` method with `JSX.Element` return type

