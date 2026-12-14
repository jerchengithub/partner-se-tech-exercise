# Partner SE exercise

The customer wanted to migrate their application to Chainguard while
keeping their existing developer workflow intact.

## What changed and why

- I replaced the original Python image with two Chainguard images. I used
  one to build the application and the other to run it. This keeps unnecessary
  build tools out of the running application and reduces the potential for
  vulnerabilities.
- I configured the build to download Python dependencies exclusively from
  Chainguard Libraries using the credentials provided by email. I used Docker
  BuildKit secrets to keep those credentials out of the final image.
- I removed curl, vim, netcat, requests, and humanize because the application
  didn't use them. That gives the customer fewer components to maintain.
- I configured the application to run as a non-root user because it can do
  its job without administrator privileges. Running with fewer privileges
  limits the damage if the application is compromised.
- I switched from Flask's development server to Gunicorn (which was already
  included) because it's designed to handle production traffic. I also disabled
  debug mode to improve runtime security by keeping internal application
  details out of browser error messages.
- I added a health check so Docker Compose waits until Postgres is ready to
  accept connections before starting the app. This makes startup more
  reliable by giving the database time to finish loading.
- I restricted the website to my own computer by binding port 8000 to
  `127.0.0.1`. I also removed the port mapping for 5432 because the app
  can already connect to Postgres through Docker's internal network.
- This last change was optional. Codex suggested replacing psycopg2-binary
  with pg8000 and explained that since pg8000 is written entirely in Python,
  it could reduce compatibility issues when moving between Python environments.
  I felt this made sense for the migration and decided to keep the change
  after confirming the application worked as expected.

## What I tested

After completing the migration, I ran the application locally through Docker
Compose. I tested creating, completing, and deleting a todo to confirm the
application and database were working together. I also verified that the
container was running as a non-root user.

## Tradeoffs and next steps

Removing curl, vim, and netcat gives developers fewer tools to troubleshoot
inside the running container. I felt that was a reasonable tradeoff because
the todo app doesn't use any of them to run, and the customer has fewer
components to maintain.

In a real partner engagement, I'd keep the feedback loop short by working
with the partner and the customer's developers on one application first.
I'd compare vulnerability scans before
and after the migration and ask the developers what, if anything, slowed them
down. We'd make small changes and retest right away to see what helped.
Once we could show a security improvement and the developers were comfortable
with the workflow, I'd work with the partner to pick the next applications
to migrate.

## AI usage

I used Codex to help write code and configure the changes I wanted to make.
I also used it to help troubleshoot a compatibility issue with MarkupSafe
and to proofread my writing and terminology. I ran the build and tested the
application myself, then reviewed each change individually with Astra to
make sure the changes still worked and made sense. I questioned the reasoning
behind recommendations from both GPT and Claude, including the decision to
switch database drivers from psycopg2-binary to pg8000, and made my own
decisions based on the tradeoffs, testing, and prior SE experience.
