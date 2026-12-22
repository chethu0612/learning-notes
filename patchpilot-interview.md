# PatchPilot: interview questions by step

Revision notes for the PatchPilot project (github.com/chethu0612/patchpilot).

## Step 1: Agent collector (agent/collector.py)

*What I built: a Python script that reads CPU, memory and disk using psutil.*

1. **What does your agent collect, and how?**
   "It uses the psutil library to read CPU, memory and disk usage, and returns them as a dictionary, which becomes JSON when it's sent to the API."
2. **Why use a virtual environment (venv)?**
   "To keep each project's packages separate, so versions don't clash with other projects or system Python, and the project can be recreated on any machine."
3. **Your script failed with `No module named 'psutil'`. Why?**
   "VS Code ran it with Windows Python, but psutil was installed only in the Ubuntu venv. I ran it from the WSL terminal with the venv activated."

## Step 2: FastAPI /health endpoint (api/main.py)

*What I built: my first API, which answers {"status": "ok"}.*

1. **What is a REST API?**
   "A way for programs to talk over HTTP, using methods like GET and POST and exchanging JSON data."
2. **Why have a /health endpoint?**
   "So Kubernetes, load balancers and monitoring tools can check the service is alive, and restart or remove it if it isn't."
3. **What does a 404 mean, and how did you fix one?**
   "The path doesn't exist on the server. My route was missing the leading slash, so /health didn't match. I found it from the uvicorn logs."

## Step 3: POST /servers and GET /servers (api/main.py)

*What I built: the API receives server reports, validates them and lists them.*

1. **GET vs POST?**
   "GET reads data. POST sends new data to the server."
2. **What does Pydantic do?**
   "It validates incoming JSON against a model. Wrong types are rejected automatically with a 422 error."
3. **Why did your data disappear?**
   "It was stored in memory, and the server restarted. That's why the next step is PostgreSQL, for persistent storage."

## Side lesson: git push failed (DNS)

*What happened: git push said "Could not resolve hostname github.com".*

1. **How did you troubleshoot it?**
   "The error was a DNS failure, so WSL couldn't turn github.com into an IP. I checked with resolvectl and ping. It was a temporary glitch, so after DNS came back I pulled and pushed successfully."

## Step 4: Agent sends real data to the API (agent/agent.py)

*What I built: the agent collects CPU, memory and disk every 10 seconds and POSTs them to the API with the requests library.*

1. **How does your agent send data to the API?**
   "It calls my collect() function, then uses the requests library to send the result as JSON with an HTTP POST to /servers, every 10 seconds."
2. **What happens if the API is down?**
   "The agent catches the connection error with try/except, prints a message and tries again on the next cycle, so it never crashes. When the API comes back, reports start succeeding again."
3. **Why use a timeout on the request?**
   "So the agent doesn't hang forever if the server is slow or unreachable. After 5 seconds it gives up and moves on."

## Step 5: PostgreSQL in Docker (patchpilot-db container)

*What I built: ran PostgreSQL 16 in a Docker container with a volume, created a servers table and practised SQL by hand.*

1. **What is the difference between a Docker image and a container?**
   "An image is a stored template, like a recipe. A container is a running copy of that image. One image can run many containers."
2. **Why did you use a Docker volume for PostgreSQL?**
   "The volume stores the database files outside the container, so the data survives restarts and even deleting the container. I tested it: after docker restart, my row was still there."
3. **What does -p 5432:5432 mean?**
   "Port mapping: port 5432 on my laptop forwards to port 5432 inside the container, so applications on my machine can reach the database."
4. **What is a PRIMARY KEY?**
   "A column whose value must be unique for each row. I used hostname, so each server has exactly one row."
5. **Why must UPDATE and DELETE always have a WHERE clause?**
   "Without WHERE, the change applies to every row in the table. That's a classic production mistake."
6. **You got 'syntax error at or near "-"'. What was wrong?**
   "I typed cpu-percent with a hyphen instead of cpu_percent with an underscore. SQL read the hyphen as minus. The error message and the ^ arrow showed exactly where the problem was."

## Step 6: API stores data in PostgreSQL (api/db.py, api/main.py)

*What I built: replaced the in-memory dictionary with PostgreSQL using SQLAlchemy, so reports survive API restarts.*

1. **What is an ORM, and why use SQLAlchemy?**
   "An ORM maps Python classes to database tables, so I work with Python objects and it writes the SQL for me. My Server class maps to the servers table."
2. **What is a connection string?**
   "The address of the database: type and driver, username, password, host, port and database name, like postgresql+psycopg://user:pass@localhost:5432/patchpilot."
3. **Why read DATABASE_URL from an environment variable?**
   "So the same code can connect to different databases in different environments, like my laptop, Docker or Kubernetes, without changing code, and the password stays out of the code."
4. **What does session.commit() do?**
   "It saves the changes permanently. Without commit, the changes are thrown away when the session closes."
5. **What is an upsert?**
   "Insert the row if it doesn't exist, update it if it does. My POST /servers looks up the hostname first, creates it if missing, then updates the values."
6. **How did you prove the data persists?**
   "I restarted the API and GET /servers still returned both servers. In Step 3, with in-memory storage, the list came back empty."

## Step 7: Tests with pytest (tests/test_api.py)

*What I built: three automatic tests for the API: health check, validation (422) and saving to the database.*

1. **Why write tests?**
   "To check automatically that my code still works after every change. Later, GitHub Actions runs them on every push, so broken code is caught before deployment."
2. **What does assert do?**
   "It checks that something is true. If it is not, the test fails and shows the actual value."
3. **What is TestClient?**
   "FastAPI's built-in client that calls the API directly in Python, without starting a server."
4. **What is the problem with your database test?**
   "It writes a real row into my main database. The proper way is a separate test database, which I will add later."

## Step 8: Docker image and Docker Compose (Dockerfile, docker-compose.yml)

*What I built: a Dockerfile for the API and a Compose file that starts the API and PostgreSQL together with one command.*

1. **What is a Dockerfile?**
   "A recipe to build an image: start from a base image, copy the code, install packages and set the start command."
2. **Why copy requirements.txt before the code?**
   "Docker caches each layer. If only the code changes, the slow pip install step is reused, so builds are faster."
3. **Why --host 0.0.0.0 in the container?**
   "Inside a container, 127.0.0.1 only accepts connections from inside it. 0.0.0.0 listens on all interfaces, so the published port works."
4. **Why does the API use db and not localhost?**
   "In a container, localhost means the container itself. Compose gives each service a DNS name, so the API reaches the database at db."
5. **What does depends_on with service_healthy do?**
   "The API starts only after the database passes its health check, so it does not fail at startup."
6. **docker compose down vs down -v?**
   "down removes the containers but keeps the volume. down -v also deletes the volume, so the data is lost."
