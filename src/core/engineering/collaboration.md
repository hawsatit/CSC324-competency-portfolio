# 4.4 Collaboration

**Artifact:** Our division of work into frontend, backend, and database

## Context and purpose

- This allowed us to divide work amongst us based on interest and skills.
- We were able to split up our work and coordinate so that everything was able to work together.

## Evidence of mastery

### 1. Resolving a bug: inconsistent data structures

- **The work I did:** I gave Keely the skeleton of the data structure I used to retrieve the information for each item card.
- **Why communication was needed:** We had to resolve differences in how data was stored and pulled from the backend so it was usable in the frontend.
- **Difficulties and how we resolved them:** The difficulty came from the fact that we worked in parallel, so each of us had our own assumptions about the data. Once I shared the structure the frontend expected, this was fixed relatively easily.

### 2. Filing a pull request: CI failing because of VM space

- **The work I did:** I opened a pull request after implementing the workflow tests on GitHub, and communicated to the team why it was failing the tests so we could identify the issue together.
  - Failed run: <https://github.com/grinnell-csc324-fall-2026/recycling/actions/runs/43948593586>
- **Why communication was needed:** I was getting errors and initially thought something in my code was being flagged by the tests. We later discovered a tool couldn't be downloaded in the VM because of space issues. The VM is shared, so I had to work with Rex and Keely to free up space.
- **Difficulties and how we resolved them:** After freeing the space, the tests passed. We added the solution to our backlog so the team could refer to it if it happened again: [project board issue #40](https://github.com/orgs/grinnell-csc324-fall-2026/projects/4?pane=issue&itemId=293602268&issue=grinnell-csc324-fall-2026%7Crecycling%7C40).

### 3. Performing a code review: Keely's PR "separate mock data flags for buildings" (#34)

- Run: <https://github.com/grinnell-csc324-fall-2026/recycling/actions/runs/42141020261>
- **What the PR did:** Previously we had one setting, `USE_MOCK_DATA`. We already had real data for items and recycling centers but not for buildings, so this PR introduced a second setting, `USE_MOCK_BUILDINGS`, which let us use real and mock data at the same time.
- **The work I did:** I went through `app/dependencies.py` to understand how the backend decides which repository (mock or SQL) to use.
- **Feedback:** I thought the implementation was relatively straightforward, and I liked that Keely updated the README so other team members understood how to use the new setting.
- **Why communication was needed:** My On Campus page needed building data before the database had it, so the backend and frontend had to agree on how buildings would be served in the meantime.

### 4. Filing a pull request: UI overhaul that broke accessibility features

- Run: <https://github.com/grinnell-csc324-fall-2026/recycling/actions/runs/47268992469>
- **The work I did:** After I did the UI overhaul based on feedback from evaluation, I merged the pull request with no issues.
- **Why communication was needed:** Keely told me that because of the overhaul, the accessibility features were not usable and needed changing.
- **What I learned:** This could keep becoming an issue if I kept changing the UI. On future projects, I should either enable the accessibility features last, after the UI is finished, or create strict guidelines so the code stays consistent with what the accessibility features require. It also made me think about whether we could add tests based on what the accessibility features need (based on the guidelines).

We all took responsibility for our own parts, and when we needed help or had issues, we brought them up and resolved them.

## My contribution

I was responsible for the frontend part.

## Reflection

I thought this worked very well because my group mates were more experienced and were able to handle the backend and database, which I think I would have had a hard time learning to do. I also had to be responsible for something, and doing the frontend allowed me that. We also found that we worked better and more efficiently independently, and this allowed us to work optimally. Something that came up, however, was inconsistencies in how we stored data, but with communication, we were able to resolve that and get everything connected. I also thought it was a good experience to go through the GitHub pull request process, as it was the first time I really did that, and it was cool to see the possible workflows we can implement, and tests to make sure every merge was successful.
