# FridgeChef

Cook with what you already have. A Flask + MySQL web app for the DevOps for Cloud Computing assignment.

**Modules:** Authentication · My Fridge (inventory + expiry) · Recipes (CRUD + search) · Cook Match (recipe ranking) · Favorites & Shopping List

Run locally:
    python3 -m venv venv && venv/bin/pip install -r requirements.txt
    cp .env.example .env   # fill in DB settings, then export them
    python init_db.py
    venv/bin/python application.py      # http://localhost:5000

See SETUP_LOCAL.md to run it on your own computer, and DEPLOY.md for the step-by-step EC2 and Elastic Beanstalk deployment.

## Run with Docker

    docker compose -p fridgechef up -d --build     # app on http://localhost, MySQL in its own container
    docker compose -p fridgechef down              # stop it

## CI/CD pipeline (Assignment 3)

`Jenkinsfile` runs on Jenkins (AWS EC2) on every push to this repository, through a GitHub webhook:

1. Checks out this repo and reads the pusher's email from the commit.
2. Deploys the app and MySQL with Docker Compose.
3. Fetches the Selenium tests from the `fridgechef-selenium-tests` repository.
4. Runs them in a Docker container with headless Chrome.
5. Emails the results to the person who made the push.
