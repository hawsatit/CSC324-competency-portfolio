# Advanced Competency 2: Verification — Testing with Playwright

**Artifact:** [`playwright.config.ts`](https://github.com/grinnell-csc324-fall-2026/recycling/blob/main/recycle-api/grinncycleFrontEnd/playwright.config.ts)

## Context and purpose

I wanted tests that simulate the user's actions and test the full app end to end, because the initial tests only covered the front and back end separately with mock data.

## Evidence of advanced mastery

- **Advanced testing tool used:** End-to-end (e2e) testing with Playwright.
- **What it validated:** The whole app end to end, frontend and backend together, and that it works the way we intend it to.
- **How effective it was:** Very effective, because it let us simulate the real-world actions of how users might use the website.
- **Where I'd use it in the future:**
  - To cover multiple scenarios and edge cases. There are now 15 end-to-end scenarios.
  - To test on different types of devices.

## My contribution

I implemented the e2e tests.

## Reflection

I thought this was really cool because it answered the question of how we can test the website as a whole instead of testing the frontend and backend separately. It also let me find ways to test usability across different devices. One negative was that the database has to be very specific to the tests written, so we had to create a test database. Similarly, when I made some major UI changes, I also had to change the e2e tests, because they depend heavily on the structure of the UI, the presence of specific elements, and how users interact with them. This made me realize that although e2e tests are valuable for ensuring the application works as intended from a user's perspective, they can require more maintenance as the application evolves.
