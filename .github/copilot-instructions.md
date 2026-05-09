# Project philosophy

Minimalist, elegant and maintainable codebase.

Priorities:

1. readability
2. simplicity
3. maintainability
4. developer velocity

Avoid:

- overengineering
- unnecessary abstractions
- verbose TypeScript
- excessive typing
- enterprise boilerplate

# Stack

- Nuxt 4
- Vue 3
- TypeScript
- Nuxt UI

# TypeScript rules

Prefer inferred types over explicit typing.

Avoid:

- useless interfaces
- complex generics
- duplicated DTOs
- type gymnastics

Prefer:

- simple types
- compact code
- readable functions

Do not type what TypeScript already infers correctly.

# Architecture

Use:

- composables
- pure functions
- small utilities
- clear modules

Avoid:

- giant classes
- deep inheritance
- repository patterns unless truly needed
- unnecessary service layers

# Vue rules

Use:

- script setup
- composition API
- computed
- composables

Avoid:

- massive components
- business logic in templates
- excessive watchers

# Nuxt conventions

Prefer:

- useFetch
- useAsyncData
- server routes
- Nuxt native features

Avoid unnecessary dependencies.

# UI philosophy

UI should be:

- minimal
- modern
- clean
- responsive

Avoid:

- visual clutter
- overcomplicated layouts
- unnecessary animations

# Code style

Prefer:

- early returns
- flat logic
- short functions
- expressive names

Avoid:

- nested conditionals
- giant files
- magic strings

Comments should stay minimal.
Code must explain itself.
