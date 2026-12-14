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

### Specific example

From [`e2e/search.spec.ts`](https://github.com/grinnell-csc324-fall-2026/recycling/blob/main/recycle-api/grinncycleFrontEnd/e2e/search.spec.ts):

```ts
// Finding out whether something is recyclable.
// The data comes from recycle-api/tests/e2e_seed.py: Soda can, Glass jar, Pizza box,
// the Recycling Drop-Off (id 1) and the Grinnell Redemption Center (id 2).

test.describe('Brandon (knows little about recycling) looks something up', () => {
    test('he searches for a can from the home page and finds where to take it', async ({ page }) => {
        await page.goto('/')
        // The hero button scrolls down to the search box and puts the cursor in it.
        await page.getByRole('button', { name: 'Search your material now' }).click()
        const searchbox = page.getByRole('searchbox', { name: 'Search an item or material' })
        await expect(searchbox).toBeFocused()
        // The home search box has no button: Enter searches.
        await searchbox.fill('can')
        await searchbox.press('Enter')

        await expect(page).toHaveURL(/\/search\?q=can/)
        await expect(page.getByRole('status')).toHaveText('1 result for “can”')
        const card = page.getByRole('article', { name: 'Soda can' })
        await expect(card.getByText('Recyclable', { exact: true })).toBeVisible()
        await expect(card.getByText('Empty it. Return it for 5¢, or recycle it.')).toBeVisible()
        // Both places that take cans are listed, and nothing else (no stray characters).
        await expect(card.getByRole('listitem')).toHaveText([
            /^📍 Take it to Recycling Drop-Off →$/,
            /^📍 Take it to Grinnell Redemption Center →$/,
        ])
    })
    // ...
})
```

- Playwright lets me select elements by the visible text or accessible names you actually see ("Search your material now"). I thought this more closely resembles how an actual user would navigate our website.
  - Brandon follows the persona who "knows recycling is good" but "has very little knowledge." He has lots of cans and doesn't know where to take them.
  - Brandon opens the site → clicks "Search your material now" → the cursor lands in the search box → Brandon types his search → hits Enter → reads the results.
- This follows the flow of how a user would most likely interact with the website.
- Something unnatural was that the pointer jumps straight to the button's exact center in one movement event, with no path across the screen.

## My contribution

I implemented the e2e tests.

## Reflection

I thought this was really cool because it answered the question of how we can test the website as a whole instead of testing the frontend and backend separately. It also let me find ways to test usability across different devices. One negative was that the database has to be very specific to the tests written, so we had to create a test database. Similarly, when I made some major UI changes, I also had to change the e2e tests, because they depend heavily on the structure of the UI, the presence of specific elements, and how users interact with them. This made me realize that although e2e tests are valuable for ensuring the application works as intended from a user's perspective, they can require more maintenance as the application evolves.
