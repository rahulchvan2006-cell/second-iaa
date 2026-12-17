# SECOND_IA

A Java 17 Maven calculator project with one Jenkins pipeline for GitHub checkout,
build and tests, SonarQube analysis, and Docker Hub image publishing.

## Project and service names

- GitHub repository: `SECOND_IA`
- Jenkins Pipeline job: `SECOND_IA-Pipeline`
- SonarQube project name and key: `SECOND_IA`
- Docker Hub repository: `second_ia` (Docker Hub repository names are lowercase)
- Docker Hub image: `<DOCKERHUB_USERNAME>/second_ia`

## Build locally

Install JDK 17 and Maven 3, then run in this directory:

```text
mvn -B clean verify
java -jar target/SECOND_IA-1.0.jar
```

## Configure Jenkins

1. Install the Git, Pipeline, Pipeline: Stage View, SonarQube Scanner, JUnit,
   Credentials Binding, and Workspace Cleanup plugins.
2. In **Manage Jenkins → Tools**, configure JDK installations named `JDK 25`
   and Maven installations named `Maven-3.10`, or update the matching names in
   the Jenkinsfile to match your configured tools.
3. In **Manage Jenkins → System**, configure the SonarQube server with the name
   `SonarQube-Local` and its reachable server URL. Store a SonarQube token in that
   server configuration; do not put it in this repository.
4. In **Manage Jenkins → Credentials**, add a Username with password credential
   with ID `dockerhub-credentials`. Use your Docker Hub username and an access
   token as the password.
5. Create a Pipeline job named `SECOND_IA-Pipeline`, choose **Pipeline script
   from SCM**, select Git, provide the `SECOND_IA` GitHub repository URL, use
   branch `*/main`, and set the script path to `Jenkinsfile`.
6. Run **Build Now**. The agent must be a Windows agent with JDK 17, Maven 3,
   and the Docker CLI available. SonarQube must be reachable from that agent.

The pipeline publishes both `latest` and the Jenkins build number as image tags.

## GitHub setup and push

Create a GitHub repository named `SECOND_IA`, then check the existing remote
before configuring it. This checkout currently has an `origin` remote for a
different repository, so do not push there by mistake.

```text
git status
git remote -v
git add .
git commit -m "Create SECOND_IA integrated CI pipeline"
git branch -M main
```

If `origin` is not configured, add the new repository:

```text
git remote add origin https://github.com/<GITHUB_USERNAME>/SECOND_IA.git
git push -u origin main
```

If `origin` already points elsewhere, confirm the destination before changing
it with `git remote set-url origin ...`. Never put GitHub or service tokens in
source files.
