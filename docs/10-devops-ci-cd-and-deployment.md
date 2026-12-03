# DevOps, CI/CD, and Deployment

## 1. Introduction to DevOps

DevOps is a set of practices, principles, and cultural approaches that bring software development (Dev) and IT operations (Ops) closer together.

Its primary goal is to deliver software reliably, frequently, and efficiently.

Traditionally, developers wrote code and handed it over to operations teams for deployment. This separation often caused communication problems, deployment failures, and delays.

DevOps encourages shared responsibility across the software delivery lifecycle.

### 1.1 What DevOps aims to achieve

- Faster software delivery.
- Reliable and repeatable deployments.
- Better collaboration between development and operations teams.
- Automated testing and deployment.
- Reduced manual errors.
- Improved application availability.
- Faster recovery from failures.
- Continuous improvement.

### 1.2 Traditional development vs DevOps

| Traditional approach | DevOps approach |
|---|---|
| Development and operations work separately | Teams collaborate |
| Manual deployments | Automated deployments |
| Testing often happens late | Testing happens continuously |
| Releases may be infrequent | Smaller, frequent releases |
| Responsibility is divided | Shared responsibility |
| Failures may take longer to resolve | Monitoring and rapid recovery |

### 1.3 DevOps lifecycle

A typical DevOps lifecycle includes:

1. Plan — define requirements and delivery goals.
2. Code — develop application features.
3. Build — compile or package the application.
4. Test — validate functionality and quality.
5. Release — prepare an approved version.
6. Deploy — deliver the application to an environment.
7. Operate — run and manage the application.
8. Monitor — observe health and performance.
9. Improve — use feedback to improve the next cycle.

These stages form a continuous cycle rather than a one-time process.

## 2. DevOps Culture and Principles

DevOps is not simply a collection of tools. It requires a culture of collaboration, automation, measurement, and continuous improvement.

### 2.1 Core DevOps principles

**Collaboration**

Development, testing, security, and operations teams share information and responsibility.

**Automation**

Automate repetitive activities such as:

- Building applications.
- Running tests.
- Creating deployment packages.
- Deploying releases.
- Performing backups.
- Running infrastructure checks.

**Continuous feedback**

Use test results, monitoring, user feedback, and incident reports to improve the system.

**Shared ownership**

Teams are responsible for the reliability and quality of the software they deliver.

**Small and frequent changes**

Smaller releases are generally easier to test, review, deploy, and roll back.

**Security integration**

Security should be included throughout development and delivery rather than added only before production.

### 2.2 DevOps and automation

Consider a Node.js application.

A manual process might look like this:

1. Developer writes code.
2. Developer uploads code to a server.
3. Someone installs dependencies.
4. Someone restarts the application.
5. The team manually checks whether it works.

An automated process can:

1. Detect a code push.
2. Install dependencies.
3. Run linting and tests.
4. Build the application.
5. Deploy an approved release.
6. Run health checks.
7. Report the result.

The second approach reduces repetitive work and makes delivery more consistent.

## 3. Understanding Software Environments

An environment is a separate configuration in which an application runs.

Different environments allow teams to develop, test, and validate software without unnecessarily affecting production users.

### 3.1 Common environments

| Environment | Purpose |
|---|---|
| Local | Developer's own computer |
| Development | Shared development environment |
| Testing / QA | Quality and functional testing |
| Staging | Production-like final verification |
| Production | Application used by real users |

Not every project requires all these environments. Smaller projects may combine development and testing environments.

### 3.2 Local environment

Developers run the application on their computers.

Example:

```bash
npm install
npm run dev
```

A local application might run at:

```text
http://localhost:3000
```

Local environments are useful for:

- Writing code.
- Debugging.
- Running automated tests.
- Experimenting with changes.

### 3.3 Development environment

A shared environment where developers can test integrated changes.

For example:

```text
https://dev.example.com
```

It may connect to a separate development database and test services.

### 3.4 Testing environment

A testing environment is used by QA engineers and automated test suites.

It helps validate:

- Functional requirements.
- API responses.
- Database operations.
- User permissions.
- Integration with external services.
- Regression scenarios.

### 3.5 Staging environment

Staging should resemble production as closely as reasonably possible.

It is commonly used for:

- Final acceptance testing.
- Release verification.
- Database migration testing.
- Deployment validation.
- Performance checks.

### 3.6 Production environment

Production is where real users access the application.

Production systems require additional attention to:

- Security.
- Availability.
- Performance.
- Monitoring.
- Backups.
- Error handling.
- Access control.
- Recovery procedures.

### 3.7 Environment variables

Applications often need different configuration values in different environments.

Example:

```env
NODE_ENV=development
PORT=3000
DATABASE_URL=mongodb://localhost:27017/myapp
```

Production might use:

```env
NODE_ENV=production
PORT=5000
DATABASE_URL=<production-database-connection>
```

Never commit real passwords, API keys, or production secrets to Git.

Keep a safe example file such as `.env.example`:

```env
NODE_ENV=
PORT=
DATABASE_URL=
JWT_SECRET=
```

## 4. Infrastructure Fundamentals

Infrastructure refers to the computing resources and services required to run software.

It includes physical or virtual servers, operating systems, networks, storage, databases, and other supporting services.

### 4.1 What is a server?

A server is a computer or computing service that provides resources or functionality to other computers.

For example, when a user opens a website:

1. The browser sends a request.
2. The server receives the request.
3. The application processes it.
4. The server returns a response.
5. The browser displays the result.

### 4.2 Important server resources

**CPU**

Processes instructions and application workloads.

**RAM**

Stores data and processes that need fast access while applications are running.

**Storage**

Stores application files, databases, logs, backups, and other data.

**Network**

Allows the server to communicate with users, databases, and external services.

### 4.3 Server resource example

A small Node.js application might run on a virtual server with:

- 2 vCPUs.
- 4 GB RAM.
- 50 GB SSD storage.
- Ubuntu Linux.
- A public IP address.

These are example specifications, not universal requirements. Actual resource needs depend on workload and traffic.

### 4.4 Processes and services

A process is a running instance of a program.

A service is generally a program managed to provide a particular function, often running in the background.

Examples include:

- Node.js application process.
- Nginx web server.
- MySQL database service.
- Redis service.

A production application needs reliable process management so it can restart after failures or server reboots.

## 5. Linux Fundamentals for DevOps

Linux is widely used for servers, cloud infrastructure, containers, and deployment environments.

Developers working with production systems should understand basic Linux commands.

### 5.1 Check the current directory

```bash
pwd
```

### 5.2 List files

```bash
ls
ls -la
```

### 5.3 Navigate directories

```bash
cd /var/www
cd ..
cd ~
```

### 5.4 Create files and directories

```bash
mkdir my-project
touch app.js
```

### 5.5 Copy, move, and remove files

```bash
cp source.txt backup.txt
mv old-name.txt new-name.txt
rm unwanted.txt
```

Be careful with deletion commands, especially when using recursive or force options.

### 5.6 Read file contents

```bash
cat package.json
less application.log
head -n 20 application.log
tail -n 50 application.log
```

Follow a log file continuously:

```bash
tail -f application.log
```

### 5.7 Check system resources

```bash
whoami
uname -a
df -h
free -h
uptime
```

Useful commands:

| Command | Purpose |
|---|---|
| `whoami` | Current user |
| `uname -a` | System information |
| `df -h` | Disk usage |
| `free -h` | Memory usage |
| `uptime` | System uptime and load |
| `top` | Running processes |
| `ps aux` | Process information |

### 5.8 File permissions

Linux uses permissions to control who can read, write, or execute files.

Example:

```bash
ls -l
chmod 644 file.txt
chmod 755 script.sh
```

Permission meanings:

- `r` — Read.
- `w` — Write.
- `x` — Execute.

Avoid giving unnecessary permissions such as `777`.

### 5.9 Package management on Ubuntu

Update package information:

```bash
sudo apt update
```

Upgrade installed packages:

```bash
sudo apt upgrade
```

Install a package:

```bash
sudo apt install nginx
```

Remove a package:

```bash
sudo apt remove nginx
```

### 5.10 Manage Linux services

Check a service:

```bash
sudo systemctl status nginx
```

Start a service:

```bash
sudo systemctl start nginx
```

Stop a service:

```bash
sudo systemctl stop nginx
```

Restart a service:

```bash
sudo systemctl restart nginx
```

Enable a service at startup:

```bash
sudo systemctl enable nginx
```

## 6. Networking Fundamentals

Networking allows different systems to communicate with each other.

Developers should understand basic networking concepts because deployment and troubleshooting often involve network configuration.

### 6.1 IP address

An IP address identifies a device or network interface on a network.

Examples:

```text
127.0.0.1
192.168.1.10
203.0.113.10
```

`127.0.0.1` is the IPv4 loopback address, commonly used as `localhost`.

### 6.2 Public and private IP addresses

**Private IP**

Used inside private networks, such as home or office networks.

**Public IP**

Used for communication over the public internet.

A server accessible from the internet commonly has a public IP address, although network architectures may use gateways, load balancers, or other arrangements.

### 6.3 DNS

DNS stands for Domain Name System.

It translates domain names into IP addresses.

Example:

```text
example.com → server IP address
```

Without DNS, users would generally need to remember IP addresses to access websites.

### 6.4 Ports

A port identifies a particular network service on a device.

Common ports:

| Port | Common use |
|---|---|
| 20/21 | FTP |
| 22 | SSH |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 3000 | Common development server |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 6379 | Redis |
| 27017 | MongoDB |

A port number does not guarantee which application is using it. Services can be configured to use different ports.

### 6.5 HTTP and HTTPS

HTTP is a protocol used for communication between clients and web servers.

HTTPS uses TLS to protect communication between the client and server.

HTTPS provides:

- Encryption in transit.
- Server authentication.
- Protection against many forms of network tampering.

Production websites should use HTTPS.

### 6.6 Firewall

A firewall controls network traffic according to configured rules.

For example, a server might allow:

- Port 22 for restricted SSH access.
- Port 80 for HTTP.
- Port 443 for HTTPS.

Database ports should generally not be exposed publicly unless there is a specific, secured requirement.

### 6.7 Basic networking commands

Check connectivity:

```bash
ping example.com
```

Check DNS resolution:

```bash
nslookup example.com
```

Inspect network configuration:

```bash
ip addr
```

Check listening ports:

```bash
sudo ss -tulnp
```

Test an HTTP endpoint:

```bash
curl -I https://example.com
```

## 7. Hosting and Cloud Infrastructure Basics

Hosting provides the computing environment where an application runs and becomes accessible to users.

### 7.1 Shared hosting

Multiple customers share resources on a hosting server.

Advantages:

- Low cost.
- Simple setup.
- Often includes a control panel.

Limitations:

- Limited server control.
- Resource restrictions.
- Less flexibility for custom applications.

### 7.2 Virtual Private Server (VPS)

A VPS provides a virtual server with allocated resources and operating-system access.

Common uses:

- Node.js applications.
- APIs.
- Small and medium websites.
- Databases.
- Background workers.

Advantages:

- Greater control.
- Custom software installation.
- Flexible configuration.
- Often predictable pricing.

Limitations:

- Requires server administration.
- Security and maintenance responsibilities.
- Scaling may require additional configuration.

### 7.3 Cloud computing

Cloud platforms provide computing, storage, networking, databases, and managed services over the internet.

Examples include:

- AWS.
- Microsoft Azure.
- Google Cloud Platform.

Cloud services can help teams provision resources, automate infrastructure, and scale applications.

### 7.4 Common cloud service models

**Infrastructure as a Service (IaaS)**

Provides infrastructure such as virtual machines, storage, and networking.

**Platform as a Service (PaaS)**

Provides a managed platform for deploying and running applications.

**Software as a Service (SaaS)**

Provides complete software applications over the internet.

### 7.5 Virtual machines vs containers vs serverless

| Approach | Description |
|---|---|
| Virtual machine | Runs a complete guest operating system |
| Container | Packages an application and its dependencies |
| Serverless | Runs code through a managed execution platform without direct server management |

These approaches solve different problems and can also be used together.

We will explore Docker, containers, and deployment models in later sections.

## 8. DevOps Planning Checklist

Before implementing DevOps practices, consider the following:

- [ ] Identify the development and operations responsibilities.
- [ ] Define the environments required by the project.
- [ ] Separate development and production configuration.
- [ ] Identify application hosting requirements.
- [ ] Estimate CPU, memory, storage, and network needs.
- [ ] Select an operating system for deployment.
- [ ] Understand basic Linux commands.
- [ ] Identify required network ports.
- [ ] Configure DNS requirements.
- [ ] Plan firewall and SSH access.
- [ ] Protect environment variables and secrets.
- [ ] Identify automation opportunities.
- [ ] Plan application monitoring and recovery.

## 9. Key Takeaways

- DevOps combines collaboration, automation, measurement, and continuous improvement.
- DevOps is a culture and a set of practices, not just a collection of tools.
- Applications commonly use separate development, testing, staging, and production environments.
- Infrastructure includes servers, storage, networking, and operating systems.
- Linux knowledge is valuable for server administration and deployment.
- DNS, IP addresses, ports, HTTP, HTTPS, and firewalls are essential networking concepts.
- Hosting and cloud infrastructure provide the resources required to run applications.

## 10. Introduction to Docker

Docker is a platform used to build, package, distribute, and run applications inside containers.

A container packages an application with its required dependencies and configuration so that it can run consistently across different environments.

### 10.1 Why Docker is useful

Without Docker, an application may work on one developer's computer but fail on another system because of differences in:

- Runtime versions.
- Operating systems.
- Installed dependencies.
- System libraries.
- Environment configuration.

Docker helps reduce these differences.

Benefits include:

- Consistent development and production environments.
- Easier application deployment.
- Dependency isolation.
- Faster environment setup.
- Simplified scaling.
- Better support for microservices.
- Reproducible builds.

### 10.2 What is a container?

A container is an isolated running instance of an application packaged with its dependencies.

For example, a Node.js application can run inside a container with:

- Node.js runtime.
- Application source code.
- Required npm packages.
- Startup command.
- Environment configuration.

### 10.3 What is a Docker image?

A Docker image is a packaged, read-only template used to create containers.

Think of it this way:

| Concept | Meaning |
|---|---|
| Dockerfile | Instructions for creating an image |
| Image | Packaged application template |
| Container | Running instance of an image |
| Docker Engine | Software that builds and runs containers |
| Docker Registry | Storage and distribution system for images |

One image can be used to create multiple containers.

## 11. Installing and Verifying Docker

Docker installation depends on the operating system.

Common installation options:

- Windows: Docker Desktop with WSL 2.
- macOS: Docker Desktop.
- Linux: Docker Engine using the distribution's supported installation instructions.

Official documentation:

https://docs.docker.com/get-started/get-docker/

Verify installation:

```bash
docker --version
```

Check Docker information:

```bash
docker info
```

Run a test container:

```bash
docker run hello-world
```

If the command succeeds, Docker can download and run the test image.

## 12. Essential Docker Commands

### 12.1 Download an image

```bash
docker pull nginx
```

This downloads the Nginx image from the configured registry.

### 12.2 List downloaded images

```bash
docker images
```

### 12.3 Run a container

```bash
docker run nginx
```

This runs Nginx in the foreground.

Run it in the background:

```bash
docker run -d nginx
```

### 12.4 Assign a container name

```bash
docker run -d --name my-nginx nginx
```

### 12.5 Map ports

```bash
docker run -d -p 8080:80 --name my-nginx nginx
```

The format is:

```text
HOST_PORT:CONTAINER_PORT
```

In this example:

- Host port: `8080`
- Container port: `80`

Open:

```text
http://localhost:8080
```

### 12.6 List containers

Show running containers:

```bash
docker ps
```

Show all containers:

```bash
docker ps -a
```

### 12.7 Stop and start containers

```bash
docker stop my-nginx
docker start my-nginx
```

Restart a container:

```bash
docker restart my-nginx
```

### 12.8 Remove containers

```bash
docker rm my-nginx
```

A running container must be stopped before normal removal.

### 12.9 Remove images

```bash
docker rmi nginx
```

An image cannot normally be removed while a container still depends on it.

### 12.10 View container logs

```bash
docker logs my-nginx
```

Follow logs continuously:

```bash
docker logs -f my-nginx
```

### 12.11 Execute commands inside a container

```bash
docker exec -it my-nginx sh
```

For images that include Bash:

```bash
docker exec -it my-nginx bash
```

This opens an interactive shell inside the container.

## 13. Creating a Dockerfile

A Dockerfile contains instructions for building a Docker image.

It defines the base image, working directory, dependencies, application files, ports, and startup command.

### 13.1 Example Node.js project

Project structure:

```text
my-node-app/
├── src/
│   └── server.js
├── package.json
├── package-lock.json
└── Dockerfile
```

Example `package.json`:

```json
{
  "name": "my-node-app",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "start": "node src/server.js"
  },
  "dependencies": {
    "express": "^5.0.0"
  }
}
```

Example `src/server.js`:

```javascript
import express from "express";

const app = express();

app.get("/", (req, res) => {
  res.json({
    message: "Node.js application running inside Docker"
  });
});

const PORT = process.env.PORT || 3000;

app.listen(PORT, "0.0.0.0", () => {
  console.log(`Server running on port ${PORT}`);
});
```

The application listens on `0.0.0.0` so it can accept connections through the container's network interface.

### 13.2 Create the Dockerfile

Create a file named `Dockerfile`:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

Explanation:

| Instruction | Purpose |
|---|---|
| `FROM` | Selects the base image |
| `WORKDIR` | Sets the working directory |
| `COPY` | Copies files into the image |
| `RUN` | Executes commands during image creation |
| `EXPOSE` | Documents the container's listening port |
| `CMD` | Defines the default startup command |

The example assumes a valid `package-lock.json` exists.

### 13.3 Build the Docker image

Run this command inside the project directory:

```bash
docker build -t my-node-app .
```

Here:

- `docker build` builds an image.
- `-t` assigns a name or tag.
- `.` uses the current directory as the build context.

### 13.4 Run the application container

```bash
docker run -d \
  --name my-node-container \
  -p 3000:3000 \
  my-node-app
```

On Windows PowerShell, use one line:

```powershell
docker run -d --name my-node-container -p 3000:3000 my-node-app
```

Open:

```text
http://localhost:3000
```

### 13.5 Check the application

```bash
docker ps
docker logs my-node-container
```

Test the endpoint:

```bash
curl http://localhost:3000
```

### 13.6 Rebuild after code changes

A container does not automatically receive source-code changes made on the host unless a suitable volume or development workflow is configured.

For a simple production-style rebuild:

```bash
docker stop my-node-container
docker rm my-node-container
docker build -t my-node-app .
docker run -d --name my-node-container -p 3000:3000 my-node-app
```

For larger projects, use versioned image tags and a controlled deployment process.

## 14. Docker Image Optimization and Best Practices

Docker images should be secure, small, and reproducible.

### 14.1 Use appropriate base images

Prefer maintained, official images where possible.

Example:

```dockerfile
FROM node:22-alpine
```

Choose a version deliberately rather than depending on an unpredictable latest tag.

### 14.2 Use `.dockerignore`

Create `.dockerignore`:

```text
node_modules
npm-debug.log
.git
.gitignore
.env
.env.*
coverage
dist
```

This prevents unnecessary files from being included in the Docker build context.

Do not exclude files that are required to build the application.

### 14.3 Use dependency lockfiles

Use:

```dockerfile
RUN npm ci
```

`npm ci` installs dependencies based on the lockfile and is suitable for repeatable builds.

### 14.4 Avoid running as root

Where supported, run the application as a non-root user.

Example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY --chown=node:node . .

USER node

EXPOSE 3000

CMD ["npm", "start"]
```

This example assumes the application does not need development dependencies at runtime.

### 14.5 Do not put secrets inside images

Never place passwords, database URLs, private keys, or API tokens directly in a Dockerfile.

Supply secrets through an appropriate runtime configuration or secrets-management mechanism.

### 14.6 Use multi-stage builds

Multi-stage builds allow build dependencies to be separated from the final runtime image.

Example:

```dockerfile
FROM node:22-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

FROM node:22-alpine AS production

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY --from=build /app/dist ./dist

USER node

CMD ["node", "dist/server.js"]
```

This is a conceptual example for a project that produces `dist/server.js`. Adjust it to match the actual build output and runtime requirements.

## 15. Docker Volumes and Persistent Data

Containers are designed to be replaceable. Data written only inside a container's writable layer may be lost when the container is removed.

Volumes provide persistent storage outside the container's lifecycle.

### 15.1 Create a volume

```bash
docker volume create my-data
```

List volumes:

```bash
docker volume ls
```

Inspect a volume:

```bash
docker volume inspect my-data
```

### 15.2 Attach a volume

```bash
docker run -d \
  --name my-mongo \
  -v mongo-data:/data/db \
  mongo
```

On PowerShell:

```powershell
docker run -d --name my-mongo -v mongo-data:/data/db mongo
```

The named volume `mongo-data` stores MongoDB data independently of the container.

### 15.3 Types of storage mounts

| Type | Description |
|---|---|
| Named volume | Managed by Docker |
| Bind mount | Maps a host directory or file |
| Temporary filesystem (`tmpfs`) | Stores temporary data in memory on supported Linux systems |

### 15.4 Bind mount example

```bash
docker run -d \
  -p 3000:3000 \
  -v ./src:/app/src \
  my-node-app
```

Bind mounts are useful during development because changes on the host can become visible inside the container.

The application may still need a development command or file watcher to reload those changes.

## 16. Docker Networking

Docker networking allows containers to communicate with each other and with external systems.

### 16.1 List networks

```bash
docker network ls
```

### 16.2 Create a network

```bash
docker network create app-network
```

### 16.3 Connect containers to a network

```bash
docker run -d \
  --name app-container \
  --network app-network \
  my-node-app
```

### 16.4 Example application and database architecture

A typical application may contain:

```text
Browser
   |
   v
Node.js API Container
   |
   v
MongoDB Container
```

Both containers can join the same Docker network.

The API can connect to MongoDB using its container name as the hostname when both services share the appropriate network.

For example:

```env
DATABASE_URL=mongodb://mongo:27017/myapp
```

Do not use `localhost` to reach a different container. Inside a container, `localhost` refers to that same container.

## 17. Docker Compose

Docker Compose is a tool for defining and running multi-container applications using a YAML configuration file.

It is useful when an application needs several services, such as:

- Node.js API.
- MongoDB.
- Redis.
- PostgreSQL.
- Background worker.

### 17.1 Why Docker Compose?

Without Compose, developers may need to run several long Docker commands manually.

Compose lets teams define the application services, networks, volumes, and configuration in one file.

### 17.2 Example project structure

```text
my-project/
├── src/
│   └── server.js
├── package.json
├── package-lock.json
├── Dockerfile
├── compose.yaml
└── .dockerignore
```

### 17.3 Create `compose.yaml`

```yaml
services:
  api:
    build: .
    container_name: my-api
    ports:
      - "3000:3000"
    environment:
      PORT: 3000
      DATABASE_URL: mongodb://mongo:27017/myapp
    depends_on:
      - mongo
    restart: unless-stopped

  mongo:
    image: mongo:8
    container_name: my-mongo
    volumes:
      - mongo-data:/data/db
    restart: unless-stopped

volumes:
  mongo-data:
```

This is a learning example. For production, pin and maintain appropriate image versions, protect database access, manage secrets securely, and configure database readiness and backups.

### 17.4 Start the application

```bash
docker compose up -d
```

### 17.5 Check running services

```bash
docker compose ps
```

### 17.6 View logs

```bash
docker compose logs
```

View logs for one service:

```bash
docker compose logs api
```

Follow logs:

```bash
docker compose logs -f
```

### 17.7 Stop services

```bash
docker compose stop
```

### 17.8 Stop and remove containers

```bash
docker compose down
```

To also remove named volumes:

```bash
docker compose down -v
```

**Warning:** Removing volumes can permanently delete the data stored in them. Do not use `-v` when you need to preserve database data.

## 18. Docker Health Checks and Container Management

A running container does not necessarily mean its application is healthy.

Health checks allow Docker to evaluate whether a service is responding as expected.

### 18.1 Add a health check

For an application with a `/health` endpoint:

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:3000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"
```

The example assumes the selected Node.js image supports the built-in `fetch` API and the application exposes `/health`.

### 18.2 Inspect container health

```bash
docker inspect --format='{{.State.Health.Status}}' my-node-container
```

### 18.3 Resource usage

```bash
docker stats
```

This displays live resource usage for running containers.

### 18.4 Container restart policies

Common restart policies:

| Policy | Meaning |
|---|---|
| `no` | Do not automatically restart |
| `on-failure` | Restart after a non-zero exit |
| `always` | Always restart |
| `unless-stopped` | Restart unless manually stopped |

Example:

```bash
docker run -d --restart unless-stopped nginx
```

Restart policies help manage process failures, but they do not replace application monitoring or incident response.

## 19. Docker Security Checklist

- [ ] Use trusted and maintained base images.
- [ ] Avoid unnecessary packages in images.
- [ ] Keep images and dependencies updated.
- [ ] Use a non-root application user where possible.
- [ ] Never hardcode secrets in Dockerfiles.
- [ ] Use `.dockerignore`.
- [ ] Avoid exposing unnecessary ports.
- [ ] Use private networks for internal services.
- [ ] Protect persistent volumes.
- [ ] Scan images for known vulnerabilities.
- [ ] Pin important dependency and image versions.
- [ ] Monitor container logs and resource usage.
- [ ] Back up persistent database data.

## 20. Key Takeaways

- Docker packages applications and dependencies into portable containers.
- Images are templates; containers are running instances of images.
- Dockerfiles define how images are built.
- Volumes preserve data beyond the container lifecycle.
- Docker networks enable communication between containers.
- Docker Compose simplifies multi-container development environments.
- Health checks and restart policies improve container management.
- Container security requires careful handling of images, permissions, secrets, and network access.

## 21. Introduction to Continuous Integration and Continuous Delivery

Continuous Integration (CI) and Continuous Delivery (CD) are software development practices that automate the process of validating, preparing, and delivering application changes.

They help teams release software more frequently and reliably.

### 21.1 What is Continuous Integration (CI)?

Continuous Integration is the practice of frequently integrating code changes into a shared repository and automatically validating those changes.

Whenever a developer pushes code or creates a pull request, an automated pipeline can:

1. Check out the source code.
2. Install dependencies.
3. Run code formatting or lint checks.
4. Run unit tests.
5. Run integration tests.
6. Build the application.
7. Report whether the changes passed.

The purpose is to identify problems early, before they reach production.

### 21.2 What is Continuous Delivery?

Continuous Delivery extends CI by ensuring that validated software is always in a deployable state.

After successful validation, the application can be packaged and prepared for deployment.

A human may still need to approve production deployment.

### 21.3 What is Continuous Deployment?

Continuous Deployment goes one step further.

Every change that passes the required automated checks can be deployed to production automatically.

| Practice | Main purpose |
|---|---|
| CI | Automatically validate code changes |
| Continuous Delivery | Keep software ready for release |
| Continuous Deployment | Automatically deploy approved changes that pass the pipeline |

### 21.4 CI/CD workflow

A typical workflow:

```text
Developer writes code
        |
        v
Push changes to GitHub
        |
        v
CI pipeline starts
        |
        v
Install dependencies
        |
        v
Run linting and tests
        |
        v
Build application
        |
        v
Validation successful?
       / \
     No   Yes
     |     |
     v     v
 Report   Prepare release
 failure      |
              v
       Deploy to staging
              |
              v
       Approval if needed
              |
              v
       Deploy to production
              |
              v
       Health checks
              |
              v
           Monitor
```

## 22. CI/CD Pipeline Fundamentals

A pipeline is a sequence of automated steps used to build, test, package, and deliver software.

### 22.1 Common pipeline stages

**Source**

Detects a new code change from a source repository.

**Build**

Installs dependencies and creates the application package.

**Test**

Runs automated tests to verify functionality.

**Security checks**

Scans dependencies, source code, and build artifacts for known security issues.

**Package**

Creates an artifact or container image that can be deployed.

**Release**

Identifies and prepares a version for deployment.

**Deploy**

Delivers the release to the target environment.

**Verify**

Checks application health and deployment status.

### 22.2 Pipeline triggers

A pipeline can run when:

- Code is pushed to a branch.
- A pull request is opened.
- A pull request is updated.
- A release is published.
- A scheduled workflow starts.
- A developer manually triggers it.

### 22.3 Pipeline artifacts

An artifact is an output produced by a pipeline.

Examples include:

- Compiled application files.
- ZIP deployment packages.
- Docker images.
- Test reports.
- Code coverage reports.
- Build metadata.

Artifacts can be stored and reused in later pipeline stages.

### 22.4 Why build once and promote?

Ideally, the same tested artifact should be promoted through staging and production.

For example:

```text
Build version 1.4.0
       |
       v
Test version 1.4.0
       |
       v
Deploy version 1.4.0 to staging
       |
       v
Approve version 1.4.0
       |
       v
Deploy version 1.4.0 to production
```

This reduces the possibility of deploying a different build from the one that was tested.

## 23. GitHub Actions Fundamentals

GitHub Actions is a GitHub automation platform used to run workflows for software repositories.

It can automate:

- Testing.
- Linting.
- Building.
- Security checks.
- Deployment.
- Release creation.
- Scheduled maintenance tasks.

Official documentation:

https://docs.github.com/en/actions

### 23.1 Important GitHub Actions concepts

| Concept | Meaning |
|---|---|
| Workflow | Automated process defined in YAML |
| Event | Activity that triggers a workflow |
| Job | Group of steps executed on a runner |
| Step | Individual action or command |
| Runner | Machine that executes a job |
| Action | Reusable automation component |
| Secret | Protected value used by a workflow |

### 23.2 Workflow directory

GitHub Actions workflow files are stored inside:

```text
.github/
└── workflows/
    ├── ci.yml
    └── deploy.yml
```

Create the directory if it does not already exist.

### 23.3 Basic workflow structure

```yaml
name: CI Pipeline

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Display message
        run: echo "CI pipeline started"
```

Explanation:

- `name` defines the workflow name.
- `on` specifies trigger events.
- `jobs` defines the jobs to execute.
- `runs-on` selects the runner environment.
- `steps` defines the operations.
- `uses` runs a reusable action.
- `run` executes a shell command.

For production workflows, use maintained action versions and review third-party actions before trusting them.

## 24. Creating a Node.js CI Pipeline

Let's create a practical CI workflow for a Node.js project.

### 24.1 Example project structure

```text
my-node-app/
├── src/
│   └── server.js
├── tests/
│   └── server.test.js
├── package.json
├── package-lock.json
└── .github/
    └── workflows/
        └── ci.yml
```

### 24.2 Configure package scripts

Example `package.json`:

```json
{
  "scripts": {
    "start": "node src/server.js",
    "test": "node --test"
  }
}
```

The built-in Node.js test runner is used here. Projects using Jest, Vitest, or another test framework should configure the appropriate test command.

### 24.3 Create the CI workflow

Create `.github/workflows/ci.yml`:

```yaml
name: Node.js CI

on:
  push:
    branches:
      - main
      - develop

  pull_request:
    branches:
      - main
      - develop

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test
```

### 24.4 Understand the workflow

When a developer pushes code to `main` or `develop`:

1. GitHub detects the push.
2. A runner starts.
3. The repository is checked out.
4. Node.js is configured.
5. Dependencies are installed.
6. Tests are executed.
7. The workflow reports success or failure.

Pull requests targeting the configured branches also trigger the workflow.

### 24.5 Add linting

If the project uses ESLint, add a lint script:

```json
{
  "scripts": {
    "lint": "eslint .",
    "test": "node --test"
  }
}
```

Then add this workflow step before testing:

```yaml
- name: Run linting
  run: npm run lint
```

The complete validation process now includes both code-quality checks and tests.

### 24.6 Test workflow results

After pushing the workflow file:

1. Open the GitHub repository.
2. Select the Actions tab.
3. Open the Node.js CI workflow.
4. Select the latest run.
5. Inspect individual job steps.
6. Review error logs if a step fails.

A failed workflow should be investigated before merging or releasing the affected changes.

## 25. Pipeline Configuration and Environment Variables

CI/CD workflows often require configuration values.

Examples:

- Application environment.
- API endpoints.
- Database connection strings.
- Cloud account identifiers.
- Deployment credentials.

### 25.1 Define non-sensitive variables

Example:

```yaml
env:
  NODE_ENV: test
```

A job can also define its own environment variables:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest

    env:
      NODE_ENV: test

    steps:
      - name: Display environment
        run: echo "Running in test environment"
```

### 25.2 Store secrets in GitHub

Never hardcode sensitive credentials in workflow files.

GitHub supports repository, environment, and organization secrets.

Example:

```yaml
- name: Deploy application
  env:
    DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
  run: ./scripts/deploy.sh
```

The secret must be configured in GitHub before this step can use it.

### 25.3 Protect production environments

GitHub environments can be configured with:

- Environment-specific secrets.
- Deployment protection rules.
- Required reviewers.
- Branch restrictions.
- Deployment history.

For example, production deployments can require approval before the deployment job proceeds.

### 25.4 Secret-handling checklist

- Never commit secrets to Git.
- Use GitHub Secrets for sensitive workflow values.
- Give credentials only the permissions they require.
- Rotate exposed or expired credentials.
- Avoid printing secrets in logs.
- Restrict access to production environments.
- Use short-lived credentials where supported.

## 26. Building and Packaging Applications

A build process prepares source code for execution or deployment.

The exact build process depends on the technology.

### 26.1 Node.js backend build

A basic Node.js application may not require compilation.

Its deployment package may include:

- Application source files.
- `package.json`.
- `package-lock.json`.
- Production dependencies.
- Required configuration templates.

### 26.2 TypeScript build

TypeScript projects commonly compile source code into JavaScript.

Example:

```json
{
  "scripts": {
    "build": "tsc",
    "start": "node dist/server.js"
  }
}
```

Build:

```bash
npm run build
```

This may generate:

```text
dist/
├── server.js
└── ...
```

The actual output depends on the TypeScript configuration.

### 26.3 Frontend build

Frontend applications commonly generate static assets or production bundles.

Example:

```bash
npm run build
```

Possible output:

```text
dist/
├── index.html
├── assets/
└── ...
```

Frameworks may use different output directories and deployment requirements.

### 26.4 Build validation checklist

- [ ] Dependencies install successfully.
- [ ] Lockfile is committed.
- [ ] Linting passes.
- [ ] Automated tests pass.
- [ ] Build completes successfully.
- [ ] Required assets are generated.
- [ ] Secrets are excluded.
- [ ] Build output is appropriate for deployment.
- [ ] Application startup command is documented.

## 27. Release Management and Versioning

Release management is the process of preparing, approving, identifying, and delivering software versions.

It helps teams understand exactly what was delivered and when.

### 27.1 Semantic Versioning

Semantic Versioning commonly follows:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
2.5.3
```

| Component | Meaning |
|---|---|
| MAJOR | Incompatible API or functionality changes |
| MINOR | Backward-compatible functionality additions |
| PATCH | Backward-compatible bug fixes |

Examples:

- `1.0.0` — Initial stable release.
- `1.1.0` — New backward-compatible feature.
- `1.1.1` — Bug fix.
- `2.0.0` — Breaking change.

Official specification:

https://semver.org/

### 27.2 Git tags

Git tags identify important points in repository history, often releases.

Create a tag:

```bash
git tag v1.0.0
```

Push the tag:

```bash
git push origin v1.0.0
```

List tags:

```bash
git tag
```

### 27.3 Release notes

Release notes explain what changed in a version.

Example:

```markdown
# Release v1.2.0

## Added
- Added user profile API.
- Added password reset functionality.

## Changed
- Improved API response validation.

## Fixed
- Fixed pagination issue.

## Security
- Updated vulnerable dependencies.
```

### 27.4 Release checklist

- [ ] All required pull requests are merged.
- [ ] CI pipeline passes.
- [ ] Regression tests pass.
- [ ] Security checks are reviewed.
- [ ] Database migrations are prepared.
- [ ] Release version is assigned.
- [ ] Release notes are written.
- [ ] Deployment plan is reviewed.
- [ ] Rollback plan is prepared.
- [ ] Relevant stakeholders are informed.

## 28. Deployment Strategies

A deployment strategy describes how a new application version is delivered to users.

The right strategy depends on system architecture, availability requirements, infrastructure, and risk.

### 28.1 Recreate deployment

The existing application is stopped and replaced with the new version.

```text
Stop old version
       |
       v
Start new version
```

Advantages:

- Simple to understand.
- Straightforward for smaller applications.

Limitations:

- May cause downtime.
- Failure can affect all users.

### 28.2 Rolling deployment

The new version gradually replaces existing instances.

```text
Instance 1: Old → New
Instance 2: Old → New
Instance 3: Old → New
```

Advantages:

- Gradual rollout.
- Can maintain service availability.

Limitations:

- Old and new versions may run simultaneously.
- Requires compatibility between versions.

### 28.3 Blue-green deployment

Two production-like environments are maintained:

- Blue: current version.
- Green: new version.

The new version is deployed and tested in the inactive environment. Traffic is then switched to it.

```text
             Load Balancer
                   |
             Traffic Switch
               /       \
          Blue           Green
        Old Version    New Version
```

Advantages:

- Fast traffic switching.
- Easier rollback by switching traffic back.
- New version can be verified before switching.

Limitations:

- Requires additional infrastructure.
- Database compatibility needs careful planning.

### 28.4 Canary deployment

A new version is released to a small percentage of users first.

Example:

```text
5% users   → New version
95% users  → Existing version
```

If monitoring indicates acceptable performance, the rollout can gradually expand.

Advantages:

- Limits initial exposure.
- Helps detect issues before a full rollout.

Limitations:

- Requires traffic control and monitoring.
- Adds deployment complexity.

### 28.5 Feature flags

Feature flags allow functionality to be enabled or disabled without necessarily deploying a new application version.

Example:

```javascript
const newDashboardEnabled =
  process.env.NEW_DASHBOARD_ENABLED === "true";

if (newDashboardEnabled) {
  // Serve the new dashboard experience.
} else {
  // Serve the existing dashboard experience.
}
```

Feature flags are useful for gradual releases, experiments, and emergency feature disabling.

They should be managed carefully and removed when no longer needed.

## 29. Rollback and Recovery Planning

A rollback returns an application to a previously working version or configuration.

A recovery plan defines how a system will be restored after a failure.

### 29.1 Common reasons for rollback

- Application crashes after deployment.
- Critical API errors appear.
- Database operations fail.
- Performance becomes unacceptable.
- A security issue is discovered.
- Important user workflows stop working.

### 29.2 Basic rollback process

1. Detect and confirm the deployment issue.
2. Assess user and business impact.
3. Stop or pause the rollout.
4. Restore the last known-good application version.
5. Verify application health.
6. Confirm critical user workflows.
7. Communicate the incident.
8. Investigate the root cause.

### 29.3 Database migration considerations

Application rollback does not automatically reverse database changes.

For example, a new release may add a required database column or change a data structure.

Use backward-compatible migration strategies where possible:

1. Add new fields without immediately removing old ones.
2. Deploy application code that supports both structures.
3. Migrate existing data.
4. Verify the new implementation.
5. Remove obsolete fields in a later release.

Never assume that restoring the previous application version is sufficient to reverse every database change.

## 30. Practical Node.js CI Workflow Checklist

For a Node.js project, a useful CI pipeline can include:

```text
Code Push
   |
   v
Checkout Repository
   |
   v
Setup Node.js
   |
   v
Install Dependencies
   |
   v
Run ESLint
   |
   v
Run Unit Tests
   |
   v
Run Integration Tests
   |
   v
Build Application
   |
   v
Security and Dependency Checks
   |
   v
Generate Build Artifact
   |
   v
Report Pipeline Result
```

Before enabling automatic production deployment, confirm:

- [ ] Branch protection is configured.
- [ ] Pull requests require appropriate reviews.
- [ ] CI checks are required before merging.
- [ ] Secrets are stored securely.
- [ ] Production deployment permissions are restricted.
- [ ] Database migrations are reviewed.
- [ ] Health checks are available.
- [ ] Rollback procedures are documented.
- [ ] Deployment results are monitored.

## 31. Common CI/CD Mistakes

Avoid these common mistakes:

1. Deploying code without automated tests.
2. Storing secrets in workflow files.
3. Using different build artifacts for testing and production.
4. Allowing unreviewed changes to reach production.
5. Ignoring failed pipeline steps.
6. Deploying without health checks.
7. Using untrusted third-party actions.
8. Giving deployment credentials excessive permissions.
9. Ignoring database migration compatibility.
10. Having no rollback strategy.
11. Running production deployments without appropriate approvals.
12. Failing to maintain release notes and version history.

## 32. CI/CD and Release Management Checklist

- [ ] Define the CI/CD strategy.
- [ ] Select pipeline triggers.
- [ ] Configure automated dependency installation.
- [ ] Add linting and code-quality checks.
- [ ] Add unit and integration tests.
- [ ] Configure build steps.
- [ ] Store artifacts.
- [ ] Protect secrets.
- [ ] Configure staging and production environments.
- [ ] Add deployment approvals where required.
- [ ] Define versioning and release conventions.
- [ ] Prepare release notes.
- [ ] Select an appropriate deployment strategy.
- [ ] Document rollback and recovery procedures.
- [ ] Monitor deployments.

## 33. Key Takeaways

- CI continuously validates code changes.
- Continuous Delivery keeps software ready for release.
- Continuous Deployment automatically releases validated changes.
- GitHub Actions can automate testing, building, and deployment.
- Pipeline stages should be repeatable and observable.
- Build artifacts should be tested before promotion.
- Semantic Versioning helps communicate software changes.
- Rolling, blue-green, canary, and recreate deployments have different trade-offs.
- Rollback planning must account for database changes.
- Production deployment should be controlled, monitored, and recoverable.

## 34. Introduction to Nginx

Nginx is a high-performance web server that can also work as a reverse proxy, load balancer, and HTTP cache.

It is commonly used in production environments to manage incoming web traffic.

### 34.1 What is a web server?

A web server receives HTTP requests and returns responses to clients.

It can serve:

- HTML pages.
- CSS files.
- JavaScript files.
- Images and other static assets.
- Responses from backend applications.

### 34.2 What is a reverse proxy?

A reverse proxy receives requests from clients and forwards them to backend servers.

Instead of exposing the backend application directly, users communicate with the reverse proxy.

Example:

```text
          Browser
              |
              v
         Internet
              |
              v
           Nginx
              |
              v
       Node.js API
              |
              v
           Database
```

### 34.3 Why use Nginx?

- Handles incoming HTTP and HTTPS requests.
- Routes requests to backend applications.
- Serves static files efficiently.
- Supports load balancing.
- Provides SSL/TLS termination.
- Can help manage request sizes and timeouts.
- Hides internal application ports from direct public access.

## 35. Installing and Managing Nginx

On Ubuntu:

```bash
sudo apt update
sudo apt install nginx
```

Check service status:

```bash
sudo systemctl status nginx
```

Start Nginx:

```bash
sudo systemctl start nginx
```

Enable it at startup:

```bash
sudo systemctl enable nginx
```

Restart it:

```bash
sudo systemctl restart nginx
```

Check its version:

```bash
nginx -v
```

Check configuration syntax:

```bash
sudo nginx -t
```

Reload configuration without a full restart:

```bash
sudo systemctl reload nginx
```

## 36. Configuring Nginx as a Reverse Proxy

Assume a Node.js application runs on:

```text
http://127.0.0.1:5000
```

We want users to access it through:

```text
https://api.example.com
```

### 36.1 Create an Nginx configuration

On Ubuntu, create:

```bash
sudo nano /etc/nginx/sites-available/my-api
```

Add:

```nginx
server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://127.0.0.1:5000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 36.2 Enable the configuration

```bash
sudo ln -s /etc/nginx/sites-available/my-api /etc/nginx/sites-enabled/
```

Test the configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

### 36.3 Understand the configuration

| Directive | Purpose |
|---|---|
| `listen` | Defines the listening port |
| `server_name` | Defines the domain name |
| `location` | Matches a request path |
| `proxy_pass` | Forwards requests to the backend |
| `proxy_set_header` | Passes request information to the backend |

This configuration assumes DNS for `api.example.com` points to the server and that the backend is running.

## 37. Nginx Load Balancing

Load balancing distributes incoming requests across multiple backend instances.

It can improve capacity and availability.

### 37.1 Example architecture

```text
              Users
                 |
                 v
               Nginx
                 |
        -------------------
        |        |        |
        v        v        v
      API 1    API 2    API 3
```

### 37.2 Configure upstream servers

Example:

```nginx
upstream node_backend {
    server 127.0.0.1:5001;
    server 127.0.0.1:5002;
    server 127.0.0.1:5003;
}

server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://node_backend;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Nginx distributes requests across the configured servers using its default load-balancing method.

### 37.3 Load-balancing methods

- Round robin — distributes requests across servers in sequence.
- Least connections — sends requests to the server with fewer active connections.
- IP hash — uses the client IP address to select a server.

Choose the method according to application requirements.

### 37.4 Important considerations

- Backend instances should be monitored.
- Session handling should support multiple instances.
- Shared data should not depend on one instance's local memory.
- WebSocket connections require appropriate proxy configuration.
- Database connections and resource limits must be considered.

## 38. Nginx and WebSocket Proxying

Applications using Socket.IO or WebSockets need proxy configuration that supports connection upgrades.

Example:

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    '' close;
}

server {
    listen 80;
    server_name api.example.com;

    location /socket.io/ {
        proxy_pass http://127.0.0.1:5000;

        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;

        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }

    location / {
        proxy_pass http://127.0.0.1:5000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

The timeout values are examples. Configure them according to the application's connection and infrastructure requirements.

For Socket.IO deployments using multiple backend instances, connection routing and shared event coordination may also be required.

## 39. PM2 Process Management for Node.js

PM2 is a process manager commonly used to run Node.js applications in production.

It helps keep applications running, manage logs, restart failed processes, and operate multiple instances.

### 39.1 Install PM2

```bash
npm install -g pm2
```

Verify installation:

```bash
pm2 --version
```

### 39.2 Start a Node.js application

```bash
pm2 start app.js
```

Assign a process name:

```bash
pm2 start app.js --name my-api
```

### 39.3 List running applications

```bash
pm2 list
```

### 39.4 View application logs

```bash
pm2 logs
```

View logs for a specific application:

```bash
pm2 logs my-api
```

### 39.5 Restart an application

```bash
pm2 restart my-api
```

### 39.6 Stop an application

```bash
pm2 stop my-api
```

### 39.7 Delete an application from PM2

```bash
pm2 delete my-api
```

### 39.8 Monitor applications

```bash
pm2 monit
```

This provides a live view of process and resource usage.

## 40. PM2 Cluster Mode

Cluster mode allows a Node.js application to run multiple instances that can share incoming connections through PM2's process management.

This can help use multiple CPU cores.

Example:

```bash
pm2 start app.js -i max --name my-api
```

The `max` option requests instances based on available CPU cores.

A fixed number can also be specified:

```bash
pm2 start app.js -i 2 --name my-api
```

### 40.1 Important cluster-mode considerations

- Applications should be stateless where possible.
- In-memory sessions may not work correctly across instances.
- Use shared storage such as Redis when shared state is needed.
- Database connection limits must be considered.
- Background jobs must avoid accidental duplicate execution.
- WebSocket applications may require shared coordination or suitable routing.

### 40.2 Save the PM2 process list

```bash
pm2 save
```

Configure startup integration:

```bash
pm2 startup
```

PM2 displays a command that must be executed with the appropriate permissions.

After completing that command, save the process list again:

```bash
pm2 save
```

This helps restore configured applications after a server reboot.

## 41. PM2 Ecosystem Configuration

For larger applications, define process settings in an ecosystem configuration file.

Create:

```text
ecosystem.config.cjs
```

Example:

```javascript
module.exports = {
  apps: [
    {
      name: "my-api",
      script: "./src/server.js",
      instances: 2,
      exec_mode: "cluster",
      autorestart: true,
      watch: false,
      max_memory_restart: "500M",
      env: {
        NODE_ENV: "development"
      },
      env_production: {
        NODE_ENV: "production"
      }
    }
  ]
};
```

Start the application:

```bash
pm2 start ecosystem.config.cjs --env production
```

The configuration above is an example. Memory limits and instance counts should be selected according to available server resources and application behavior.

## 42. SSL/TLS and HTTPS

SSL and TLS are cryptographic protocols used to secure communication.

Modern HTTPS uses TLS.

### 42.1 Why HTTPS is important

HTTPS provides:

- Encryption of data in transit.
- Server identity verification.
- Protection against many network interception and modification attacks.
- Secure browser communication.

It is essential for login systems, payment flows, APIs, and websites handling user information.

### 42.2 What is an SSL/TLS certificate?

A TLS certificate associates a domain name with a public key and contains information used to authenticate the server.

Certificates are issued by trusted Certificate Authorities (CAs).

### 42.3 Let's Encrypt

Let's Encrypt is a Certificate Authority that provides free TLS certificates.

Website:

https://letsencrypt.org/

### 42.4 Install Certbot on Ubuntu

Follow the current Certbot installation instructions for the operating system and Nginx setup:

https://certbot.eff.org/

A common Ubuntu installation uses:

```bash
sudo apt update
sudo apt install certbot python3-certbot-nginx
```

### 42.5 Obtain a certificate

After configuring DNS and Nginx:

```bash
sudo certbot --nginx -d example.com -d www.example.com
```

Certbot can configure HTTPS for the selected Nginx server block.

### 42.6 Test certificate renewal

```bash
sudo certbot renew --dry-run
```

Certificates have limited validity periods, so automated renewal must be configured and monitored.

### 42.7 HTTPS deployment checklist

- [ ] DNS points to the correct server.
- [ ] Required HTTP and HTTPS ports are reachable.
- [ ] A valid certificate is installed.
- [ ] HTTPS is configured correctly.
- [ ] HTTP redirects to HTTPS where appropriate.
- [ ] Certificate renewal is configured.
- [ ] No sensitive data is transmitted over insecure connections.
- [ ] Application cookies use appropriate security attributes.

## 43. Cloud Deployment Fundamentals

Cloud deployment means running applications using computing resources provided by a cloud platform.

Cloud providers offer infrastructure and managed services that help teams deploy and operate applications.

### 43.1 Common cloud platforms

- Amazon Web Services (AWS).
- Microsoft Azure.
- Google Cloud Platform (GCP).

### 43.2 Common cloud services

| Service category | Purpose |
|---|---|
| Compute | Runs application workloads |
| Storage | Stores files and backups |
| Database | Provides managed database services |
| Networking | Connects application components |
| Load balancing | Distributes incoming traffic |
| Monitoring | Collects logs and metrics |
| Identity and access management | Controls permissions |
| CDN | Distributes content closer to users |

### 43.3 Example AWS architecture

A Node.js application might use:

```text
              Users
                 |
                 v
             Route 53
                 |
                 v
          Load Balancer
                 |
                 v
          EC2 Instances
                 |
          ----------------
          |              |
          v              v
      MongoDB        Redis Cache
      or RDS
          |
          v
       S3 Storage
```

This is an illustrative architecture. Actual designs depend on database selection, traffic, security requirements, and service availability.

### 43.4 Deploying to a virtual machine

A basic virtual-machine deployment process:

1. Provision a server.
2. Configure network access.
3. Install the operating system updates.
4. Create a restricted deployment user.
5. Install the required runtime.
6. Configure environment variables and secrets.
7. Deploy application files or a container image.
8. Install dependencies or pull the image.
9. Start the application.
10. Configure Nginx or another reverse proxy.
11. Enable HTTPS.
12. Configure monitoring and backups.
13. Verify application health.

### 43.5 Managed application platforms

Managed platforms simplify deployment by handling some infrastructure responsibilities.

They may provide:

- Automated builds.
- Application hosting.
- Scaling.
- HTTPS.
- Deployment previews.
- Logging.
- Runtime management.

The platform's capabilities and limitations should be reviewed before choosing it.

## 44. Infrastructure as Code (IaC)

Infrastructure as Code is the practice of defining and managing infrastructure using machine-readable configuration files.

Instead of manually creating every resource, teams describe the desired infrastructure in code.

### 44.1 Why use IaC?

- Repeatable infrastructure creation.
- Version-controlled configuration.
- Easier environment replication.
- Reduced manual configuration errors.
- Better infrastructure reviews.
- More predictable changes.

### 44.2 Common IaC tools

| Tool | Main purpose |
|---|---|
| Terraform | Infrastructure provisioning |
| OpenTofu | Open-source infrastructure provisioning |
| AWS CloudFormation | AWS infrastructure management |
| Pulumi | Infrastructure using general-purpose programming languages |
| Ansible | Configuration management and automation |

### 44.3 Terraform example

A simple AWS provider and resource configuration:

```hcl
terraform {
  required_providers {
    aws = {
      source = "hashicorp/aws"
    }
  }
}

provider "aws" {
  region = "ap-south-1"
}

resource "aws_s3_bucket" "app_storage" {
  bucket = "my-example-app-storage-12345"
}
```

The bucket name must be globally unique.

Initialize Terraform:

```bash
terraform init
```

Validate configuration:

```bash
terraform validate
```

Preview changes:

```bash
terraform plan
```

Apply changes:

```bash
terraform apply
```

Destroy resources defined in the configuration:

```bash
terraform destroy
```

**Warning:** These commands can create or delete real cloud resources and incur charges. Review the execution plan and confirm the target account before applying changes.

### 44.4 IaC best practices

- Keep infrastructure configuration in version control.
- Review infrastructure changes before applying them.
- Protect state files.
- Use remote state storage with appropriate locking where supported.
- Never commit cloud credentials.
- Separate environments appropriately.
- Apply least-privilege access.
- Document infrastructure dependencies.
- Review resource costs.
- Test changes before production rollout.

## 45. Deployment Monitoring and Verification

A deployment is not complete simply because the deployment command succeeds.

The application must be checked after release.

### 45.1 Post-deployment verification

Check:

- Application process status.
- HTTP health endpoint.
- API availability.
- Database connectivity.
- Authentication and authorization.
- Critical user workflows.
- Error rates.
- Response times.
- Resource usage.
- External integrations.

### 45.2 Example health endpoint

A Node.js application can expose a health endpoint:

```javascript
app.get("/health", (req, res) => {
  res.status(200).json({
    status: "ok",
    timestamp: new Date().toISOString()
  });
});
```

This is a basic liveness-style check.

A separate readiness check can verify whether the application is ready to serve requests, including required dependencies where appropriate.

Avoid exposing sensitive internal information through public health endpoints.

### 45.3 Deployment verification commands

Check Nginx:

```bash
sudo systemctl status nginx
```

Check PM2:

```bash
pm2 list
```

Check application logs:

```bash
pm2 logs my-api
```

Check listening ports:

```bash
sudo ss -tulnp
```

Test the endpoint:

```bash
curl -i https://api.example.com/health
```

## 46. Common Production Deployment Mistakes

Avoid these mistakes:

1. Deploying without testing.
2. Exposing internal application ports unnecessarily.
3. Running applications with excessive privileges.
4. Committing production secrets.
5. Forgetting to configure HTTPS.
6. Ignoring firewall rules.
7. Running multiple instances with incompatible in-memory state.
8. Forgetting database backups.
9. Ignoring log rotation and disk usage.
10. Deploying incompatible database migrations.
11. Failing to configure automatic process recovery.
12. Not testing after deployment.
13. Failing to document rollback steps.
14. Ignoring resource limits and cloud costs.
15. Allowing unrestricted SSH access.

## 47. Complete DevOps and Deployment Checklist

### Infrastructure

- [ ] Hosting requirements are documented.
- [ ] Server resources are sufficient.
- [ ] Operating system is supported and updated.
- [ ] Restricted administrative access is configured.
- [ ] Firewall rules are reviewed.
- [ ] DNS records are correct.
- [ ] Storage and backup requirements are planned.

### Application

- [ ] Production dependencies are installed.
- [ ] Environment variables are configured.
- [ ] Secrets are protected.
- [ ] Application runs with appropriate permissions.
- [ ] Health endpoints are available.
- [ ] Process management is configured.
- [ ] Logs are accessible and managed.

### Reverse proxy and networking

- [ ] Nginx or an equivalent reverse proxy is configured.
- [ ] Internal application ports are not unnecessarily public.
- [ ] Proxy headers are configured.
- [ ] WebSocket routing works where required.
- [ ] HTTPS is enabled.
- [ ] TLS certificate renewal is configured.

### CI/CD

- [ ] Automated tests pass.
- [ ] Build artifacts are validated.
- [ ] Deployment permissions are restricted.
- [ ] Production approvals are configured where appropriate.
- [ ] Rollback procedures are documented.
- [ ] Deployment results are verified.

### Production operations

- [ ] Monitoring is enabled.
- [ ] Error logs are reviewed.
- [ ] Resource usage is monitored.
- [ ] Database backups are configured.
- [ ] Recovery procedures are documented.
- [ ] Security updates are planned.
- [ ] Cloud costs are reviewed.

## 48. Final Recommendations

A reliable deployment process should be secure, repeatable, observable, and recoverable.

Start with the fundamentals:

1. Understand Linux, networking, and server administration.
2. Use Docker when containerization benefits the project.
3. Automate testing and builds with CI/CD.
4. Use Nginx or an equivalent reverse proxy where appropriate.
5. Use a process manager or suitable runtime platform for application management.
6. Enable HTTPS.
7. Protect secrets and infrastructure credentials.
8. Monitor applications after deployment.
9. Back up important data.
10. Maintain a tested recovery and rollback process.

Do not introduce every DevOps tool into every project. Choose tools based on project requirements, operational complexity, team skills, and cost.
