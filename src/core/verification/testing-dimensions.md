# 2.1 Testing Dimensions

**Artifact:** Frontend mock tests — [`index.test.ts`](https://github.com/grinnell-csc324-fall-2026/recycling/blob/main/recycle-api/grinncycleFrontEnd/src/api/index.test.ts)

## Context and purpose

- This was intended to test that, if the data was successfully called, the frontend UI behaves like I wanted it to.
- These tests included:
  - **Search bar**
    - Pressing Enter or clicking Search opens the results. A blank search does nothing.
  - **Results page**
    - Shows loading, error, and "No results" messages, counts the results, and groups weaker matches.
  - **Results card**
    - Says Recyclable or Trash.

## Evidence of mastery

- **Testing strategies:** I used unit tests with mock data to test the API functions and React hooks. I also used React Testing Library to test how `useApi` handles asynchronous requests.
- **Normal behavior, edge cases, and failure conditions:** I tested normal searches, empty queries, different capitalization, and searches with no results. I also tested invalid item IDs and failed API requests to make sure errors are handled correctly.
- **Evidence that tests work:** I used `expect()` to check whether the actual results matched what I expected. I also tested whether `useApi` updates its loading state correctly and ignores old results when a new search is made. I also used React Testing Library to check whether `useApi` correctly handles loading data, successful requests, and errors.
- **Code not covered by tests, and why:**
  - We didn't have actual data available at the time, so we had to use mock data.
  - Because we were working in parallel, we weren't always sure what stage our groupmates were at or whether there would be compatibility issues, so we tested our individual components first.
  - I implemented Playwright end-to-end tests to address these gaps for my advanced competencies (see [Advanced 2](../../advanced/testing-playwright.md)).

### Code coverage

The frontend tests had **91% line coverage**. The Leaflet map needs a real browser to draw, so the unit tests use a stand-in; the end-to-end tests open the real map.

| File | % Stmts | % Branch | % Funcs | % Lines | Uncovered lines |
|---|---|---|---|---|---|
| **All files** | 88.63 | 82.45 | 89.04 | 91.42 | |
| `src/api/index.ts` | 78.18 | 70 | 87.5 | 86.11 | 12–14, 63–64 |
| `src/api/useApi.ts` | 100 | 87.5 | 100 | 100 | 22 |
| `src/api/useCenters.ts` | 80 | 100 | 100 | 100 | |
| `src/components/CenterCard.tsx` | 100 | 84.21 | 100 | 100 | 13–14, 26 |
| `src/components/CenterMap.tsx` | 15.38 | 0 | 0 | 16.66 | 13–45 |
| `src/components/ResultCard.tsx` | 93.33 | 88.88 | 100 | 100 | 13, 28–33 |
| `src/pages/ResultsPage.tsx` | 100 | 95.45 | 100 | 100 | 10 |
| All other components, pages, hooks and data files | 100 | 97.95–100 | 100 | 100 | |


I did the front end tests.

## Reflection

I thought this was pretty straightforward conceptually as well because it was similar to assert tests that I have done in the past. I learned how to use `test()` to define individual test cases and `async` and `await` test functions that return promises. I compared the return values with the expected results, such as checking whether an array contained the correct items. To test `useApi`, I wasn't sure what to do at first because I had never tested React hooks before. Claude used `renderHook` to test the hook without having to create an actual component. One thing I found interesting was testing whether `useApi` ignores old results when a new search is made. This helped me understand how testing React hooks is different from the unit tests I had done before.
