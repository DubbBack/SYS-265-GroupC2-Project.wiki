<h1>WORK IN PROGRESS</H1>

## Docker Host Setup & Wiki.js Deployment

### System Info
- **Host:** docker01-mice
- **OS:** Ubuntu
- **IP:** 172.16.1.5

---

### Step 1 — Install Prerequisites
```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg
```
`apt update` refreshes your system's list of available packages so you're working with the latest version information. Then you install three tools needed before Docker can be added: `ca-certificates` allows your system to trust secure HTTPS sources, `curl` is used to download files from the internet, and `gnupg` handles cryptographic keys which are used to verify that packages you download are legitimate.

---

### Step 2 — Add Docker's GPG Key
```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```
This creates a dedicated folder to store trusted signing keys at `/etc/apt/keyrings`. It then downloads Docker's official GPG key from their website and saves it there in a format your system can use. The final command makes the key readable by all users. This key is how your system cryptographically verifies that any Docker packages it downloads actually came from Docker and have not been tampered with.

---

### Step 3 — Add Docker's Repository
```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
This adds Docker's official package repository to your system's list of software sources. The `$(dpkg --print-architecture)` part automatically detects your system architecture (e.g. `amd64`) and the `$(. /etc/os-release && echo "$VERSION_CODENAME")` part automatically detects your Ubuntu version codename (e.g. `jammy`). Without this step, `apt` would have no idea where to find Docker's packages since they are not included in Ubuntu's default repositories.

---

### Step 4 — Install Docker Engine
```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
```
`apt update` is run again so your system now sees the Docker repository you just added. Then you install four packages: `docker-ce` is the Docker engine itself that runs containers, `docker-ce-cli` is the command line interface you type Docker commands into, `containerd.io` is the low-level runtime that actually manages the lifecycle of containers, and `docker-compose-plugin` adds the `docker compose` command which lets you define and run multi-container applications from a single file.

---

### Step 5 — Verify Docker Installation
```bash
sudo docker run hello-world
```
This is a quick sanity check to confirm Docker installed correctly. Docker pulls a small test image and runs it as a container. If you see a `Hello from Docker!` message in the output, the engine is installed and working properly.

---

### Step 6 — Create Wiki.js Project Directory
```bash
mkdir ~/wikijs && cd ~/wikijs
```
Creates a dedicated folder called `wikijs` in your home directory to keep all project files organized, then moves into that directory. Keeping compose projects in their own folders is best practice as Docker Compose uses the folder name to label containers and networks.

---

### Step 7 — Create Docker Compose File
```bash
vi docker-compose.yml
```

Contents of `docker-compose.yml`:
```yaml
services:

  db:
    image: postgres:15
    environment:
      POSTGRES_DB: wiki
      POSTGRES_PASSWORD: GiantMICE
      POSTGRES_USER: mice
    restart: unless-stopped
    volumes:
      - db-data:/var/lib/postgresql/data

  wiki:
    image: ghcr.io/requarks/wiki:2
    depends_on:
      - db
    environment:
      DB_TYPE: postgres
      DB_HOST: db
      DB_PORT: 5432
      DB_USER: wikijs
      DB_PASS: GiantMICE!
      DB_NAME: mice
    restart: unless-stopped
    ports:
      - "80:3000"

volumes:
  db-data:
```
This file is the blueprint that tells Docker what to deploy and how to configure it. It defines two services. The `db` service runs a PostgreSQL 15 database container that Wiki.js uses to store all of its pages and data — the environment variables set the database name, username, and password. The `wiki` service runs the Wiki.js application itself and connects to the database using those same credentials. The `ports` line maps port 80 on the host machine to port 3000 inside the Wiki.js container, meaning anyone on the network who visits `http://172.16.1.5` gets routed into Wiki.js. The `volumes` section gives the database persistent storage so your data survives container restarts. The `restart: unless-stopped` on both services means they will automatically come back up if the host reboots.

---

### Step 8 — Deploy Wiki.js
```bash
sudo docker compose up -d
```
This reads the `docker-compose.yml` file and starts both containers. Docker will automatically pull the postgres and Wiki.js images from the internet if they aren't already downloaded. The `-d` flag runs them in detached mode, meaning they run in the background and your terminal is returned to you immediately rather than being locked to the container output.

---

### Step 9 — Verify Containers are Running
```bash
sudo docker compose ps
```
Lists all containers associated with this compose project along with their current status. Both `wikijs-db-1` and `wikijs-wiki-1` should show a status of `Up`. If either shows as `Exited` there is a problem and you can run `sudo docker compose logs` to investigate.

---

### Step 10 — Verify Wiki.js is Reachable
From W1 or W2, open a browser and navigate to:
```
http://172.16.1.5
```
This confirms that Wiki.js is not only running on the Docker host but is actually reachable from other machines on the LAN. If the Wiki.js welcome page loads, the deployment is complete and the port mapping is working correctly.

---

### Troubleshooting Notes
- If `sudo apt update` returns a `Malformed entry` error after adding the Docker repo, the sources file was written incorrectly. Fix with:
```bash
sudo rm /etc/apt/sources.list.d/docker.list

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
This error occurs when the echo command is run incorrectly and inserts placeholder text like `arch=...` instead of the actual values. The fix deletes the bad file and rewrites it correctly, letting the shell substitute the real values automatically.

- The `version` field warning in docker compose output is harmless. It just means the `version:` line at the top of the compose file is no longer needed in newer versions of Docker Compose and can be safely removed or ignored.