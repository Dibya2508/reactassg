# Task Management App

A simple task management application built with React, Next.js, and TypeScript.

## How to Run

1. Install dependencies:
   ```bash
   npm install
   ```

2. Run the development server:
   ```bash
   npm run dev
   ```

3. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Features

- Add new tasks
- Mark tasks as completed
- Delete tasks
- View progress (total/completed/remaining)

## Technologies Used

- React 18 with Hooks
- Next.js 15
- TypeScript
- Tailwind CSS
- Context API for state management

## Project Structure

```
src/
├── app/page.tsx              # Main page
├── components/
│   ├── AddTask.tsx          # Add task component
│   ├── TaskItem.tsx         # Individual task
│   └── TaskList.tsx         # Task list
├── context/TaskContext.tsx  # Context for global state
├── hooks/useTasks.ts        # Custom hook
└── types/task.ts            # TypeScript types
```

## React Concepts Implemented

- **React Hooks**: useState, useReducer, useContext, useCallback
- **Context API**: Global state management
- **Custom Hook**: useTasks for task logic
- **Server-Side Rendering**: Initial data loaded server-side

## Assignment Requirements

✅ Task management functionality  
✅ React Hooks implementation  
✅ Context API for global state  
✅ Custom hook for task management  
✅ Server-side rendering  
✅ TypeScript support  

## Components

1. **TaskProvider**: Context provider component
2. **TaskList**: Displays all tasks with progress
3. **AddTask**: Form to add new tasks
4. **TaskItem**: Individual task component

Built as part of React development assignment.
