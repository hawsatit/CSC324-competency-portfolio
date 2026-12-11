# 4.4 Collaboration

**Artifact:** Our division of work into frontend, backend, and database

## Context and purpose

- This allowed us to divide work amongst us based on interest and skills. I was responsible for the frontend, Rex for the database, and Keely for the backend and accessibility.
- We all took responsibility for our own parts, and when we needed help or had issues, we brought them up and resolved them.

## Evidence of mastery

### 1. Resolving a bug: inconsistent data structures

- **The work I did:** When I connected the frontend to real data, the way items and locations were stored in the database didn't match what my frontend components expected. I worked with Rex to agree on a single shape for items and locations, then updated our shared notes ("changed data structure of items and locations", Oct 1).
- **Why communication was needed:** The database schema was Rex's work and the backend that served it was Keely's. I couldn't just change my code to match, because a change on any one layer affected the other two.
- **Difficulties and how we resolved them:** We had each built our parts in parallel with our own assumptions about the data, so the mismatch only showed up when we connected everything. We resolved it by talking through the fields together and agreeing on one structure everyone followed, which we were able to do pretty quickly.

### 2. Filing a pull request: CI failing because of VM space

- **The work I did:** I opened a pull request after adding the frontend tests to our GitHub workflow.
- **Why communication was needed:** The checks kept failing. At first I thought something in my code was being flagged by the tests, but we discovered a tool couldn't be downloaded in the VM because it was out of space. The VM is shared, so I couldn't clear it on my own without knowing what Rex and Keely needed on it.
- **Difficulties and how we resolved them:** The error message pointed at my PR, so it took time to realize the problem wasn't my code. I communicated with Rex and Keely, we freed up space together, and after that the tests passed. It also showed us a larger underlying problem: we kept filling the VM with unnecessary files and had to clear it every now and then.

### 3. Performing a code review: PR #34 "separate mock data flags for buildings"

- **The work I did:** I reviewed Keely's PR #34. Before it, one `USE_MOCK_DATA` setting controlled mock data for everything. The PR added a separate `USE_MOCK_BUILDINGS` flag, so items and centers could come from the real database while campus buildings, which didn't have a database table yet, stayed on mock data. I checked that the change worked with my frontend's "Recycling on campus" page, which depends on the buildings endpoint, and that the README told teammates how to set the new flag.
- **Why communication was needed:** This PR sat between Keely's backend and my frontend. My page needed building data, but the real database only had items and locations, so we had to agree on how the frontend would get buildings until Rex's database caught up.
- **Difficulties and how we resolved them:** Each of us was at a different stage: real data for items, nothing in the database for buildings. One shared flag forced everything to be either all mock or all real. Splitting the flag let each part move at its own pace, and we documented the setting in the README so nobody's local setup broke.

## My contribution

I was responsible for the frontend part, and I raised and helped resolve the integration issues above with Rex and Keely.

## Reflection

I thought this worked very well because my group mates were more experienced and were able to handle the backend and database, which I think I would have had a hard time learning to do. I also had to be responsible for something, and doing the frontend allowed me that. We also found that we worked better and more efficiently independently, and this allowed us to work optimally. Something that came up, however, was inconsistencies in how we stored data, but with communication, we were able to resolve that and get everything connected. Looking back, all three instances came from the same place: we worked in parallel, so problems showed up where our parts met. That taught me to communicate early whenever my work depends on someone else's.
