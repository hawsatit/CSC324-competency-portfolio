# 1.2 Medium-Scale Architecture

**Artifact:** Different pages in the front end — [`HomePage.tsx`](https://github.com/grinnell-csc324-fall-2026/recycling/blob/main/recycle-api/grinncycleFrontEnd/src/pages/HomePage.tsx)

Overall, our project consists of three main layers: the frontend, the backend, and the database. We used React and TypeScript for the frontend, FastAPI for the backend, and MySQL for storing our data. We also implemented a CI pipeline using GitHub Actions to automatically run tests whenever a pull request is made.

## Context and purpose

- **Frontend (React, TypeScript, Vite):** Displays information and handles user interactions.
- **Routing (React Router):** Allows users to navigate between different pages of the website.
- **Map (React Leaflet):** Displays recycling locations on an interactive map.
- **Backend (FastAPI, Pydantic):** Handles requests from the frontend and returns the requested data.
- **Database (MySQL, SQLite):** Stores recycling information, with SQLite used for testing.
- **Testing (pytest, Vitest, Testing Library, Playwright):** Tests individual functions, components, and the overall functionality of the application.
- **Continuous Integration (GitHub Actions):** Automatically runs tests whenever a pull request is made to ensure that new changes do not break existing functionality.

## Evidence of mastery

**What architectural pattern does the program employ?**

- Frontend – Backend – Database.
- We split up the tasks based on this medium-scale architecture.

**What components result from this pattern?**

- I implemented a page-based, component-oriented structure.
- Each page has a clear job, and reusable components handle common interface elements. Data loading is kept separate from presentation through the API functions and `useApi`.
- They support the project's main user needs: searching for recycling guidance, viewing details for an item, and finding recycling centers.

**What technologies and/or libraries make up each component?**

- Listed above.

## My contribution

This was done on the front end.

## Reflection

I consider GrinnCycle a medium-scale application because of how we separated the responsibilities of different parts of the application and how these parts communicate with one another. The frontend, backend, and database each have their own responsibilities. Within the frontend, I also separated the responsibilities of pages, components, and API functions. Through developing GrinnCycle, I gained a better understanding of how to organize a larger application. Rather than simply implementing individual features, I had to consider how different parts of the application interact with one another, how to reduce dependencies between them, and how to make the application easier for other developers to understand and maintain.

This concept was pretty straightforward to me conceptually, but I didn't really know how to implement the navigation between pages. I learned how routing allows different pages to be displayed without reloading the entire application. I learned how each page can have its own path, e.g. `/search` for `ResultsPage` and `/centers` for `CentersPage`. I also learned how dynamic routes work, such as `/items/:id`, which allows the same `ItemPage` component to display different items based on their IDs. `useNavigate` allows me to redirect users to another page after an action, like submitting a search, without reloading the entire website. I also learned how to pass information through the URL with parameters, e.g. `/search?q=plastic`, so that the `ResultsPage` can retrieve the search query and display the appropriate results. Lastly, I learned how shared components like `Navbar` can be placed outside `Routes` so they appear on every page.
