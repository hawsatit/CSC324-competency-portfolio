# 4.1 Infrastructure

**Artifact:** We created a workflow for running our website on a local device — [README](https://github.com/grinnell-csc324-fall-2026/recycling/blob/main/README.md)

## Context and purpose

- We used FastAPI and Vite so that we can run the front and back end together when developing the project.

## Evidence of mastery

**Development tools used to write code and automate the build:**

- Vite and FastAPI.
- I tunneled into the VM to access the database so the back end can pull from it.
- We had a frontend, backend, and database, and we came up with a way to run everything locally and have it all connected.
- The instructions are in the README.

**A specific problem, and how the tools helped or hindered:**

- Running locally was useful because it allowed us to see our code changes in real time and see the output as we implemented the code.
- One problem was that our data structure for storing items wasn't consistent across the front end and back end. We had to fix it so that they were consistent.
- I also had a hard time connecting to the database to run the site on actual data. I ended up needing to run a tunnel and leave it running.

## My contribution

I was in charge of the frontend, and implemented a Vite npm environment build to handle the creation of the local frontend server.

## Reflection

I thought this was really cool because instead of relying on an IDE to implement the website, we were able to just host the website locally for development. This allowed us to see exactly how the website would look when we actually host it on a real server. By combining all parts (frontend, backend, database), we were also able to test that everything is connected and that we can do API calls and get the results we want displayed the way we wanted. This allowed us to get the MVP we wanted.
