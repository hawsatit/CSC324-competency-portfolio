# 4.2 Self-Learning

**Artifact:** Self-learned the basics of React and Vite with YouTube — <https://www.youtube.com/watch?v=x4rFhThSX04&t=7276s>

The search bar bug example is in `Navbar.tsx`.

## Context and purpose

- I have never made a website, so I didn't really know where to start. This video helped me install and learn to use React through Vite.

## Evidence of mastery

- **The technology and how it fits the project:** I was able to self-learn by watching YouTube and using AI to help me learn how to code in TypeScript. This allowed me to create the frontend for our website.
- **How useful it was:** I was able to see the website I created. See strengths and weaknesses below.
- **Sticking point:** The search bar, which gave me insight into how React state works and how to work around it (see the reflection below).

### Strengths of React

- Reusable components (e.g. `ResultCard`, `CenterCard`, and `BuildingCard`).
- React automatically updates the UI whenever the state changes, rather than me having to manually modify HTML elements.
- Custom hooks like `useApi` let us reuse the same data-fetching logic across multiple pages.
- Many existing libraries work with React (e.g. routing and the interactive map didn't need to be built from scratch).
- We were able to test individual components.

### Weaknesses

- Hooks such as `useEffect` were difficult to understand at first, especially determining which dependencies to include and how to prevent unnecessary or repeated executions.
- Since this was my first time working with React, it took time to understand JSX, how props and state work, and how components behave when their state changes.

## My contribution

I used the YouTube video to guide me through the frontend setup.

## Reflection

I think self-learning is something that I really enjoy doing because of the ease of YouTube. In the past, I've always used YouTube to learn about music equipment and live sound engineering. I've also used tools like Udemy and Udacity to learn about coding and computer network engineering. I thought using this tutorial was kind of hard because of the pace they were going, and my lack of experience with HTML and CSS. I think by also using AI, I was able to have a helper that can guide me through this process.

When I was implementing the navbar, I wanted the search bar to also be in the navbar. Because I already had a `SearchBar` component, I wanted to just reuse it. This taught me that `useState` only takes in the initial value when the component is first created. I thought that whenever the prop changed, the component's state would also change, but that was not the case. This was an issue because whenever the user went back to a previous search, the search bar still displayed the most recent query even though the URL had changed. I resolved this by using the `key` attribute, which tells React to recreate the `SearchBar` component whenever the search query changes. Through this experience, I gained a better understanding of how React components communicate with one another, how React keeps track of each component's state, and when it is necessary to reset a component's state.
