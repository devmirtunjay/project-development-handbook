# 07. Repository and Local Development Setup

## 1. Introduction

A well-organized repository and properly configured development environment make software projects easier to build, test, maintain, and collaborate on.

Before writing application code, developers should understand how to:

- Organize project files and directories.
- Use Git for version control.
- Host and manage repositories on GitHub or similar platforms.
- Configure a local development environment.
- Manage dependencies and environment variables.
- Follow consistent coding and collaboration practices.

This chapter explains these practices using technology-independent concepts and practical Node.js examples.

## 2. What Is a Repository?

A repository is a location where a project's source code, documentation, configuration, and version history are maintained.

A repository typically contains:

- Application source code.
- Configuration files.
- Documentation.
- Automated tests.
- Dependency definitions.
- Version control history.
- Collaboration guidelines.

### 2.1 Types of repositories

**Local repository**

A repository stored on a developer's computer.

**Remote repository**

A repository hosted on a platform such as GitHub, GitLab, or Bitbucket.

**Public repository**

A repository that anyone can view, subject to its license and platform settings.

**Private repository**

A repository whose access is restricted to authorized users.

### 2.2 Repository hosting platforms

Common platforms include:

| Platform | Purpose |
|---|---|
| GitHub | Code hosting, collaboration, CI/CD, project management |
| GitLab | Code hosting, DevOps, CI/CD |
| Bitbucket | Code hosting and team collaboration |
| Azure Repos | Source control and enterprise development |

Choose a platform based on team requirements, integrations, access control, and workflow.

## 3. What Is Git?

Git is a distributed version control system used to track changes in source code.

It helps developers:

- Track changes over time.
- Restore previous versions.
- Work on separate features.
- Collaborate without directly overwriting each other's work.
- Review changes before merging them.
- Maintain a history of project development.

### 3.1 Install Git

Download Git from:

https://git-scm.com/

Verify the installation:

```bash
git --version
```

Configure your identity:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Check your configuration:

```bash
git config --global --list
```

Use an email address associated with your Git hosting account when appropriate.

## 4. Understanding the Git Workflow

Git commonly uses three areas:

1. Working directory
2. Staging area
3. Repository history

### 4.1 Working directory

The working directory contains the files you create or modify.

### 4.2 Staging area

The staging area contains changes selected for the next commit.

### 4.3 Repository history

A commit records a snapshot of the staged changes.

Typical workflow:

```text
Modify files
    |
    v
Working Directory
    |
    | git add
    v
Staging Area
    |
    | git commit
    v
Local Repository
    |
    | git push
    v
Remote Repository
```

## 5. Essential Git Commands

### 5.1 Initialize a repository

```bash
git init
```

Creates a new local Git repository in the current directory.

### 5.2 Check repository status

```bash
git status
```

Displays modified, staged, and untracked files.

### 5.3 Add files to staging

Add a specific file:

```bash
git add README.md
```

Add all changes in the current directory:

```bash
git add .
```

Review staged changes before committing:

```bash
git diff --staged
```

### 5.4 Commit changes

```bash
git commit -m "feat: add user authentication"
```

A commit records staged changes with a descriptive message.

### 5.5 View commit history

```bash
git log
```

Compact history:

```bash
git log --oneline
```

### 5.6 View file changes

Unstaged changes:

```bash
git diff
```

Staged changes:

```bash
git diff --staged
```

### 5.7 Rename or remove tracked files

Rename:

```bash
git mv old-name.js new-name.js
```

Remove a tracked file:

```bash
git rm old-file.js
```

### 5.8 Undo changes carefully

Discard unstaged changes in a file:

```bash
git restore filename.js
```

Unstage a file without discarding its changes:

```bash
git restore --staged filename.js
```

These commands can discard or alter work. Review the status and diffs before using them.

## 6. Creating and Connecting a Remote Repository

A remote repository allows developers to share code and collaborate.

### 6.1 Create a repository

On GitHub:

1. Sign in to GitHub.
2. Select **New repository**.
3. Enter a repository name.
4. Add a description.
5. Choose public or private visibility.
6. Create the repository.

### 6.2 Connect a local repository

Add the remote URL:

```bash
git remote add origin https://github.com/username/project-name.git
```

Verify the remote:

```bash
git remote -v
```

### 6.3 Push the project

Set the main branch:

```bash
git branch -M main
```

Push the code:

```bash
git push -u origin main
```

The `-u` option establishes the upstream tracking relationship for future pushes.

### 6.4 Clone an existing repository

```bash
git clone https://github.com/username/project-name.git
```

Move into the project directory:

```bash
cd project-name
```

### 6.5 Pull remote changes

```bash
git pull
```

Pull retrieves remote changes and integrates them into the current branch.

Before pulling, commit or safely store your local changes to avoid unnecessary conflicts.

## 7. Understanding Branches

A branch is an independent line of development.

Branches allow developers to work on features or fixes without directly changing the main development line.

Common branch names:

| Branch | Purpose |
|---|---|
| main | Stable production-ready code |
| develop | Integration branch, when the team uses one |
| feature/* | New functionality |
| bugfix/* | Bug fixes |
| hotfix/* | Urgent production fixes |
| release/* | Release preparation |

### 7.1 Create a branch

```bash
git branch feature/user-authentication
```

### 7.2 Switch branches

```bash
git switch feature/user-authentication
```

Create and switch in one command:

```bash
git switch -c feature/user-authentication
```

### 7.3 List branches

```bash
git branch
```

List local and remote branches:

```bash
git branch -a
```

### 7.4 Merge a branch

Switch to the target branch:

```bash
git switch main
```

Merge the feature:

```bash
git merge feature/user-authentication
```

### 7.5 Delete a branch

Delete a merged local branch:

```bash
git branch -d feature/user-authentication
```

Delete a remote branch:

```bash
git push origin --delete feature/user-authentication
```

Only delete branches when their work is no longer needed.

## 8. Writing Good Commit Messages

Commit messages should explain what changed and why.

A commonly used convention is Conventional Commits.

Format:

```text
type(scope): description
```

Examples:

```text
feat(auth): add JWT authentication
fix(api): handle missing user records
docs(readme): update installation instructions
refactor(user): simplify validation logic
test(auth): add login endpoint tests
chore(deps): update dependencies
```

Common commit types:

| Type | Meaning |
|---|---|
| feat | New feature |
| fix | Bug fix |
| docs | Documentation changes |
| refactor | Code restructuring without intended behavior changes |
| test | Test-related changes |
| chore | Maintenance tasks |
| perf | Performance improvement |
| ci | CI/CD configuration changes |

### Commit message checklist

- Keep the message short and meaningful.
- Describe the actual change.
- Use consistent naming conventions.
- Avoid messages such as `update`, `changes`, or `final`.
- Do not combine unrelated changes into one commit.

## 9. Repository Setup Checklist

Before beginning development, verify:

- [ ] A repository has been created.
- [ ] Repository visibility is configured correctly.
- [ ] Git is installed.
- [ ] Git username and email are configured.
- [ ] Local repository is initialized or cloned.
- [ ] Remote repository is connected.
- [ ] Main branch naming is consistent.
- [ ] Branching conventions are documented.
- [ ] Commit message conventions are defined.
- [ ] README documentation exists.
- [ ] Sensitive files will not be committed.

## 10. Organizing Project Directories

A clear directory structure makes a project easier to understand, navigate, test, and maintain.

There is no single directory structure suitable for every project. Choose one based on project size, architecture, framework, and team requirements.

### 10.1 Common project structure

A general software project may look like this:

```text
my-project/
├── src/
│   ├── components/
│   ├── services/
│   ├── utils/
│   └── config/
├── tests/
├── docs/
├── scripts/
├── public/
├── .gitignore
├── README.md
├── LICENSE
└── package.json
```

Directory responsibilities:

| Directory | Purpose |
|---|---|
| src | Application source code |
| components | Reusable UI or application components |
| services | Business or integration services |
| utils | Reusable helper functions |
| config | Application configuration |
| tests | Automated tests |
| docs | Project documentation |
| scripts | Automation and maintenance scripts |
| public | Static assets served directly |

Not every project needs every directory.

### 10.2 Example Node.js backend structure

```text
backend/
├── src/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── repositories/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   ├── app.js
│   └── server.js
├── tests/
├── scripts/
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

Responsibilities:

- `config`: Database and application configuration.
- `controllers`: Handle incoming requests and responses.
- `middleware`: Authentication, validation, logging, and other request processing.
- `models`: Database schemas or data models.
- `repositories`: Database access operations.
- `routes`: API endpoint definitions.
- `services`: Business logic.
- `utils`: Shared helper functions.
- `app.js`: Application configuration and middleware registration.
- `server.js`: Starts the HTTP server.

### 10.3 Avoid unnecessary complexity

For a small project, a simple structure may be sufficient:

```text
src/
├── routes/
├── controllers/
├── services/
└── app.js
```

Add more directories when the project genuinely needs them.

Avoid creating empty folders or unnecessary abstraction layers simply to make a project look sophisticated.

## 11. Understanding the `.gitignore` File

The `.gitignore` file tells Git which untracked files and directories it should ignore.

It helps prevent temporary files, generated output, local configuration, and sensitive information from entering the repository.

### 11.1 Create a `.gitignore` file

Create a file named:

```text
.gitignore
```

Example for a Node.js project:

```gitignore
# Dependencies
node_modules/

# Environment variables
.env
.env.*
!.env.example

# Logs
logs/
*.log
npm-debug.log*

# Build output
dist/
build/
.next/
coverage/

# Operating system files
.DS_Store
Thumbs.db

# Editor configuration
.vscode/
.idea/

# Temporary files
tmp/
temp/

# Runtime files
*.pid
```

Adapt this file to your project. Some teams intentionally commit shared editor settings or other configuration files.

### 11.2 Why ignore environment files?

Environment files often contain:

- Database credentials.
- API keys.
- Access tokens.
- Email service credentials.
- Cloud provider secrets.
- Application-specific private configuration.

These values should not be exposed in a public repository.

### 11.3 Create an environment example file

Instead of committing the real `.env` file, provide a safe template.

Example `.env.example`:

```env
NODE_ENV=development
PORT=5000

DATABASE_URL=your_database_connection_string

JWT_SECRET=replace_with_a_local_secret

CLIENT_URL=http://localhost:3000
```

Document how developers should copy this file and provide their own local values.

### 11.4 Important: `.gitignore` does not remove tracked files

If a sensitive file was already committed, adding it to `.gitignore` does not remove it from Git history.

Stop tracking it:

```bash
git rm --cached .env
```

Then commit the change:

```bash
git add .gitignore
git commit -m "chore: stop tracking environment file"
```

If a secret was exposed, revoke or rotate it immediately. Removing a file from the latest commit does not erase it from previous Git history.

## 12. GitHub Collaboration Workflow

Most team projects use a structured workflow to manage changes.

A typical workflow:

1. Developer receives a task.
2. Developer updates the latest target branch.
3. Developer creates a feature branch.
4. Developer implements the change.
5. Developer runs tests and checks.
6. Developer pushes the branch.
7. Developer opens a pull request.
8. Team members review the changes.
9. Required updates are completed.
10. The pull request is merged.

### 12.1 Start with the latest code

```bash
git switch main
git pull origin main
```

### 12.2 Create a feature branch

```bash
git switch -c feature/add-user-profile
```

### 12.3 Implement the feature

Modify the required files.

Review your changes:

```bash
git status
git diff
```

Run the relevant tests and quality checks.

### 12.4 Commit your work

```bash
git add .
git commit -m "feat(user): add user profile"
```

### 12.5 Push the feature branch

```bash
git push -u origin feature/add-user-profile
```

### 12.6 Open a pull request

On GitHub:

1. Open the repository.
2. Select the option to create a pull request.
3. Select the correct base branch.
4. Select your feature branch.
5. Add a meaningful title.
6. Describe the changes.
7. Add testing information.
8. Submit the pull request.

## 13. Understanding Pull Requests

A pull request (PR) is a request to review and merge changes from one branch into another.

Pull requests support:

- Code review.
- Discussion.
- Automated testing.
- Quality checks.
- Change tracking.
- Collaboration.

### 13.1 What should a pull request contain?

A good pull request should explain:

**Summary**

What has changed?

**Reason**

Why is the change necessary?

**Implementation**

How was the change implemented?

**Testing**

Which tests or manual checks were performed?

**Screenshots**

For UI changes, provide screenshots when useful.

**Related issue**

Reference the relevant task or issue.

### 13.2 Example pull request description

```markdown
## Summary
Added user profile functionality.

## Changes
- Added profile API endpoint.
- Added profile service.
- Added request validation.
- Added automated tests.

## Testing
- Unit tests passed.
- API integration tests passed.
- Manually verified profile retrieval.

## Related Issue
Closes #42
```

## 14. Code Review Best Practices

Code review is the process of examining proposed changes before they are merged.

### 14.1 What reviewers should check

**Correctness**
- Does the implementation solve the intended problem?
- Are edge cases handled?

**Readability**
- Is the code understandable?
- Are names meaningful?

**Architecture**
- Does the change follow the project's architecture?
- Is responsibility separated appropriately?

**Security**
- Are sensitive values protected?
- Is user input validated?
- Are permissions enforced?

**Performance**
- Are there unnecessary database queries?
- Are expensive operations handled appropriately?

**Testing**
- Are relevant tests included?
- Do the tests cover important scenarios?

**Documentation**
- Are configuration or API changes documented?

### 14.2 How to give constructive feedback

Good review comments should:

- Identify the exact problem.
- Explain why it matters.
- Suggest a practical improvement.
- Remain respectful and specific.

Avoid personal criticism. Review the code, not the developer.

### 14.3 Pull request approval

Depending on repository rules, a pull request may require:

- One or more approvals.
- Successful automated checks.
- Resolution of review comments.
- Up-to-date branch changes.
- Passing security or quality checks.

Do not merge a pull request until the project's required conditions are satisfied.

## 15. Handling Merge Conflicts

A merge conflict occurs when Git cannot automatically combine changes.

For example, two developers may modify the same lines in the same file.

### 15.1 Identify conflicts

```bash
git status
```

Git identifies files that need conflict resolution.

### 15.2 Understand conflict markers

A conflicted file may contain:

```text
<<<<<<< HEAD
Current branch implementation
=======
Incoming branch implementation
>>>>>>> feature/new-feature
```

Meaning:

- `<<<<<<< HEAD`: Current branch changes.
- `=======`: Separates the two versions.
- `>>>>>>>`: Incoming branch changes.

### 15.3 Resolve the conflict

1. Open the conflicted file.
2. Review both implementations.
3. Decide which changes should remain.
4. Combine the changes if necessary.
5. Remove all conflict markers.
6. Test the resulting code.

Stage the resolved file:

```bash
git add filename.js
```

Complete the merge:

```bash
git commit
```

If you were resolving a rebase conflict, continue with:

```bash
git rebase --continue
```

### 15.4 Prevent unnecessary conflicts

- Pull recent changes regularly.
- Keep feature branches reasonably short-lived.
- Avoid modifying unrelated files.
- Communicate when multiple developers work on the same area.
- Make smaller, focused commits.

## 16. Understanding the Development Environment

A development environment is the collection of tools, software, configurations, and services required to build and run an application.

A typical development environment includes:

- Operating system.
- Programming language runtime.
- Package manager.
- Code editor or IDE.
- Version control system.
- Database.
- Development server.
- Testing tools.
- Environment variables.
- External services and APIs.

### 16.1 Common development environments

**Local environment**

Runs directly on a developer's computer.

**Virtual environment**

Uses an isolated environment to separate project dependencies and configuration.

**Containerized environment**

Uses containers such as Docker to provide consistent application environments.

**Cloud development environment**

Runs development tools and services on remote infrastructure.

### 16.2 Development environment checklist

Before development begins, confirm:

- Required tools are installed.
- Required versions are documented.
- Project dependencies can be installed.
- Environment variables are configured.
- Database connectivity works.
- The application starts successfully.
- Automated tests can run.

## 17. Choosing a Code Editor or IDE

A code editor or Integrated Development Environment (IDE) helps developers write, navigate, debug, and maintain code.

Popular options:

| Tool | Common use |
|---|---|
| Visual Studio Code | General-purpose development |
| WebStorm | JavaScript and TypeScript development |
| IntelliJ IDEA | Java and multi-language development |
| PyCharm | Python development |
| Visual Studio | .NET and C++ development |
| Android Studio | Android development |

### 17.1 Useful editor capabilities

Look for:

- Syntax highlighting.
- Code completion.
- Formatting.
- Linting.
- Integrated terminal.
- Debugging.
- Git integration.
- Extension support.
- Search and navigation.

### 17.2 VS Code extensions

Useful extensions for many development workflows include:

- ESLint.
- Prettier.
- GitLens.
- Docker.
- REST Client.
- EditorConfig for VS Code.

Install extensions based on project requirements rather than installing everything available.

### 17.3 Workspace settings

Projects can define shared editor settings through:

```text
.vscode/
└── settings.json
```

Example:

```json
{
  "editor.formatOnSave": true,
  "editor.tabSize": 2,
  "files.insertFinalNewline": true,
  "files.trimTrailingWhitespace": true
}
```

Share workspace settings when they benefit the team. Do not commit personal settings or machine-specific paths unnecessarily.

## 18. Installing the Required Runtime

A runtime provides the environment needed to execute an application.

Different technologies require different runtimes.

Examples:

| Technology | Runtime or execution environment |
|---|---|
| JavaScript (server-side) | Node.js |
| Python | Python interpreter |
| Java | JVM |
| .NET | .NET runtime |
| PHP | PHP runtime |
| Go | Go toolchain |

### 18.1 Install Node.js

Download Node.js from:

https://nodejs.org/

For most projects, choose a supported LTS version unless the project specifies another version.

Verify installation:

```bash
node --version
npm --version
```

### 18.2 Use a version manager

A version manager allows developers to install and switch between runtime versions.

Examples:

- fnm.
- nvm.
- Volta.

For example, with a compatible fnm installation:

```bash
fnm install 22
fnm use 22
```

Verify:

```bash
node -v
```

The required Node.js version should be documented by the project.

### 18.3 Document runtime versions

A Node.js project can specify its expected version in `package.json`:

```json
{
  "engines": {
    "node": ">=22 <23"
  }
}
```

Choose a version range that matches the project's actual compatibility requirements.

An `.nvmrc` or equivalent version file can also help developers use a consistent version.

## 19. Understanding Package Managers

A package manager installs, updates, removes, and manages project dependencies.

Examples:

| Ecosystem | Package manager |
|---|---|
| Node.js | npm, pnpm, Yarn |
| Python | pip, Poetry, uv |
| Java | Maven, Gradle |
| PHP | Composer |
| .NET | NuGet |
| Ruby | Bundler |

### 19.1 Initialize a Node.js project

```bash
mkdir my-project
cd my-project
npm init -y
```

This creates a `package.json` file.

### 19.2 Understanding package.json

Example:

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "description": "Example application",
  "main": "src/server.js",
  "scripts": {
    "start": "node src/server.js",
    "dev": "node --watch src/server.js",
    "test": "node --test"
  },
  "dependencies": {},
  "devDependencies": {}
}
```

Important fields:

- `name`: Package or project name.
- `version`: Current project version.
- `description`: Short project description.
- `main`: Main entry point for package consumers.
- `scripts`: Reusable project commands.
- `dependencies`: Packages required at runtime.
- `devDependencies`: Packages used for development and testing.

### 19.3 Install dependencies

Install a production dependency:

```bash
npm install express
```

Install a development dependency:

```bash
npm install --save-dev eslint
```

Install dependencies listed in `package.json`:

```bash
npm install
```

### 19.4 Remove a dependency

```bash
npm uninstall express
```

### 19.5 Inspect installed dependencies

```bash
npm list
```

Show outdated packages:

```bash
npm outdated
```

### 19.6 Understand the package lock file

npm generates:

```text
package-lock.json
```

This file records the resolved dependency tree and package versions.

Commit the lock file to version control for applications so that team members and deployment environments can install a consistent dependency tree.

For reproducible CI or deployment installs:

```bash
npm ci
```

`npm ci` installs dependencies from the lock file and fails if it conflicts with `package.json`.

### 19.7 Understand dependency categories

**Production dependencies**

Required when the application runs.

Examples:
- Express.
- Mongoose.
- Database drivers.

**Development dependencies**

Required during development, testing, or building.

Examples:
- ESLint.
- Prettier.
- Jest.
- TypeScript compiler, when used only during development.

Some tools may be required during production builds, depending on the deployment architecture.

## 20. Managing Environment Variables

Environment variables provide configuration values to an application without hardcoding them into source code.

Common examples:

```env
NODE_ENV=development
PORT=5000
DATABASE_URL=your_database_url
JWT_SECRET=your_secret_value
```

### 20.1 Why use environment variables?

They help separate:

- Application code.
- Local configuration.
- Staging configuration.
- Production configuration.
- Sensitive credentials.

The same codebase can run in different environments with different configuration values.

### 20.2 Access environment variables in Node.js

Node.js supports environment variables through `process.env`.

Example:

```javascript
const port = process.env.PORT || 5000;

console.log(`Application port: ${port}`);
```

On supported Node.js versions, environment files can be loaded using:

```bash
node --env-file=.env src/server.js
```

Alternatively, projects may use a configuration library such as `dotenv`.

### 20.3 Validate required configuration

Do not assume required environment variables always exist.

Example:

```javascript
const requiredVariables = [
  "DATABASE_URL",
  "JWT_SECRET"
];

for (const variable of requiredVariables) {
  if (!process.env[variable]) {
    throw new Error(
      `Missing required environment variable: ${variable}`
    );
  }
}
```

For larger projects, use a dedicated configuration module and schema-based validation.

### 20.4 Never expose secrets

Avoid:

- Committing `.env` files.
- Putting private keys in frontend code.
- Logging passwords or access tokens.
- Sharing production credentials in public documentation.
- Using the same secrets across unrelated environments.

Rotate credentials immediately if they are exposed.

## 21. Configuring a Local Database

Applications often require a database during development.

Common database options include:

| Database | Type |
|---|---|
| MySQL | Relational |
| PostgreSQL | Relational |
| MongoDB | Document |
| Redis | In-memory data store |
| SQLite | Embedded relational |

### 21.1 Database setup process

A typical setup involves:

1. Choose the database.
2. Install or access the database service.
3. Create a development database.
4. Create a restricted application user.
5. Configure connection details.
6. Add credentials to local environment variables.
7. Run migrations or initialize required collections.
8. Verify database connectivity.

### 21.2 Example Node.js database configuration

Example using MongoDB and Mongoose:

```javascript
const mongoose = require("mongoose");

async function connectDatabase() {
  try {
    await mongoose.connect(process.env.DATABASE_URL);

    console.log("Database connected");
  } catch (error) {
    console.error("Database connection failed");

    throw error;
  }
}

module.exports = connectDatabase;
```

The application should validate `DATABASE_URL` before attempting the connection.

### 21.3 Use separate databases

Prefer separate database environments:

```text
Development  -> Local development database
Testing      -> Isolated test database
Staging      -> Staging database
Production   -> Production database
```

Never use production data for local development without an approved, secure process for sanitization and access.

## 22. Running a Project Locally

After configuring the environment and installing dependencies, start the application.

For a Node.js project:

```bash
npm install
npm run dev
```

For production-style execution:

```bash
npm start
```

The exact commands depend on the project's scripts.

### 22.1 Verify the application

Check:

- Does the server start?
- Is the expected port available?
- Can the application connect to its database?
- Are required environment variables loaded?
- Do the main routes work?
- Are there startup errors?
- Can the application shut down cleanly?

### 22.2 Check local endpoints

If an application exposes a health endpoint:

```text
http://localhost:5000/health
```

A successful response can confirm that the server is responding.

Database health should be checked separately when the endpoint is intended to report dependency status.

## 23. Common Local Development Problems

| Problem | Possible cause | Suggested solution |
|---|---|---|
| Command not found | Runtime or tool missing from PATH | Install the tool and verify PATH |
| Port already in use | Another process uses the port | Stop the process or choose another port |
| Dependency installation fails | Version conflict or network issue | Check versions, registry, and lock file |
| Database connection refused | Database is stopped or inaccessible | Verify service and connection settings |
| Missing environment variable | Configuration not loaded | Check environment file and startup command |
| Permission denied | Insufficient file or process permissions | Review permissions and execution context |
| Module not found | Missing dependency or incorrect import | Verify package installation and file paths |
| Application crashes on startup | Configuration or code error | Inspect logs and stack trace |

### 23.1 Debug systematically

When something fails:

1. Read the complete error message.
2. Identify the failing command or component.
3. Check the relevant runtime and package versions.
4. Verify configuration and environment variables.
5. Check filesystem and network permissions.
6. Reproduce the problem with the smallest possible example.
7. Apply one change at a time.
8. Verify the fix.

Avoid randomly deleting files or reinstalling everything without understanding the failure.

## 24. Development Environment Checklist

Before starting feature development:

- [ ] Operating system requirements are satisfied.
- [ ] Required runtime is installed.
- [ ] Runtime version matches project requirements.
- [ ] Package manager is available.
- [ ] Git is configured.
- [ ] Code editor is configured.
- [ ] Project repository is cloned.
- [ ] Dependencies are installed.
- [ ] Environment variables are configured.
- [ ] `.env` is excluded from Git.
- [ ] `.env.example` is available.
- [ ] Local database is accessible.
- [ ] Database migrations or initialization are complete.
- [ ] Development server starts successfully.
- [ ] Main application endpoints work.
- [ ] Tests can run locally.
- [ ] Setup instructions are documented.

## 25. Containerized Development with Docker

Docker allows developers to package applications and their dependencies into containers.

Containers help create consistent development environments across different machines.

### 25.1 Why use Docker?

Without containers, developers may experience:

- Different runtime versions.
- Different database versions.
- Missing system dependencies.
- Operating system differences.
- Configuration inconsistencies.

Docker helps reduce these problems.

### 25.2 Important Docker concepts

| Concept | Description |
|---|---|
| Image | Template used to create containers |
| Container | Running instance of an image |
| Dockerfile | Instructions for building an image |
| Docker Compose | Tool for defining and running multiple services |
| Volume | Storage mechanism for persistent or shared data |
| Network | Allows containers to communicate |

### 25.3 Example Dockerfile for Node.js

Create a file named `Dockerfile`:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

EXPOSE 5000

CMD ["npm", "start"]
```

This example assumes the project has a valid lock file and a `start` script.

### 25.4 Create a Docker Compose configuration

Create `compose.yaml`:

```yaml
services:
  app:
    build: .
    ports:
      - "5000:5000"
    env_file:
      - .env
    depends_on:
      - database

  database:
    image: mongo:8
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db

volumes:
  mongo_data:
```

This is a basic development example. A real project should configure database authentication, networking, health checks, and appropriate secrets.

### 25.5 Run the environment

Start services:

```bash
docker compose up --build
```

Run in the background:

```bash
docker compose up -d
```

View running containers:

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs -f app
```

Stop services:

```bash
docker compose down
```

For local development, Docker Compose can simplify running an application alongside databases and supporting services.

## 26. Code Formatting and Linting

Consistent formatting and code quality checks improve readability and maintainability.

### 26.1 What is code formatting?

Code formatting applies consistent rules to source code.

Examples include:

- Indentation.
- Spacing.
- Line breaks.
- Quotes.
- Semicolons.
- Trailing commas.

Popular tools include:

- Prettier.
- Black.
- gofmt.
- clang-format.

### 26.2 What is linting?

Linting analyzes code and identifies potential problems.

It can detect:

- Unused variables.
- Undefined references.
- Suspicious expressions.
- Inconsistent patterns.
- Potential bugs.
- Violations of coding rules.

Popular tools include:

- ESLint.
- Pylint.
- Ruff.
- SonarQube.

### 26.3 Configure Prettier

Install:

```bash
npm install --save-dev prettier
```

Create `.prettierrc.json`:

```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5"
}
```

Add a formatting script to `package.json`:

```json
{
  "scripts": {
    "format": "prettier --write .",
    "format:check": "prettier --check ."
  }
}
```

### 26.4 Configure ESLint

Install ESLint:

```bash
npm install --save-dev eslint
```

Configure ESLint according to the project's JavaScript or TypeScript setup and installed version.

Add a lint script:

```json
{
  "scripts": {
    "lint": "eslint ."
  }
}
```

The exact configuration may differ depending on whether the project uses CommonJS, ES modules, TypeScript, React, or a framework-specific setup.

### 26.5 Run quality checks

```bash
npm run format:check
npm run lint
npm test
```

Run these checks before submitting a pull request.

## 27. Using EditorConfig

EditorConfig helps maintain consistent basic editor behavior across different editors and IDEs.

Create:

```text
.editorconfig
```

Example:

```ini
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space
indent_size = 2

[*.md]
trim_trailing_whitespace = false
```

This helps reduce unnecessary formatting differences between developers.

## 28. Managing Development Scripts

Scripts automate repetitive project tasks.

Common scripts include:

- Development server startup.
- Production server startup.
- Testing.
- Formatting.
- Linting.
- Database migrations.
- Seed data generation.
- Build processes.

Example:

```json
{
  "scripts": {
    "dev": "node --watch src/server.js",
    "start": "node src/server.js",
    "test": "node --test",
    "lint": "eslint .",
    "format": "prettier --write .",
    "format:check": "prettier --check ."
  }
}
```

Run a script:

```bash
npm run dev
```

### 28.1 Script naming conventions

Use clear and predictable names.

Good examples:

```text
dev
start
build
test
lint
format
format:check
db:migrate
db:seed
```

Avoid creating many scripts that perform nearly identical operations without a clear reason.

## 29. Keeping Development and Production Separate

Development and production environments have different requirements.

| Area | Development | Production |
|---|---|---|
| Debugging | Detailed debugging enabled | Controlled diagnostics |
| Logging | More detailed logs | Structured operational logs |
| Database | Local or isolated database | Protected production database |
| Secrets | Local development secrets | Secure secret management |
| Performance | Developer convenience | Reliability and optimization |
| Error messages | Helpful debugging details | No internal details exposed to users |
| Dependencies | Development tools available | Only required runtime dependencies |

### 29.1 Environment-specific configuration

Example:

```javascript
const environment = process.env.NODE_ENV || "development";

const config = {
  environment,
  isProduction: environment === "production",
  port: Number(process.env.PORT || 5000)
};

module.exports = config;
```

Keep environment-specific behavior explicit and avoid scattering configuration checks throughout the application.

## 30. Repository and Environment Security

A development environment can contain sensitive information even when the application itself is not yet deployed.

Follow these practices:

1. Never commit passwords, API keys, or private tokens.
2. Use `.gitignore` for local secrets and generated files.
3. Use separate credentials for development and production.
4. Apply least-privilege access to databases and cloud services.
5. Keep dependencies updated.
6. Verify downloaded tools and packages.
7. Restrict access to private repositories.
8. Protect important branches.
9. Review third-party dependencies before installing them.
10. Avoid using real customer data in local development.

### 30.1 Enable branch protection

For important branches such as `main`, consider requiring:

- Pull requests before merging.
- At least one approval.
- Successful automated checks.
- Resolution of review comments.
- Restrictions on force pushes.
- Restrictions on branch deletion.

Choose rules based on team size and project risk.

## 31. Practical Example: Setting Up a Task Management Backend

Consider a project named `TaskFlow`.

The application provides APIs for managing users and tasks.

### 31.1 Create the project

```bash
mkdir taskflow-backend
cd taskflow-backend

git init
npm init -y
```

### 31.2 Install dependencies

```bash
npm install express mongoose dotenv
npm install --save-dev prettier eslint
```

### 31.3 Create the directory structure

```text
taskflow-backend/
├── src/
│   ├── config/
│   │   └── database.js
│   ├── routes/
│   ├── controllers/
│   ├── services/
│   ├── models/
│   └── server.js
├── tests/
├── .env
├── .env.example
├── .gitignore
├── .prettierrc.json
├── package.json
└── README.md
```

### 31.4 Configure package scripts

Add the following scripts to `package.json`:

```json
{
  "scripts": {
    "dev": "node --watch src/server.js",
    "start": "node src/server.js",
    "lint": "eslint .",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "test": "node --test"
  }
}
```

### 31.5 Configure environment variables

`.env.example`:

```env
NODE_ENV=development
PORT=5000
DATABASE_URL=mongodb://127.0.0.1:27017/taskflow
```

Copy the example to `.env` and configure your local values.

### 31.6 Create a basic server

`src/server.js`:

```javascript
require("dotenv").config();

const express = require("express");

const app = express();

app.use(express.json());

app.get("/health", (req, res) => {
  res.status(200).json({
    success: true,
    message: "TaskFlow API is running"
  });
});

const PORT = process.env.PORT || 5000;

app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

### 31.7 Add Git configuration

`.gitignore`:

```gitignore
node_modules/
.env
.env.*
!.env.example
coverage/
dist/
*.log
```

### 31.8 Start the project

```bash
npm run dev
```

Test the endpoint:

```text
GET http://localhost:5000/health
```

Expected response:

```json
{
  "success": true,
  "message": "TaskFlow API is running"
}
```

This example demonstrates initial setup only. Database connection, authentication, task APIs, validation, and automated tests should be implemented in their respective development stages.

## 32. Common Repository and Setup Mistakes

### Mistake 1: Committing generated files

**Problem:** Dependencies and build output unnecessarily increase repository size.

**Solution:** Configure `.gitignore` correctly.

### Mistake 2: Committing secrets

**Problem:** Credentials may become publicly accessible.

**Solution:** Use environment variables and secret management. Rotate exposed credentials.

### Mistake 3: Using inconsistent runtime versions

**Problem:** The application behaves differently across machines.

**Solution:** Document and enforce supported versions.

### Mistake 4: Ignoring the lock file

**Problem:** Dependency installations may produce inconsistent results.

**Solution:** Commit the appropriate lock file for application repositories.

### Mistake 5: Working directly on the main branch

**Problem:** Unreviewed changes can affect stable code.

**Solution:** Use feature branches and pull requests.

### Mistake 6: Installing unnecessary dependencies

**Problem:** Larger dependency trees create maintenance and security overhead.

**Solution:** Evaluate whether each dependency is actually required.

### Mistake 7: Poor setup documentation

**Problem:** New developers struggle to run the project.

**Solution:** Maintain clear installation, configuration, and startup instructions in the README.

### Mistake 8: Ignoring code quality tools

**Problem:** Inconsistent code and avoidable issues accumulate.

**Solution:** Introduce formatting, linting, and automated checks.

## 33. Complete Repository and Local Setup Checklist

### Repository

- [ ] Repository is created on the chosen platform.
- [ ] Repository visibility and permissions are configured.
- [ ] Git is initialized or the repository is cloned.
- [ ] Remote origin is configured.
- [ ] Main branch is established.
- [ ] Branch naming conventions are documented.
- [ ] Commit message conventions are defined.
- [ ] Pull request workflow is documented.
- [ ] Important branches have appropriate protection.

### Project structure

- [ ] Source directories are organized.
- [ ] Configuration files are separated.
- [ ] Tests have a defined location.
- [ ] Documentation is available.
- [ ] Naming conventions are consistent.
- [ ] Unnecessary files are excluded.

### Local environment

- [ ] Required runtime is installed.
- [ ] Required runtime version is documented.
- [ ] Package manager is configured.
- [ ] Dependencies install successfully.
- [ ] Environment variables are configured.
- [ ] Database is accessible.
- [ ] Development server starts.
- [ ] Tests can run locally.

### Quality and security

- [ ] `.gitignore` is configured.
- [ ] `.env.example` is provided.
- [ ] Secrets are not committed.
- [ ] Lock files are committed where appropriate.
- [ ] Code formatting is configured.
- [ ] Linting is configured.
- [ ] Development scripts are documented.
- [ ] Dependencies are reviewed.
- [ ] Setup instructions are tested.

## 34. Final Recommendations

A good repository is more than a place to store source code. It is the foundation of collaboration and long-term project maintenance.

Remember:

- Keep the repository understandable.
- Document the local setup process.
- Use Git consistently.
- Work through focused branches.
- Review code before merging.
- Keep secrets outside version control.
- Standardize runtime and dependency versions.
- Automate repetitive development tasks.
- Make it easy for a new developer to run the project.

The goal is to create a development environment where any authorized team member can clone the repository, configure the required tools, install dependencies, and start working without unnecessary confusion.

---
