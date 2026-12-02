# 1.1 Medium-Scale Abstraction

**Artifacts:** [`useApi.ts`](https://github.com/grinnell-csc324-fall-2026/recycling/blob/main/recycle-api/grinncycleFrontEnd/src/api/useApi.ts), `PlaceCard.tsx`

## Context and purpose

- React hook for loading data and keeping track of whether the request is still running, succeeded, or failed.
- Takes in `load`, which is a function (e.g., in `ResultsPage`, it uses `searchItems(query)`).
- Takes in `key`, which is a value identifying what's being loaded (e.g., the search query when using `searchItems`).
- Every time the key changes, the load runs again.
- I had the idea to generalize/create an abstraction with place cards and had AI help me implement it.

## Evidence of mastery

**What functionality does the code abstract away?**

- Combines the common steps of loading data and tracking its state.
- It hides the details of making an asynchronous request and tracking its state (data, error, and loading).
- Takes in `load` and `key`, giving components a consistent way to work with different requests.

**How does it mechanically achieve abstraction?**

- `useApi` is a custom React hook, which packages reusable stateful behavior.
- `PlaceCard`: rather than creating separate components to display each type of location (a building on campus vs. a recycling location), I generalized them into a single type called `Place`.

**What purpose does this abstraction serve in the larger program?**

- It allowed me to do API calls to the back end with a single command.
- It allowed me to create a reusable `PlaceCard` component that takes in a `Place` and displays the relevant information, regardless of whether it is a recycling center or a campus building.

## My contribution

This was part of the front end.

## Reflection

This was mostly vibe coded with Claude because I wasn't familiar with how to do API calls and how to make this abstract. At first it was pretty hard to understand `useState` and `useEffect`, and how they are used to manage state and respond to changes in dependencies. I learned that React can automatically update components when state changes, rather than having to manually update the UI. I now have a better understanding of how common functionality can be abstracted into reusable components and hooks. The `useApi` hook showed how different parts of an application can share the same logic for loading data and handling errors without repeating code. This helped me understand the importance of abstraction in making code more organized, maintainable, and easier to reuse.

Place cards were another abstraction that can be useful when developing reusable components in React. Rather than creating separate components for different types of recycling locations, I was able to generalize them into a single component that could handle both types of locations. This reduced repetitive code and kept consistency in how recycling locations are displayed throughout the website. This experience also taught me to consider how I can design components that can be reused for multiple purposes rather than creating a new component for every feature I want to implement.
